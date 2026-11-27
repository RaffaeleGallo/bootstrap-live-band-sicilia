# Iblei Groove — Live Band in Sicilia & Bass Rig

Progetto personale sviluppato con **Bootstrap 5** per consolidare Grid System (`container > row > col`), breakpoint mobile-first, `row-cols-*`, utility class, componenti interattivi e variabili CSS `:root` (`rem` vs `em`).

## Scaletta di sviluppo (step by step)

1. **Step 1 — Setup, variabili `:root`, Navbar e Hero** *(completato)*:
   - Inizializzazione repository con `.gitignore`, importazione CDN CSS e JS Bundle di Bootstrap 5.3.8.
   - Variabili `:root` in `css/style.css` e uso di `rem` (spaziatura bordo hero) ed `em` (spaziatura lettere del badge).
   - Componente `navbar-expand-lg` con menu hamburger funzionante su mobile e sezione Hero con utility Flexbox responsive (`flex-column flex-sm-row`, `text-center text-lg-start`).
2. **Step 2 — Il Progetto & Griglia Date Live in Sicilia**:
   - Sezione presentazione in griglia asimmetrica + card degli eventi live nel Sud-Est siciliano con `row-cols-*` e badge.
3. **Step 3 — Catalogo Strumentazione (Bass Rig)**:
   - Griglia responsive a 4 colonne (`1 -> 2 -> 4`) dedicata ai bassi elettrici utilizzati dal vivo.
4. **Step 4 — Tech Rider (Accordion), Form Booking e Footer**:
   - Componenti interattivi Bootstrap (Accordion per scheda tecnica da palco, Form contatti/booking e Footer).
