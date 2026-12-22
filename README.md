# HTMLjsBlogg
En webbplats som visar artiklar om valfrit ämne. Artiklarna skrivs som Markdown-filer, och JavaScript hjälper webbplatsen att hitta och visa dem med en parser. Ett bibliotek: `index` är bibliotekets entré och bokhylla. `posts/index.json` är en lista över böckerna. Filerna i `posts/` är själva böckerna. JS gör resten.

## En blogg som inte kräver CMS?

Det är tanken och idén med detta projekt, men alla gör inte en egen markdown parser i syfte att komma ner i filstorlek - och alla tänker kanske inte på hur olika strukturer och funktioner kan skapa  något som ser ut som ett CMS.

**Webbserver? Nej. HTML, CSS och JS? Ja. Inget mer? Nej.**
Detta är mitt svar på hur en uppsättning på max 50-70kb gör allt som en blogg gör. Okej, 100kb är projektets absoluta max gräns :)

**Klart eller färdigt utvecklat? ALDRIG. Men detta är en bra början.**

## Vad kan webbplatsen göra?
Besökare kan:
- se de senaste artiklarna
- bläddra bland alla artiklar
- söka efter artiklar
- filtrera artiklar efter ämne
- kopiera en `dummy` artikel, ändra dess innehåll och skicka in via mejl för att publicera den

## Filernas roller

| Fil | Vad den gör |
|---|---|
| `index.html` | Bygger startsidan, menyn och biblioteksvyn. |
| `post.html` | Ger artiklarna en egen sida. |
| `styles.css` | Bestämmer hur webbplatsen ser ut. |
| `app.js` | Hämtar artikel-listan och fyller startsidans listor, sökfält och ämnesfilter. |
| `post.js` | Hittar vald artikel och visar den på `post.html`. |
| `parser.js` | Omvandlar Markdown-text till HTML som webbläsaren kan visa. |
| `posts/index.json` | Innehåller uppgifter om alla artiklar. |
| `posts/*.md` | Innehåller själva artikeltexterna. |

## Så hittar webbplatsen en artikel
När någon öppnar startsidan gör `app.js` detta:
1. Hämtar `posts/index.json`.
2. Läser artikeluppgifterna, som titel, datum, ämnen och filnamn.
3. Visar artiklarna på sidan.
4. Gör så att sökning och ämnesfilter fungerar.

När en besökare klickar på en artikel blir adressen:
```text
post.html?slug=artikelns-namn.md
```

Då gör `post.js` följande:
1. Läser artikelns `slug` från adressen.
2. Letar efter samma `slug` i `posts/index.json`.
3. Hämtar artikelns Markdown-fil.
4. Ber `parser.js` omvandla texten till HTML.
5. Visar artikeln på sidan.

### Skapa en Markdown-fil
Skapa till exempel `posts/sa-fungerar-html.md`:

```md
# Rubrik
Här skriver du artikelns text.

## En underrubrik
Här kan du fortsätta skriva.
- En punkt
- En till punkt
```

### 2. Lägg till artikeln i `posts/index.json`
Lägg till ett objekt i JSON-listan:

```json
{
  "slug": "sa-fungerar-javascript",
  "title": "Så fungerar JavaScript",
  "summary": "En kort beskrivning av artikeln.",
  "date": "2026-12-22",
  "file": "sa-fungerar-js.md",
  "tags": ["HTML", "JavaScript"],
  "readTime": "2 min läsning"
}
```

Kontrollera att:
- `slug` är unik och består av bokstäver, siffror och bindestreck.
- `file` är exakt samma namn som Markdown-filen, inklusive stora och små bokstäver.
- JSON-syntaxen är giltig. Varje objekt, förutom det sista, behöver komma efter sig.

Exempelvis måste värdet i `"file"` peka på filen `posts/sa-fungerar-javascript.md`. Om namnet inte stämmer kan sidan inte hitta artikeln.

## Ändra eller ta bort ett inlägg
- **Ändra texten:** redigera motsvarande `.md`-fil.
- **Ändra titel, datum, ämnen eller sammanfattning:** redigera artikelns objekt i `posts/index.json`.
- **Ta bort inlägget från webbplatsen:** ta bort objektet ur `posts/index.json`. Du kan också ta bort dess `.md`-fil om du inte längre behöver den.

## Viktigt om sidornas menyer
HTML-koden som skickats innehåller två olika uppsättningar menyvärden:

- På startsidan heter vyerna bland annat `startsidan`, `inlagg` och `sidor`.
- I `post.html` heter menyvärdena `startsidan`, `inlagg` och `sidor`.

`app.js` letar efter vyer med namn som motsvarar `data-view`, till exempel `#view-inlagg`. Men `post.html` har inga sådana vyer, och dess menyvärden matchar inte startsidans. Därför byter menyn inte automatiskt till rätt innehåll på artikelsidan. Artikelsidans meny behöver antingen länka till startsidans faktiska sidor eller hanteras med separat JavaScript.

`app.js` behöver också element som `#latestPosts`, `#postsList`, `#filters`, `#search` och `#postCount`. Om något av dem saknas avslutar skriptet sin start. Det är normalt på `post.html`, som inte har dessa element; där används i stället `post.js`.

## Testa webbplatsen
Använder `fetch()` för att hämta JSON- och Markdown-filer. Öppna därför webbplatsen via en webbserver, till exempel GitHub Pages, i stället för att dubbelklicka på HTML-filen på datorn. När den öppnas direkt som en lokal fil kan webbläsaren blockera hämtningen.

## Säkerhet och faktagranskning
`post.js` gör HTML-säker text av artikelns titel, ämnen och datum. Själva artikeltexten kommer däremot från `MarkdownParser.parse()`. Kontrollera därför att `parser.js` hanterar HTML säkert och inte släpper igenom osäker kod från Markdown-filer.

## Vanliga problem
- **Artikeln visas inte:** kontrollera att dess `slug` finns i JSON-filen och att `file` exakt matchar `.md`-filens namn.
- **Hela biblioteket är tomt:** kontrollera att `posts/index.json` finns och innehåller giltig JSON.
- **Sökning eller filter fungerar inte:** kontrollera att HTML-sidan har de element som `app.js` förväntar sig.
- **Artikeln visar rå Markdown eller ger fel:** kontrollera att `parser.js` laddas före `post.js` och att `MarkdownParser.parse` finns.
- **Menyknappar gör inget:** kontrollera att deras `data-view`-namn passar ihop med sidans vyer och JavaScript-koden.

## Mappstruktur
```text
projekt/
├── index.html
├── post.html
├── styles.css
├── app.js
├── post.js
├── parser.js
└── posts/
    ├── index.json
    ├── sa-fungerar-javascript.md
    └── sa-fungerar-html.md
```

De här filerna räcker bara om deras innehåll och sökvägar stämmer överens. Se till att alla filer som HTML-koden hänvisar till, särskilt `styles.css` och `parser.js`, finns i projektet.
