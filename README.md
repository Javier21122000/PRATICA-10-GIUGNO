# 🛒 EpiShop — E-Commerce Interface

EpiShop è un'interfaccia e-commerce responsive e moderna sviluppata con **Bootstrap 5** e potenziata con **SASS (SCSS)**. Il progetto include un sistema dinamico di cambio tema (Light/Dark Mode) gestito tramite JavaScript e proprietà SASS personalizzate.

## ✨ Funzionalità principali

- 🌓 **Dynamic Dark Mode**: Passaggio fluido tra tema chiaro e tema scuro tramite toggle dedicato.
- 📱 **Full Responsive Layout**: Interfaccia ottimizzata per smartphone, tablet e computer grazie alla griglia di Bootstrap.
- 🎨 **SASS Architecture**: Utilizzo di variabili riutilizzabili, mixin e strutture annidate (Nesting) per un codice pulito.
- 📦 **Modali Indipendenti**: Finestre pop-up dedicate per visualizzare i dettagli specifici di ogni singolo prodotto.
- 🚀 **Effetti Visivi Fluidi**: Transizioni animate sui cambi di colore, ombre e micro-interazioni al passaggio del mouse sulle card.

## 🛠️ Tecnologie utilizzate

- **HTML5**: Struttura semantica della pagina.
- **Bootstrap v5.3.3**: Framework CSS per componenti e reattività.
- **SASS (SCSS)**: Preprocessore per la gestione avanzata degli stili.
- **JavaScript (Vanilla)**: Logica per la manipolazione del DOM e gestione del tema scuro.

## 📁 Struttura dei file

```text
├── index.html          # Struttura HTML principale del sito
├── script.js           # Logica JavaScript per il toggle del tema
├── _variables.scss     # Variabili SASS (colori, ombre, bordi)
├── style.scss          # Foglio di stile principale in SASS (con Mixin e Nesting)
└── style.css           # File CSS finale compilato da SASS (letto dal browser)
```

## 🚀 Come avviare il progetto localmente

### 1. Clonare il repository

```bash
git clone https://github.com
cd epishop
```

### 2. Compilare SASS in modalità Watch

Per modificare gli stili e compilare automaticamente il file CSS finale, assicurati di avere SASS installato e lancia il seguente comando nel terminale:

```bash
npx sass style.scss style.css --watch
```

### 3. Aprire il sito

Apri direttamente il file `index.html` nel tuo browser preferito o avvialo tramite un server locale (es. Live Server su VS Code).

---

_Sviluppato a scopo didattico per dimostrare l'integrazione tra Bootstrap 5, SASS avanzato e logica JavaScript._
