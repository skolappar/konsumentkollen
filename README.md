# Konsumentkollen – vilket paket är billigast?

Konsumentkollen – vilket paket är billigast? is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://konsumentkollen.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/konsumentkollen

> Jämför pris per liter, kilo och rulle, räkna om erbjudanden som "2 för 30 kr" och skilj saklig konsumentinformation från reklam. 15 uppgifter i tre nivåer, rätt svar ger en stjärna, fel kostar ingenting.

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

Jämför pris per liter, kilo och rulle, räkna om erbjudanden som "2 för 30 kr" och skilj saklig konsumentinformation från reklam. 15 uppgifter i tre nivåer, rätt svar ger en stjärna, fel kostar ingenting.

![Konsumentkollen – vilket paket är billigast?](public/kort.png)

**Spela:** https://konsumentkollen.skolappar.org · **På Skolappar:** [skolappar.org/app/konsumentkollen](https://www.skolappar.org/app/konsumentkollen) · öppen källkod (MIT)

## Om appen

Konsumentkollen tränar jämförpris och konsumentinformation i hem- och konsumentkunskap åk 4–6. Tre förpackningar ligger på bordet och barnet trycker på den som är billigast per liter, kilo eller rulle. Nivå 1 räknar pris per enhet på mjölk, ris, juice, tvättmedel och ost. Nivå 2 räknar om erbjudanden (2 för 30 kr, 2 för 85 kr, 16 rullar för 84 kr) till pris per styck innan de går att jämföra. Nivå 3 handlar om vilken text på förpackningen som är saklig information som går att kontrollera (innehållsförteckning, jämförpris, bäst före-datum) och vilken som är reklam eller ett säljande omdöme. Varje svar får en förklaring som räknar ut priset per enhet i klartext, och förklaringen läses också upp som förinspelad röst. Fel svar kostar ingenting: en ledtråd, och efter två fel pulserar rätt kort. Ingen klocka, inget som tar slut, 15 stjärnor. Källor: Konsumentverket och Livsmedelsverket, angivna i appens vuxenruta tillsammans med de ordagranna Lgr22-punkterna.

## Läroplanen

Konsumentkollen följer Lgr22 och tränar det här centrala innehållet:

- **Hem- och konsumentkunskap, åk 1–6 – Privatekonomi och konsumtion:** Skillnaden mellan saklig konsumentinformation och annan påverkan på konsumtionsval. Reklam i olika former, även dolda reklambudskap. (HKK.1-6.2.2)
- **Hem- och konsumentkunskap, åk 1–6 – Privatekonomi och konsumtion:** Jämförelser av några vanliga varor utifrån jämförpris. (HKK.1-6.2.3)

## Om Skolappar

Konsumentkollen är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Konsumentkollen körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
cd public && python3 -m http.server 8080
```

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## Verify

`node verify.cjs` – runs the app's own checks.

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
