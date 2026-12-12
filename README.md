# Konsumentkollen – vilket paket är billigast?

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
