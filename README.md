# MatteMästaren

Träna multiplikation med dra-och-släpp: fyra lägen och ökande svårighet, i din egen takt.

![MatteMästaren](public/kort.png)

**Spela:** https://mathmaster.skolappar.org · **På Skolappar:** [skolappar.org/app/mathmaster](https://www.skolappar.org/app/mathmaster) · öppen källkod (MIT)

## Läroplanen

MatteMästaren följer Lgr22 och tränar det här centrala innehållet:

- **Matematik, åk 1–3 – Taluppfattning och tals användning:** De fyra räknesättens egenskaper och samband samt användning i olika situationer. (MA.1-3.1.6)

## Om Skolappar

MatteMästaren är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. MatteMästaren körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Vad du kan göra

- **Åtta räknesätt**: multiplikation, addition, subtraktion, division, procent, potenser,
  kvadratrot och algebra.
- **Dra och släpp** svaret till rätt uppgift, med finger eller mus.
- **Tio nivåer** med fler uppgifter, större tal och kortare tid.
- **Nedräkning**: fel svar kostar fem sekunder och nollställer sviten.
- **Svit (streak)** som ger extrapoäng, och **mynt** som samlas mellan omgångarna.
- **Fyra teman** med egna färger och ljud: Klassisk Matte, Hockeymatch, Fotbollsplan och
  Rymdäventyr.
- Konfetti när en nivå är klar; ljuden skapas i webbläsaren (Web Audio).

## Kom igång

```bash
npm install
npm run dev      # utvecklingsserver på port 3000
npm run build    # produktionsbygge till dist/
npm run preview  # förhandsgranska bygget
```

Docker-bygget använder Node 22.

## Docker

```bash
docker build -t mathmaster .
docker run --rm -p 8080:8080 mathmaster
```

Servern ligger bakom nginx med `deploy/nginx.conf`.

## Integritet

- Ingen inloggning, inga kakor, ingen analys, inga AI-tjänster.
- Inga anrop till externa servrar. Typsnittet Fredoka ligger i `public/fonts/`.
- Det enda som sparas är antalet mynt, i `localStorage` under `mm_coins`.

## Struktur

```
App.tsx                      meny, spel, nivåer, poäng och mynt
constants.ts                 teman och nivåer
utils/mathLogic.ts           skapar uppgifterna för varje räknesätt
utils/sound.ts               ljud per tema
components/DraggableCard.tsx svarskort
components/DroppableZone.tsx uppgift att släppa svaret på
components/Confetti.tsx      konfetti
deploy/nginx.conf            nginx-konfiguration
```

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).
