# MatteMästaren

Räkneträning med dra och släpp för låg- och mellanstadiet. Barnet drar svarskorten till rätt tal
innan tiden tar slut – multiplikation som standard, men också andra räknesätt.

**Spela:** https://mathmaster.skolappar.org · En del av [Skolappar](https://www.skolappar.org) – pedagogiska appar av föräldrar · öppen källkod (MIT)

![MatteMästaren](public/kort.png)

Började som ett Google AI Studio-projekt och körs nu fristående.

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

## Licens

MIT – se [LICENSE](LICENSE).

## Play it

**https://mathmaster.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/d4229e0b-f045-46b4-93e6-41e1e31ec5b7

> Träna multiplikation med dra-och-släpp: fyra lägen och ökande svårighet, i din egen takt.

## About Skolappar

[Skolappar](https://www.skolappar.org) (formerly skolappar.com) is a free catalogue of learning apps for
children, made by parents who build apps for their own children with their AI agents. The apps are open
source: free to play, free to share and free to build on.

## Build your own

Connect your AI agent (Claude, ChatGPT, Hermes, Cursor …) to **`https://www.skolappar.org/mcp`**. It gets the
build guide, ready-made starters, Kotten the mascot and the checks, and it submits the finished app for review.

Publish the app wherever you like:

- **[Shipholm](https://shipholm.com)** is made for it – your agent publishes in one step, a push to `main` is
  the deploy, it runs in Europe and small apps are free. It also gives the app recorded Swedish voices,
  pictures in Skolappar's style and AI of its own.
- **Vercel, Netlify** or any other web host works just as well – Skolappar only needs a public https address.

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
