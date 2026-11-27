# Iblei Groove — Live Band in Sicilia & Bass Rig

Progetto personale sviluppato con **Bootstrap 5** per consolidare Grid System (`container > row > col`), breakpoint mobile-first, `row-cols-*`, utility class, componenti interattivi e variabili CSS `:root` (`rem` vs `em`).

## Scaletta di sviluppo (step by step)

1. **Step 1 — Setup, variabili `:root`, Navbar e Hero** *(completato)*:
   - Inizializzazione repository con `.gitignore`, importazione CDN CSS e JS Bundle di Bootstrap 5.3.8.
   - Variabili `:root` in `css/style.css` e uso di `rem` (spaziatura bordo hero) ed `em` (spaziatura lettere del badge).
   - Componente `navbar-expand-lg` con menu hamburger funzionante su mobile e sezione Hero con utility Flexbox responsive (`flex-column flex-sm-row`, `text-center text-lg-start`).
2. **Step 2 — Il Progetto & Griglia Date Live in Sicilia** *(completato)*:
   - Sezione `#progetto` con griglia asimmetrica (`col-12 col-lg-7` + `col-12 col-lg-5`) e **nidificazione** (`row row-cols-2 g-3` interna per i 4 riquadri riepilogativi).
   - Sezione `#date-live` con `row row-cols-1 row-cols-md-2 row-cols-lg-3 g-4`, componenti `.card h-100`, `.badge` posizionati in assoluto (`position-absolute top-0 end-0 m-3`) e pulsanti allineati sul fondo con Flexbox (`d-flex flex-column` + `mt-auto`).
3. **Step 3 — Catalogo Strumentazione (Bass Rig)** *(completato)*:
   - Sezione `#strumentazione` con griglia a 4 colonne responsive (`row row-cols-1 row-cols-md-2 row-cols-xl-4 g-4`), card dedicate ai 4 bassi elettrici con badge tecnici e immagini locali in formato `3:1`.
   - Barra riepilogativa della catena audio con `.col-auto` e `.col` per dimostrare la ripartizione automatica dello spazio in base al contenuto.
4. **Step 4 — Tech Rider (Accordion), Form Booking e Footer**:
   - Componenti interattivi Bootstrap (Accordion per scheda tecnica da palco, Form contatti/booking e Footer).
