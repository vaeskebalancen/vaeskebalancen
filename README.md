# Teknisk dokumentation – [Væskebalancen]

## Om projektet

Dette projekt er lavet som en del af 2. semester eksamen.
Vi har lavet et dynamisk website med Astro, hvor indholdet bliver hentet fra Supabase.

Sitet består af flere sider, hvor brugeren kan:

- se en liste med indhold
- klikke sig videre til en detaljeside
- bruge filtrering
- udfylde en formular

## Links

- Netlify løsning: [vaeskebalancen.netlify.app]
- GitHub repository: [https://github.com/vaeskebalancen/vaeskebalancen.git]
- Figma: [https://www.figma.com/design/n0z0MXeAcnQkioafoIAx2q/T10---Eksamen?node-id=2254-2397&t=2joDe7grk4Df6kLx-1]
- Figma prototype: [https://www.figma.com/proto/n0z0MXeAcnQkioafoIAx2q/T10---Eksamen?node-id=1782-18136&viewport=-917%2C96%2C0.07&t=Wbp4LV65bh9nbRUg-1&scaling=scale-down-width&content-scaling=fixed&starting-point-node-id=1782%3A18136&page-id=1309%3A784]

---

## Projektstruktur

Projektet er opdelt i HTML, CSS og JavaScript-filer.

```
project/
├── public/
│   ├── assets/
│   │   ├── illustrations/
│   │   │   ├── facebook.svg
│   │   │   ├── instagram.svg
│   │   │   ├── wave-orange.svg
│   │   │   ├── wave-yellow.svg
│   │   │   └── wave.svg
│   │   ├── Logo.svg
│   │   └── watermark.svg
│   └── favicon-1.svg
│
├── src/
│   ├── components/
│   │   ├── events/
│   │   │   ├── SectionQuiz.astro
│   │   │   ├── SectionSang.astro
│   │   │   ├── SectionSpil.astro
│   │   │   └── Text.astro
│   │   ├── forside/
│   │   │   └── TextAndButton.astro
│   │   ├── olkort/
│   │   │   ├── MenuItem.astro
│   │   │   └── SortButton.astro
│   │   ├── Button.astro
│   │   ├── Footer.astro
│   │   ├── Header.astro
│   │   └── Headline.astro
│   ├── img/
│   │   └── vores billeder
│   ├── layout/
│   │   └── Layout.astro
│   ├── pages/
│   │   ├── ol/
│   │   │   └── [oldetail].astro
│   │   ├── events.astro
│   │   ├── index.astro
│   │   ├── olkort.astro
│   │   └── omos.astro
│   └── styles/
│       └── global.css
└── README.md

```

### Filbeskrivelser

- **index.astro** – forsiden
- **olkort.astro** – viser en ølmenu, med data fra vores API fra Supabase
- **oldetail.astro** – singlepage astro side med beskrivelse af de enkelte øl
- **events.astro** – viser væskebalancens events
- **Layout.astro** – fungerer som en skabelon for hjemmesiden. Den indeholder navigation, footer og metadata, så hjemmesidens layout er ensartet på tværs af siderne
- **global.css** – indeholder variabler af farver og fonts, så udseendet sær ensartet ud gennem siderne

---

## Hvordan koden fungerer

Vi har opdelt JavaScript, så hver side har sin egen fil.

### index.js

Bruges på forsiden.
Her bliver indhold vist dynamisk, fx links eller kategorier.

### recipelist.js

Henter data fra Rest API'et og viser en liste med opskrifter på siden.

**Flow:**

1. Siden loader
2. JavaScript kører
3. Data hentes fra Rest API
4. Data bliver gennemgået med loop
5. HTML bliver indsat i DOM'en
6. Brugeren kan klikke på en opskrift

### recipedetails.js

Bruges til detaljesiden. Den læser et id fra URL'en og henter derefter den rigtige opskrift fra Rest API'et.

Det gør det muligt at genbruge den samme HTML-side til mange opskrifter. I stedet for at lave én side per opskrift, bruger vi ét id i URL'en til at vise det rigtige indhold.

### form.js

Styrer formularen og validering af inputfelter.

Denne fil bruges til at sikre, at brugeren udfylder formularen korrekt. Det gør formularen mere brugervenlig og mindsker fejl.

---

## Navngivning

Vi har navngivet vores filer, variabler og funktioner så de så tydeligt som muligt er selvforklarende.

### Eksempler på variabler

```javascript
const beersData;
const beerTableName;
const filter;
```

### Eksempler på funktioner

```javascript
buttonKlik();
getStaticPaths();
```

Vi har brugt camelCase i JavaScript, fordi det gør koden mere ensartet og lettere at læse.

---

## Data og JSON-struktur

Vi henter data fra et API i JSON-format.

**Et objekt kan fx se sådan ud:**

```json
{
  "id": 1,
  "name": "Aktien Original 1857",
  "description": "En fyldig lager med...",
  "price": "89",
  "type": "Lager",
  "image": "https://vxsggontoyqxgsbmtziq.supabase.co/storage/v1/object/public/Images/forside-6.jpg",
  "ingrediens": "Vand, bygmalt, humle, gær",
  "country": "Tyskland",
  "long_description": "Aktien Original 1857 er en klassisk og karakterfuld øl med rødder i den stolte tyske bryggertradition. En øl med en velafbalanceret smag, hvor maltens fylde møder en behagelig humlebitterhed..."
}
```

### Felter vi bruger

- **id** – bruges til at sende brugeren videre til detaljesiden
- **name** – navn på øllen
- **description** – kort beskrivelse af øllen
- **price** - prisen af øllen
- **type** – øl-typen (fx IPA, lager, hvede)
- **image** – billede af øllen
- **ingrediens** – øllens ingredienser
- **country** – oprindelsesland
- **long_description** - lang beskrivelse af øllen

---

## Git og branches

Vi har brugt Git til at samarbejde om projektet.

Vi har arbejdet med branches, så vi ikke sad og ændrede i det samme på samme tid.

Vi navngav branchene lidt forskelligt, men prøver at holde dem så selvforklarende som muligt.

### Eksempler på branches

- `section-left-front-page`
- `hero-tekst`
- `øl-menu-fortsat`
- `design-af-olkort-side`

### Workflow

1. Lav en branch med feature-navn
2. Kod en feature
3. Commit ændringer
4. Skift til main branch
5. Pull nyeste main
6. Merge branch til main
7. Push til GitHub

Vi lavede en guide med billeder, så vi sikrede os, at det blev gjort rigtigt hver gang.

---

## Bæredygtighed

Vi har tænkt bæredygtighed ind i projektet ved at bruge Astro.

**Tiltag:**

- Ingen videoer
- Komponentbaseret
- Brug af Image tag

---

## Udfordringer undervejs

En af vores udfordringer var at få data fra Rest API’et vist korrekt på siderne.
Det var også lidt svært at få id med videre i URL’en til detaljesiden.

**Løsninger:**

- Console.logge data undervejs
- Teste fetch-kald separat
- Bruge URLSearchParams
- Dele opgaverne mere tydeligt i gruppen

---

## Mulige forbedringer

Hvis vi skulle arbejde videre med projektet, kunne vi forbedre det ved at tilføje:

- Søgefunktion
- Error handling
- Loading state

---

## Gruppemedlemmer

- Rebecca Helene Hoffmann
- Rúni Dybczak
- Sara Kvistgaard Wæber
