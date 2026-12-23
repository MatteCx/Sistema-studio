# Sistema di Studio — Preparazione Esame Python

Repository personale per tracciare i progressi, seguire la roadmap di preparazione ed eliminare gli errori ricorrenti emersi dai laboratori e dalle simulazioni d'esame.

## Obiettivo d'Esame

- **Durata**: ~2 ore in laboratorio su progetto embrionale fornito dal docente.
- **Struttura del punteggio**:
  - **Parte 1 (fino a 21 punti)**: architettura OOP/MVC, interrogazione DB (DAO/SQL), costruzione grafo NetworkX, analisi di base e interfaccia Flet — **verificata mediante esecuzione e discussione**.
  - **Parte 2 (fino a 30 punti)**: programmazione ricorsiva, backtracking, algoritmi di ricerca e ottimizzazione — valutata sul codice consegnato.
  - **Bonus Laboratori (fino a 2 punti)**: esercitazioni di laboratorio verificate insieme all'esame.
  - **Lode**: raggiungimento di **≥ 31.50** (30 esame + 2 laboratori).
- **Materiale consentito**: tutto il materiale del corso, appunti cartacei e **digitali** (inclusi questi file!).

## Indice dei File

| File | Scopo | Quando usarlo |
| :--- | :--- | :--- |
| [`ROADMAP.md`](./ROADMAP.md) | Piano di studio strutturato in 4 fasi da qui all'esame | Per decidere cosa fare in ogni sessione |
| [`PROGRESSI.md`](./PROGRESSI.md) | Stato di tutte le 8 repo + diario delle sessioni e simulazioni | Alla fine di ogni sessione di studio |
| [`ERRORI_RICORRENTI.md`](./ERRORI_RICORRENTI.md) | Catalogo dei bug reali trovati nelle tue repo con fix e pattern corretti | Prima di iniziare a scrivere codice e in fase di debug |
| [`CHECKLIST_ESAME.md`](./CHECKLIST_ESAME.md) | Prontuario operativo rapido (DTO, DAO, Model, UI, Ricorsione) | Durante le simulazioni cronometrate e **il giorno dell'esame** |

## Fotografia Iniziale (Baseline al 23/12/2026)

| Repository | Parte 1 | Parte 2 | Stato |
| :--- | :---: | :---: | :--- |
| `Laboratory-10` | ⚠️ Bug critici | N/A | Da correggere (SQL bidirezionale + alert input) |
| `Laboratory-11` | ❌ Non svolta | ❌ Non svolta | Da svolgere da zero |
| `Laboratory-12` | ❌ Non svolta | ❌ Non svolta | Da svolgere da zero |
| `Exam-Simulation-Laboratory-13` | ✅ Fornita | ✅ Corretta | Da rifinire solo per performance (`visited` set) |
| `Exam--Simulation-UFO` | ❌ Incompleta/crash | ❌ Non svolta | Da completare interamente |
| `Exam-Simulation-iTunes` | ⚠️ Bug archi/stato | ❌ Non svolta | Da correggere Parte 1 + fare Parte 2 |
| `Esame_20-01-2026` | ✅ Solida (bug minori) | ⚠️ Bug critici | Da correggere 4 bug chiave in Parte 2 |
| `Esame_15-09-2026` | ⚠️ Bug UI (`update_page`) | ⚠️ Bug reset/edge case | Quasi pronta: mancano pochi fix mirati |

## Regola d'Oro dello Studio

> Non considerare **nessun esercizio completato** finché non supera il **"Test del Doppio Click"**: eseguire Parte 1 e Parte 2 due volte consecutive con parametri diversi, input vuoti/invalidi, dropdown non selezionati e caso "nessuna soluzione trovata", senza alcun crash.
