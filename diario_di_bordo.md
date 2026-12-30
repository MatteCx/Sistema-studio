# Diario di Bordo — Preparazione Esame PA

Unico file operativo per tracciare stato di partenza, punti di forza/debolezza, prove ex-novo svolte e progressi da qui all'esame.

---

## 1. Obiettivo e Criteri d'Esame

- **Esame**: 2 ore in laboratorio, progetto Python OOP/MVC + SQL + NetworkX + Ricorsione/Ottimizzazione + Flet UI.
- **Punteggio**:
  - **Parte 1 (fino a 21/30)**: verifica in esecuzione con discussione (le print/UI funzionanti sono condizione necessaria; a seguire pulizia architetturale).
  - **Parte 2 (fino a 30/30)**: valutazione sul codice consegnato (ricorsione, backtracking, vincoli, reset, prestazioni).
  - **Laboratori (fino a 2 punti)**: sommati al voto d'esame (**Lode ≥ 31.50**).

---

## 2. Stato di Partenza (Aggiornato al 27/12/2026)

### A. Repository già analizzate (Codice studente)
| Repository | Parte 1 | Parte 2 | Stato |
| :--- | :---: | :---: | :--- |
| `Laboratory-10` | 🟡 Con bug | N/A | SQL senza `LEAST`/`GREATEST`; input `isdigit()` + `RuntimeError` invece di `show_alert`. |
| `Laboratory-11` | ❌ Non svolta | ❌ Non svolta | Solo template docente (CC, DFS/BFS iterativa vs ricorsiva). |
| `Laboratory-12` | ❌ Non svolta | ❌ Non svolta | Solo template docente (cammino minimo NX vs ricorsione). |
| `Exam-Simulation-Laboratory-13` | ✅ Fornita | ✅ Corretta | Buona ricorsione; migliorabile solo overhead `set(ps)`. |
| `Exam--Simulation-UFO` | ❌ Incompleta | ❌ Non svolta | Crash avvio, `networkx` mancante, DTO non hashable, `get_weights` errato. |
| `Exam-Simulation-iTunes` | 🟡 Con bug | ❌ Non svolta | `__hash__` senza `__eq__` + `get_edges` con durata parziale; stato non pulito. |
| `Esame_20-01-2026` | ✅ Solida (bug minori) | 🟡 Bug critici | `450000` hardcoded, `d_min` parsato `MM:SS`, `return` dentro `if`, no reset. |
| `Esame_15-09-2026` | 🟡 Bug UI | 🟡 Bug stato | Migliore struttura complessiva; mancano `update_page()`, reset `best_score`, gestione soluzione vuota. |

### B. Archivio di Riferimento Caricato (Non ancora svolte — anti-spoiler attivo)
- **Appelli / Simulazioni intatte**: `Esame_04-02-2026` (`artsmia.sql`), `Esame_23-06-2026` (`yelp_reduced.sql`), `Esame_24-09-2026` (`flightdelays_reduced.sql`), `Exam-Simulation-Baseball` (`lahmansbaseballdb_small.sql`), `Exam-Simulation-BikeStore` (`bike_store_full.sql`), `Exam-Simulation-Lab12-2025` (`mountain_paths.sql`).
- **Database di corso disponibili**: `Laboratorio-06..09`, `Week08..10` (`parchi_naturali.sql`, `gestione_carburante.sql`, `biblioteche_torino.sql`, `parco_sentieri.sql`, ecc.) + `iTunes.sql`, `flightdelays_reduced.sql`, `genes_small.sql`, `rete_bancaria.sql`, `rete_ferroviaria.sql`, `rete_logistica.sql`, `ufo_sightings.sql`.

---

## 3. Tabella Strutturata: Strengths vs. Weaknesses

| Area | Strengths (Punti di forza) | Weaknesses (Debolezze sistemiche) | Impatto sul voto |
| :--- | :--- | :--- | :--- |
| **Architettura (OOP / MVC)** | Separazione MVC rispettata; uso di `@dataclass` e `id_map`. | Contratti fragili tra `DAO` e `Model` (DTO ricreati in più punti o `__eq__`/`__hash__` incompleti). | **Medio** (P1) |
| **Database & SQL** | Query sempre parametrizzate (`%s`), risorse chiuse, buona padronanza di `JOIN`/`GROUP BY`/`HAVING`/CTE. | Errori di semantica/distrazione (bidirezionalità mancante, valori di test lasciati nella query) scoperti tardi. | **Alto** (P1 e P2) |
| **Grafi (NetworkX)** | Scelta corretta `Graph`/`DiGraph` e primitive NX (`neighbors`, `node_connected_component`, `complete_graph`). | Manca pratica consolidata sui temi di Lab 11–12 (raggiungibilità, CC, cammini minimi). | **Alto** (P1 e P2) |
| **UI Flet & Stato** | Collegamento controlli, alert e `ListView` sul percorso felice. | Stato sporco al 2° click: `update_page()` dimenticati, mancato `.clear()` su dropdown/grafo, `None` non gestito. | **Altissimo** (P1) |
| **Ricorsione & Backtracking** | Schema base assimilato (`append`/`pop`, copia della soluzione ottima). | Mancato reset `best_score`/`best_path`, `return` caso base indentato male, nodo iniziale/caso vuoto non gestiti, no pruning. | **Altissimo** (P2) |
| **Workflow & Debugging** | Capacità di affrontare l'intero tema d'esame. | Debugging o troppo granulare o troppo tardivo: errori SQL emergono solo sulla UI finale. | **Critico** (2 ore) |

### Su cosa lavorare per migliorare (4 leve prioritarie)
1. **Adottare il Metodo dei 3 Checkpoint** (niente più debugging sul blocco gigante):
   - **CP1**: testare ogni query SQL su **DBeaver** prima di scriverla in Python.
   - **CP2**: testare `DAO + DTO + Model` con un `test_model.py` di 5 righe (inclusa doppia chiamata di Parte 2) prima di aprire Flet.
   - **CP3**: collegare la UI e verificare il **Test del Doppio Click**.
2. **Blindare lo stato in Parte 1**: sempre `clear()` su grafo/mappe/dropdown/ListView, sempre controllo `None`, sempre `try/except ValueError` + `show_alert`, sempre `update_page()`.
3. **Standardizzare il contratto DTO/DAO**: `__eq__` + `__hash__` sull'`id`, il `DAO` per gli archi restituisce solo ID e il `Model` risolve via `id_map`.
4. **Rendere "a prova di esame" la Parte 2**: reset completo all'ingresso, `return` sempre fuori dall'`if` interno, validazione del nodo iniziale, gestione pulita di soluzione vuota, `visited: set` + `pop()` ($O(1)$) e upper-bound pruning.

### Matrice Competenze

| Competenza | Baseline (23/12) | Attuale (29/12) | Target |
| :--- | :---: | :---: | :---: |
| OOP, MVC, DTO (`__eq__`, `__hash__`, `id_map`) | 3.0 / 5 | **4.5 / 5** ⬆️ | 5 / 5 |
| SQL / DAO (aggregazioni, parametrizzazione, no DTO duplicati) | 3.5 / 5 | **4.5 / 5** ⬆️ | 5 / 5 |
| NetworkX (grafi, raggiungibilità, `descendants` vs `tournament`) | 3.5 / 5 | **4.0 / 5** ⬆️ | 5 / 5 |
| UI Flet & Controller (validazione, alert, reset, `update_page`) | 2.5 / 5 | **4.0 / 5** ⬆️ | 5 / 5 |
| Ricorsione & Backtracking (casi base, reset, vincoli, cammino semplice) | 3.0 / 5 | **3.0 / 5** ➡️ | 5 / 5 |
| Ottimizzazione & Pruning (taglio `t + dur <= T_max`, upper bound) | 2.0 / 5 | **2.0 / 5** ➡️ | 4 / 5 |
| Workflow & Debugging in 2 ore (3 Checkpoint + velocità P1) | 2.5 / 5 | **3.5 / 5** ⬆️ | 5 / 5 |

---

## 4. Registro Prove Ex-Novo

| # | Data | Repository | DB Usato | Archetipo P1 / P2 | Tempo (P1 / P2) | Esito P1 | Esito P2 | Stima Voto | Note |
| :-: | :--- | :--- | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| 01 | 27/12/2026 | `Simulazione-Esame-PA-01` (v1) | `flightdelays_reduced.sql` | Grafo non orientato `Airport` + 4 vincoli P2 | Interrotta | — | — | — | Interrotta per imprevisto; calibrata troppo "extreme". Analizzato DAO SQL vs Python. |
| 01-bis | 29/12/2026 | [`Simulazione-Esame-PA-01`](https://github.com/MatteCx/Simulazione-Esame-PA-01) | `flightdelays_reduced.sql` | `DiGraph` per Compagnia / Ricorsione `K` tratte, `<= T_max`, `u.state != v.state`, max `n_voli` | ~109m / ~11m+ | ✅ (~19.5/21) | ✅ (29/30 finale `7a77de1`) | **~22/30** (2h) / **29/30** (finale) | Enorme salto su DAO, DTO, UI e backtracking `append`/`pop` + `copy()`. Focus: velocità P1 ≤60m. |
| 02 | 30/12/2026 | [`Simulazione-Esame-PA-02`](https://github.com/MatteCx/Simulazione-Esame-PA-02) | `iTunes.sql` | `nx.Graph` brani per Genere (CC, Δ durata) / Ricorsione sottoinsieme playlist (`<= D_max`, `<= K_alb` per album, max count + tie-break durata) | *In corso* | ⏳ | ⏳ | — | Archetipo complementare (non orientato + subset); Flet ≥ 1.0.4; target P1 ≤ 60 min con `NETWORKX_CHEATSHEET.md`. |

---

## 5. Log delle Sessioni

### 30/12/2026 — Avvio `Simulazione-Esame-PA-02` (iTunes)
- **Attività svolte**:
  - Creata la repository [`MatteCx/Simulazione-Esame-PA-02`](https://github.com/MatteCx/Simulazione-Esame-PA-02) su `iTunes.sql` (già con Flet ≥ 1.0.4 e valori di riferimento verificati su `Blues` e `Jazz`).
  - Obiettivo sessione: applicare `NETWORKX_CHEATSHEET.md` e i 3 Checkpoint per chiudere **Parte 1 ≤ 60 min** e completare **Parte 2 entro le 2 ore**.

### 29/12/2026 (Parte 2) — Valutazione `PA-01-bis` (commit `e57171d` a 0:33 e `d0dd98d` in ritardo)
- **Progressi enormi confermati**:
  - `DAO.get_edges` impeccabile (parametrizzata, solo tuple di ID + pesi, chiusura pulita).
  - `Airport` DTO con `__eq__` e `__hash__` coerenti + `id_map` pulito nel `Model`.
  - Validazione UI completa con `show_alert(...)` su tutti i campi e `.clear()` su dropdown/ListView.
  - Uso efficace di `model_test.py` (Checkpoint 2) e `return` del caso base messo finalmente fuori dall'`if` interno!
- **Punti residui da correggere**:
  - **Velocità Parte 1**: ~1h49m su Parte 1 lascia troppo poco margine per Parte 2 (obiettivo: scendere a **≤ 60 minuti**).
  - **Parte 1 (dettagli)**: stampare anche `out_degree` nei Top 5 hub, resettare `ddStartAirport.value = None` al rebuild, usare `nx.descendants(G, start)` invece di `nx.tournament.is_reachable` in un ciclo, aggiungere `self._view.update_page()`.
  - **Parte 2 (5 bug ricorsione)**: (1) `point.state != el.state` invece di `el.state not in set(... for el in ps)`; (2) controllo cammino semplice `el not in ps`; (3) partire con `ps = [start_airport]` per non perdere l'ultimo nodo; (4) resettare `optimal_tour` e `best_n_flights` all'inizio di `find_optimal_tour`; (5) potare `t + dur <= max_time` prima di ricorrere + stampare in UI.

### 29/12/2026 (Parte 1) — Analisi DAO (SQL vs Python) e avvio `PA-01-bis`
- **Attività svolte**:
  - Analizzato il trade-off SQL vs Python sul DAO di `PA-01` (quando fermarsi su SQL e spostare 5 righe in Python nel `Model`).
  - Sostituita la traccia in [`MatteCx/Simulazione-Esame-PA-01`](https://github.com/MatteCx/Simulazione-Esame-PA-01) con **PA-01-bis** (*Rete di Voli per Compagnia Aerea*), già pronta per **Flet ≥ 1.0.4** (`ft.run(main)`, `ft.Button(content=...)`) e con valori di riferimento verificati su `JetBlue Airways` e `Delta Air Lines Inc.`.
- **Prossimo passo**:
  - Completare `PA-01-bis` applicando il metodo dei 3 Checkpoint, pushare su GitHub e fare la valutazione d'esame.

### 27/12/2026 — Creazione Simulazione Ex-Novo #01 e aggiornamento Baseline
- **Attività svolte**:
  - Verificate tutte le nuove repository caricate (appelli non svolti mantenuti intatti con regola anti-spoiler + catalogo DB del corso).
  - Aggiornati `AGENTS.md` (protocollo ufficiale di creazione prove ex-novo + metodo 3 Checkpoint) e `diario_di_bordo.md` (tabella Strengths/Weaknesses + 4 leve di miglioramento).
  - Creata la repository [`MatteCx/Simulazione-Esame-PA-01`](https://github.com/MatteCx/Simulazione-Esame-PA-01) con progetto embrionale stile docente su `flightdelays_reduced.sql` e valori di riferimento verificati.
- **Prossimo passo**:
  - Svolgere `Simulazione-Esame-PA-01` (idealmente cronometrata in 2 ore applicando il metodo dei 3 Checkpoint), fare push e richiedere la valutazione completa.

### 23/12/2026 — Setup Sistema di Studio e Audit Iniziale
- **Attività svolte**:
  - Eseguito audit completo delle 8 repository iniziali (`Laboratory-10..12`, `Exam-Simulation-Laboratory-13`, `UFO`, `iTunes`, `Esame_20-01-2026`, `Esame_15-09-2026`).
  - Creata la repository `MatteCx/Sistema-studio` (`README.md`, `AGENTS.md`, `diario_di_bordo.md`).
