# Senet

Senet is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://senet.skolappar.org** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/senet

> Senet spelades i Egypten redan för omkring 5 000 år sedan. Kasta fyra pinnar, flytta dina pjäser längs de trettio rutorna, byt plats med Kotten och akta dig för vattnet. Lär dig steg för steg. Svenska, för åk 1–6, fungerar offline.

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

## About this app

Senet spelades i Egypten redan för omkring 5 000 år sedan. Kasta fyra pinnar, flytta dina pjäser längs de trettio rutorna, byt plats med Kotten och akta dig för vattnet. Lär dig steg för steg. Svenska, för åk 1–6, fungerar offline.

![Senet](https://www.skolappar.org/images/dbdc44c05bdb38beb1dffa010741d837.png)

**Spela:** https://senet.skolappar.org · **På Skolappar:** [skolappar.org/app/senet](https://www.skolappar.org/app/senet) · öppen källkod (MIT)

## Läroplanen

Senet är gjord efter svensk läroplan (Lgr22) men är ännu inte kopplad till ett visst centralt innehåll på Skolappar.

## Om Skolappar

Senet är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Senet körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Regler (så som appen spelar dem)

30 rutor i S-form (1–10 →, 11–20 ←, 21–30 →). Fem pjäser var, koner (du) och spolar (Kotten), varvat på 1–10.
Fyra kastpinnar: antal ljusa sidor 1–4, ingen ljus = 5. Kasten 1, 4 och 5 ger ett kast till. Flytta en pjäs
framåt; inte på egen pjäs. Landar du på en ensam motståndare byter ni plats; två i rad skyddar varandra, tre i
rad är en mur som inte kan passeras. Ruta 26 (det vackra huset, *nefer*) måste alla stanna på. Ruta 27 (vattnet)
skickar pjäsen till 15 (eller närmaste lediga före). 26, 28, 29, 30 är säkra. Ut med exakt kast (5 från 26,
3 från 28, 2 från 29, 1 från 30). Går inget drag står man över. Först med alla fem ute vinner.

Förenklingar mot Kendall: man flyttar aldrig bakåt, och den som inte kan flytta står över.

Kotten: Snäll = slumpvis tillåtet drag. Klurig = framsteg, byte, ut, undvik vattnet. Mästare = dessutom risken att
bli tillbakaskickad (sannolikhet per kast) och att bygga par och murar.

## Testkrok

```js
__sn.start(lage, niva)   // lage 'lar' | 'kotten' | 'tva', niva 0–2
__sn.state()             // pos (1–30, 31 = ute), tur, kast, fas, lagliga drag, slut, vinnare
__sn.kasta(n)            // kasta (n = 1–5 tvingar resultatet)
__sn.valj(fran)          // flytta pjäsen på ruta fran
__sn.snabb(true)         // utan animation
__sn.motor               // nytt, drag, gor, kottensVal, kastSlump, pass
```

## Filerna

- `index.html` — enda sidan (startskärm, spelskärm, kortet "Var kommer spelet ifrån?", slutkortet).
- `app.js` — motor, Kotten, brädet (SVG), övningen "Lär dig" och testkroken.
- `info.js` — seriens fakta för just det här spelet (karta, tidslinje, "Visste du?", ordet, släktträdet).
- `ram.js`, `bas.css` — seriens gemensamma ram (*Världens spel*), samma filer i alla spelen.
- `kotten.js`, `kotten/hej-utan.svg`, `sma-ljud.js`, `Dockerfile`, `deploy/nginx.conf` — som i de andra apparna.
- `larare.html` — lärarsidan: regler, vad eleverna tränar, Lgr22, historien med källor, AI.
- `sw.js`, `manifest.webmanifest`, `icon-180.png`, `icon-512.png`, `delningsbild.png` — offline, hemskärm och delning.

Inga beroenden, inget byggsteg, inga anrop utanför appen när den körs. Inga röstfiler: små ljud kommer från
`sma-ljud.js` (`__sma('plock' | 'plats' | 'stjarna' | 'knapp')`), ingen talsyntes.

## AI

Texten, reglerna och koden skrevs med AI när spelet byggdes och ligger färdiga i appen. Kotten är vanlig
programkod i webbläsaren, inte en AI-tjänst. Inget skickas till någon AI när barnet spelar, inget barns data
lämnar enheten och barnet kan därför aldrig få ett oväntat svar.

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
