# Iblei Groove — Live Band in Sicilia & Bass Rig

Progetto personale sviluppato con **Bootstrap 5** per consolidare Grid System (`container > row > col`), breakpoint mobile-first, `row-cols-*`, utility class, componenti interattivi e variabili CSS `:root` (`rem` vs `em`).

## Scaletta di sviluppo (step by step)

1. **Step 1 — Setup, variabili `:root`, Navbar e Hero** *(completato)*:
   - Inizializzazione repository con `.gitignore`, importazione CDN CSS e JS Bundle di Bootstrap 5.3.8.
   - Variabili `:root` in `css/style.css` e uso di `rem` (spaziatura bordo hero) ed `em` (spaziatura lettere del badge).
   - Componente `navbar-expand-lg` con menu hamburger funzionante su mobile e sezione Hero con utility Flexbox responsive (`flex-column flex-sm-row`, `text-center text-lg-start`).
2. **Step 2 — Il Progetto & Griglia Date Live in Sicilia** *(completato)*:
   - Sezione `#progetto` con griglia asimmetrica (`row-cols-1` sul padre, `col col-lg-7` + `col col-lg-5` sui figli) e **nidificazione** (`row row-cols-2 g-3` interna per i 4 riquadri riepilogativi).
   - Sezione `#date-live` con `row row-cols-1 row-cols-md-2 row-cols-lg-3 g-4`, componenti `.card h-100`, `.badge` posizionati in assoluto (`position-absolute top-0 end-0 m-3`) e pulsanti allineati sul fondo con Flexbox (`d-flex flex-column` + `mt-auto`).
3. **Step 3 — Catalogo Strumentazione (Bass Rig completo)** *(completato)*:
   - Sezione `#strumentazione` articolata in **3 griglie responsive a 4 colonne** (`row row-cols-1 row-cols-md-2 row-cols-xl-4 g-4`, totale **12 schede**):
     - **Bassi Elettrici**: Fender Jazz Bass MIJ Maui Blue, Music Man DarkRay 4, Music Man DarkRay 5, Dingwall D-Roc 5.
     - **Testate e Casse**: Darkglass Alpha·Omega 500, Ampeg Micro-VR Head, Darkglass DG410N, Ampeg SVT-210AV.
     - **Pedaliera & Wireless**: Darkglass Anagram, Eventide H9 Gen 2, BOSS XS-1 Poly Shifter, Line 6 Relay G30.
   - Barra riepilogativa della catena del segnale con `.col-auto` e `.col` per dimostrare la ripartizione automatica dello spazio in base al contenuto.
4. **Step 4 — Tech Rider (Accordion), Form Booking, Modal e Footer** *(completato)*:
   - Sezione `#tech-rider` con `.alert`, `.accordion` a tre pannelli dedicati a stack Club/Piazza, linea diretta FOH e alimentazione/wireless, più `.modal` con la tabella Input Patch per il fonico.
   - Sezione `#booking` centrata (`row row-cols-1 justify-content-center` → `col col-lg-8`) con controlli `.form-control`, `.form-select`, `.form-check` e `.modal` di anteprima dimostrativa.
   - `<footer>` responsive con utility Flexbox (`flex-column flex-md-row`, `justify-content-between`).
5. **Step 5 (Bonus) — Centralizzazione di `text-white` e `row-cols-*` su tutte le sezioni** *(completato)*:
   - **Centralizzazione `text-white`**: definita sui contenitori padre (`<header>`, griglia KPI in `#progetto`, barra `D.I. READY` e `<footer>`), eliminando le ripetizioni sui singoli box scuri/elementi figli e usando `text-dark` solo sulle eccezioni con `bg-light`.
   - **Semplificazione con `row-cols-*`**: esteso `row-cols-*` anche alle righe di `#progetto`, `#tech-rider` e alla griglia dei campi del form `#booking` (`row row-cols-1 row-cols-md-2 g-3` con `.col` per i 4 campi affiancati e `col-12 col-md-12` per le eccezioni a tutta larghezza).

## Revisione finale

- Griglia mobile-first e bonus `row-cols-*` / `text-white` mantenuti, senza modificare i margini di `.container`, `.row` e `.col`.
- Calendario esplicitamente dimostrativo, con date di esempio del 2025: non è un elenco di eventi futuri.
- Form puramente visivo: nessun invio, salvataggio o validazione alla pressione del pulsante di anteprima (`type="button"`). Per un form operativo servono gestione dell’invio e validazione.
- Navbar sticky solo da `lg` (992px), spazio per le ancore su desktop, badge e link del footer a capo sugli schermi stretti.
- Scorrimento animato disattivato quando l’utente preferisce movimento ridotto.
