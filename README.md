# Dashboard Divario Salariale Ticino

Webapp sul divario retributivo tra il Canton Ticino e il resto della Svizzera,
tra lavoratori residenti e frontalieri, e sull'effetto del cambio EUR/CHF sui salari.
Dati USTAT (Cantone Ticino), UST (Ufficio federale di statistica) e BCE per i cambi.

## Cosa contiene

- **5 KPI**: mediana Ticino vs Svizzera (settore privato), divario TI–CH, divario frontalieri–residenti, cambio EUR/CHF live
- **Cambio EUR/CHF in tempo reale** (tassi BCE via [Frankfurter API](https://frankfurter.dev), gratuita e senza chiave, con fallback su open.er-api.com) + storico a 5 anni
- **Salari in euro**: le mediane 2024 convertite al cambio del giorno
- **Comparatore personale**: inserisci il tuo stipendio CHF e vedi dove ti collochi (residente o frontaliere), con equivalente in EUR — calcolo tutto lato client
- **Grafico trend** mediana Ticino vs Svizzera (2022 → 2024)
- **Andamento del divario** in % nel tempo
- **Confronto regionale** (Ticino / media CH / Zurigo)
- **Divario per settore** (riferimento nazionale)
- **Le regole del gioco e le loro falle**: 6 punti documentati in cui la regolamentazione non protegge
  i salari (dumping non punibile senza minimi vincolanti, mozione Ettlin, minimo cantonale al 55% della
  mediana nazionale, controlli a campione ~9%, regime di notifica per distacchi/padroncini, doppio
  regime fiscale vecchi/nuovi frontalieri) — ognuno con fonte linkata
- **I tuoi diritti**: strumenti concreti e gratuiti per verificare il proprio salario minimo, segnalare
  abusi (USML/Tripartita), recuperare arretrati (cause di lavoro < 30.000 CHF senza spese processuali)
  e farsi assistere (Unia, OCST, UFIS)
- Sezione di contesto e note metodologiche

## Come avviarla

È un singolo file HTML autonomo. Basta aprirlo nel browser:

```
open index.html
```

Nessuna dipendenza da installare: Chart.js viene caricato da CDN e i cambi
arrivano da API pubbliche gratuite. Senza connessione la dashboard funziona
comunque con un cambio indicativo (segnalato come "offline").

## Struttura del progetto

```
dashboard-ticino/
├── index.html      # la dashboard (single-file)
├── data/           # dataset grezzi (CSV/JSON) da aggiungere
└── README.md
```

## Idee per i prossimi step

- [x] Comparatore personale interattivo: l'utente inserisce il proprio stipendio e vede dove si colloca
- [x] Cambio EUR/CHF live con storico e conversione dei salari in euro
- [ ] Sostituire i dati inline con file in `data/` caricati dinamicamente
- [ ] Aggiungere dati per settore specifici del Ticino (non solo riferimento nazionale)
- [ ] Aggiornare il dataset alla prossima rilevazione salariale biennale
- [ ] Pubblicare online gratis (Netlify / Vercel / GitHub Pages)

## Fonti dati

- USTAT — Ufficio di statistica del Cantone Ticino
- UST/BFS — Ufficio federale di statistica
- BCE — tassi di cambio di riferimento, via Frankfurter API (aggiornati nei giorni lavorativi)
- Rassegna stampa: tvsvizzera.it, cdt.ch, swissinfo.ch, tio.ch

**Nota sul comparatore:** la "mediana frontalieri" è una stima derivata applicando
il divario del 19,4% alla mediana ticinese del settore privato.

**Nota:** i dati per settore sono a livello svizzero (riferimento) e non specifici del Ticino.
Le cifre sono mediane lorde mensili nel settore privato, salvo dove indicato "tutti i settori".

## Note

Progetto creato come esercizio di portfolio (vibe coding).
