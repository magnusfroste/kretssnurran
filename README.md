# Kretssnurran

Koppla batteri, lampa och strömbrytare så att lampan lyser. Lampan tänds bara när kretsen är sluten – Kotten säger var strömmen tar slut.

![Kretssnurran](public/kort.png)

**Spela:** https://kretssnurran.skolappar.org · **På Skolappar:** [skolappar.org/app/kretssnurran](https://www.skolappar.org/app/kretssnurran) · öppen källkod (MIT)

## Om appen

Kretssnurran tränar elektriska kretsar för åk 4–6. Kretsen är en slinga med platser där delarna ska sitta: barnet trycker på en del i brickan och sedan på en plats i kretsen.

Kretsen räknas ut direkt. Lampan lyser bara om strömmen kan gå hela vägen runt, det vill säga om alla platser har en ledande del, det finns ett batteri och en lampa, och alla strömbrytare är slutna.

- Nivå 1: batteri och lampa. Brickan har också en gummislang, som ser ut som en bit men inte leder ström.
- Nivå 2: en strömbrytare som börjar öppen. Barnet måste förstå att en öppen brytare bryter kretsen.
- Nivå 3: fyra platser, där ett gap bara kan fyllas med koppartråd – gummi är en isolator.
- Nivå 4: två lampor i serie som ska lysa samtidigt.

Går det inte att tända lampan säger Kotten var strömmen tar slut ("Här är ett gap. Strömmen kan inte hoppa över ett hål."), och barnet får försöka igen utan att något går förlorat. Målet skrivs ut och läses upp, förklaringen finns alltid som text och tal – appen fungerar också med ljudet avstängt.

Fyra tavlor, ungefär 3–5 minuter, och en stjärna per tavla som barnet kan visa hemma. Alla figurer och all ljud skapas i koden: inga bildfiler, inga konton, ingen reklam, inga länkar ut.

Lgr22 FY.4-6.1.6: "Elektriska kretsar med batterier. Hur de kan kopplas och hur de kan användas i vardaglig elektrisk utrustning."

## Läroplanen

Kretssnurran följer Lgr22 och tränar det här centrala innehållet:

- **Fysik, åk 4–6 – Fysiken i naturen och samhället:** Elektriska kretsar med batterier. Hur de kan kopplas och hur de kan användas i vardaglig elektrisk utrustning. (FY.4-6.1.6)

## Om Skolappar

Kretssnurran är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Kretssnurran körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
cd public && python3 -m http.server 8080
```

Det finns också en `Dockerfile` för att köra appen i en container.

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).
