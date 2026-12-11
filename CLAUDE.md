@AGENTS.md

# Sito Ascea Turismo 360 — redesign (asceaturismo.com)

Richiesta di Irene e Biagio (17/11/2026) a Francesco e Ilaria. Integra il `CLAUDE.md` generale di QCORE.
- **Struttura e layout:** come [pisciottaborgovivo.it](https://pisciottaborgovivo.it), anche questo un sito QCORE.
- **Differenziarsi da Pisciotta** (Biagio e Irene, 20/11/2026): il sito sembrava troppo simile, quindi si riprendono i colori del sito attuale: footer giallo `#FAB836` con testo scuro e barra finale `#ECA10E`, bottoni principali arancio `#EA5E3B`, sezione "Esplora la mappa" della Home su verde acqua `#26B2A6` (`.section--verde`).
- **Identità:** logo, colori e font attuali di Ascea Turismo 360.
- **Copy:** Ilaria, nel Google Doc "HOME PAGE" (id `1-HuzQ7jn6cmpHKQqZ-TgLsVv87oixffnznbl0SzsrEA`). Al 17/11/2026 contiene solo la Home: le voci del menu indicate lì sono diventate le pagine del sito.

## Tecnologia
Stesse tecnologie del sito RLB e del sito di Francesco, richiesto da Francesco il 17/11/2026:
- Next.js 16 con export statico (`output: "export"` → `out/`, da caricare via FTP), React 19, TypeScript, ESLint.
- Tailwind 4: token del brand in `@theme` in `app/globals.css`.
- Lenis per lo scroll fluido.
- Font con `next/font`: Dosis (Google Fonts, variabile 200–800), lo stesso di Pisciotta, servito dal sito stesso.
- Niente GSAP. Le comparse sono in CSS legate allo scroll (`animation-timeline: view()`); se il browser non le supporta, il contenuto resta visibile.
- Apertura della Home (20/11/2026, richiesta di Biagio e Irene): **foto statica a tutta larghezza** come sul sito attuale, titolo "Ascea Turismo" (senza 360) in bianco a sinistra, bordo inferiore curvo. La foto è `home.hero.image` in `lib/site.ts`: `hero-scogliera`, la Scogliera dall'alto presa dal sito attuale (sfondo della sezione dopo "Chi siamo", originale `03_-ASCEA_-scogliera-.jpg`, 4943 px), scelta da Irene l'11/12/2026 perché più luminosa. Velatura scura leggera solo dietro il testo. La foto precedente (`hero-ascea`, drone QCORE) resta in `media/`. La vecchia fascia di foto in loop (`HeroTrack`) è nella cronologia Git.
- Menu mobile: si apre sotto l'header, così l'hamburger resta visibile e diventa una X.
- Mappa: MapLibre GL 5 (`components/MapView.tsx`), mappa vettoriale come Pisciotta. Stile OpenFreeMap "Positron" (gratuito, senza chiave) nella costante `MAP_STYLE`; Pisciotta usa MapTiler "dataviz-v4" con la sua chiave: con una chiave MapTiler di Ascea basta cambiare `MAP_STYLE`. Zoom con ctrl/⌘ + rotella (due dita su mobile), così la pagina continua a scorrere.

### Struttura
- **Pagine:**
  - `app/page.tsx` (Home), `app/borghi/`, `app/borghi/[slug]/`, `app/luoghi/` (filtri per categoria), `app/luoghi/[slug]/`;
  - `app/blog/`, `app/il-progetto/`, `app/mappa/`, `app/contatti/`.
  - **Menu** (20/11/2026): Home, Paesi (`/borghi/`), Scopri Ascea (`/luoghi/`), Blog, Mappa. Gli stessi nomi sono nei titoli in apertura delle due pagine e nel percorso delle schede. "Il progetto" è tolto dal menu e dal footer; la pagina resta raggiungibile dai bottoni della Home.
  - **Dove soggiornare tolta per ora** (pagina e bottone nell'header, 18/11/2026): la pagina è nella cronologia Git (`app/dove-soggiornare/page.tsx`); dati (`soggiornare`, `strutture` in `lib/site.ts`) e stili (`.grid-strutture`, `.card-str`) restano pronti per rimetterla.
- **Dati e testi:**
  - `lib/site.ts`: **tutti** i testi e i dati (home, borghi, luoghi, news, strutture, punti della mappa). Il copy di Ilaria va usato così com'è;
  - `lib/articoli.json` (tramite `lib/articoli.ts`): testi delle schede luoghi presi dal sito attuale (Itinerari).
- **Componenti** (`components/`): `Header`, `Footer`, `Cards` (card borgo/luogo/news, `PageHero`, `Placeholder`, `SectionHead`), `MapView`, `LuoghiGrid`, `Pic`, `SmoothScroll`, `Icons`.
- **Foto:** come RLB.
  - Gli originali stanno in `media/` (non pubblicati).
  - `npm run images` genera in `public/img/opt/` AVIF + WebP + JPG e `lib/images.json`; nel sito si usano con `Pic`.
  - Per cambiare o aggiungere una foto: metterla in `media/`, lanciare `npm run images`, poi la build.
- **Loghi** (dal sito attuale): `public/brand/`. Sul footer giallo si usa `logo-ascea-turismo360-nero.png`.
- `prototipo/`: prima versione in HTML statico, solo come riferimento. È esclusa da lint e build e contiene `LEGGIMI.md` con le fonti.
- **Riquadri "Testo in arrivo":** il componente `Placeholder` (tratteggio arancione) segna i testi che deve ancora mandare Ilaria.

## Brand
- **Colori del logo:** azzurro `#21BAE3`, arancio `#EA5E3B`, giallo `#FAB836`, verde `#26B2A6`, viola `#7C4F9F`.
- **Primario per titoli e bottoni secondari:** `#0B6585`, l'azzurro scurito per avere contrasto. Inchiostro `#1B1D1F`, fondo sabbia `#F6F2EC`.
- **Ogni borgo ha un colore del logo:** Ascea Paese arancio, Ascea Marina azzurro, Mandia verde, Terradura viola, Catona giallo (in `lib/site.ts`, `tones`).

## Comandi
- `npm run dev` → http://localhost:3002, con aggiornamento a ogni modifica.
- Dopo ogni modifica: `npm run lint`, `npm run build`, poi `npm run preview` → http://localhost:4175 (build come in produzione). Porte occupate dagli altri siti: 4173 sito personale, 4174 RLB.
- `?static` in fondo all'indirizzo: pagina senza animazioni, per gli screenshot di controllo.
- **Avviso di sicurezza (17/11/2026):** `next build` segnala una vulnerabilità di Next 16.4.3 (la stessa versione di RLB) e chiude con un errore. L'export in `out/` però è completo. Non serve occuparsene: Francesco sviluppa da UI/UX designer e passa il sito su GitHub ad Alessandro, che lo controlla prima di pubblicarlo sul dominio ufficiale (20/11/2026).

## Aperti
- Testi delle pagine interne (borghi, Velia, Scogliera, Santuario, Il progetto, Dove soggiornare): da Ilaria.
- Link Facebook e Instagram del footer.
- Foto della brochure (Palazzo Ricci, Santuario) e una foto Drive non accessibile (`7CCFEB48….JPEG`).
- Foto di Ascea Paese, presa dalla Pro Loco: verificare che ritragga il capoluogo.
- Posizioni della mappa indicative.
- Microcopy aggiunto da validare con Ilaria: "Tutte le news", "Leggi l’articolo completo", "Esterno", "Scopri di più", "I luoghi simbolo di …", "Gli altri borghi", "Altri luoghi da vivere", "Dove si trova".
- Testi senza riferimenti a strutture ricettive e prenotazioni (richiesta di Ilaria, 18/11/2026): tolti dall'intro della Home e dal testo della mappa; le modifiche alle frasi sono da far validare a Ilaria.
- Versione inglese (il sito attuale ha WPML): da decidere.
- Virtual Tour (campo `tour` dei luoghi, in fondo alla scheda): sul sito attuale c'è solo quello del Sentiero degli Innamorati (`https://realsee.ai/ybkkPVWR`). Al 18/11/2026 realsee.ai risponde "VR non disponibile – contattare il proprietario" anche aperto direttamente: va riattivato da chi gestisce l'account Realsee. Titolo "Virtual Tour" da validare con Ilaria.

## Stato al 17/11/2026 (fine giornata)
- Sito Next.js completo con tutte le pagine; lint ok, export in `out/` completo, verificato in Chrome (desktop e telefono).
- Lavoro salvato in Git e su GitHub: repository **privato** https://github.com/fedullos13/ascea-turismo-360 (branch `main`, dal 18/11/2026). Dopo ogni modifica: commit e `git push`.
- **Anteprima per Ilaria e il team: https://fedullos13.github.io/ascea-turismo-360/** (GitHub Pages). Il workflow `.github/workflows/pages.yml` a ogni push su `main` fa la build con `NEXT_PUBLIC_BASE_PATH=/ascea-turismo-360` e pubblica `out/`. In locale e sul dominio finale il percorso base è vuoto. Per `<img>`, `srcset` e link scritti a mano si usa `asset()` di `lib/base.ts` (i `<Link>` di Next lo aggiungono da soli).
- ⚠️ Il repository è **pubblico** (necessario per GitHub Pages col piano gratuito, scelta di Francesco del 18/11/2026): codice, testi, foto e questo file sono visibili a tutti. Il sito è comunque `noindex`.
- Per ripartire: `npm run dev` (3002) oppure `npm run build` + `npm run preview` (4175).
