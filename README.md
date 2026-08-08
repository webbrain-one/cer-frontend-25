

# 📘 Cer Frontend 25 - Materiali Didattici

Repository contenente gli esempi pratici, i file di riferimento e le esercitazioni per un corso introduttivo allo sviluppo web. Il materiale è strutturato per moduli progressivi, coprendo le basi di HTML, CSS, PHP e JavaScript con commenti esplicativi e attività pratiche.

## 📁 Struttura del Progetto

- **`01 - Introduzione all'HTML/`**
  - Struttura semantica HTML5 (`header`, `main`, `footer`, `nav`, ecc.)
  - Introduzione al CSS: selettori, proprietà, `display`, flexbox e pseudo-classi
  - Navigazione, link interni/esterni e organizzazione dei documenti
- **`02 - Linguaggio PHP/`**
  - Variabili, tipi di dati primitivi e array associativi/indici
  - Strutture condizionali (`if/else`, `switch`) e operatori logici
  - Cicli (`for`, `while`, `foreach`) e controllo del flusso
  - Funzioni, manipolazione di stringhe e formattazione date
- **`03 - Linguaggio JS/`**
  - Fondamenti di JavaScript: variabili (`var`/`let`/`const`), tipi, operatori
  - Manipolazione del DOM, query selector ed eventi
  - Interazione utente (`prompt`, `alert`, form dinamic)
  - Logica di controllo, iterazione e concatenazione

## 🛠️ Installazione e Requisiti

Non sono richiesti pacchetti esterni, dependency manager o tool di build. Il progetto è composto da file statici e script server-side basilari.

- **Per HTML/CSS/JS:** Non è necessario alcun software aggiuntivo. I file possono essere aperti direttamente nel browser moderno.
- **Per PHP:** È richiesto un ambiente che supporti PHP. Puoi utilizzare:
  - Server locali: XAMPP, MAMP, Laragon, WAMP
  - Server integrato di PHP (nativo):
    ```bash
    cd "02 - Linguaggio PHP"
    php -S localhost:8000
    ```

## ▶️ Utilizzo

1. **Demo e Esempi:** Ogni cartella modulare contiene un file `index.[html|php]` che funge da punto di ingresso e dimostra i concetti trattati nella lezione.
2. **Esercitazioni:** All'interno di ciascuna cartella è presente la sottocartella `esercitazioni/`. I file `.html`, `.php` e `.js` contengono istruzioni dettagliate nei commenti. Segui i prompt per completare le attività e testare le soluzioni nel browser.
3. **Esecuzione:** 
   - Per i moduli HTML/JS: fai doppio clic sul file o usa un live server (es. VS Code Live Server).
   - Per il modulo PHP: assicurati che i file siano serviti tramite un server PHP e naviga a `http://localhost:8000/index.php` (o al file dell'esercizio specifico).

## 📝 Note
- Tutti i commenti, le istruzioni e i prompt sono redatti in italiano a scopo didattico.
- Il codice è pensato per essere modificato, testato e studiato passo dopo passo.
- Per segnalare errori o chiedere chiarimenti, apri un'Issue nel repository o contatta il referente del corso.
