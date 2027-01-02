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

| Competenza | Baseline (23/12) | Attuale (02/01) | Target |
| :--- | :---: | :---: | :---: |
| OOP, MVC, DTO (`__eq__`, `__hash__`, `id_map`) | 3.0 / 5 | **4.5 / 5** ➡️ | 5 / 5 |
| SQL / DAO (aggregazioni, parametrizzazione; semplificare `get_edges`) | 3.5 / 5 | **4.5 / 5** ➡️ | 5 / 5 |
| NetworkX (grafi, CC, `node_connected_component`, `descendants`) | 3.5 / 5 | **4.5 / 5** ➡️ | 5 / 5 |
| UI Flet & Controller (validazione, alert, `None`, `ListView` P1+P2) | 2.5 / 5 | **4.5 / 5** ⬆️ | 5 / 5 |
| Ricorsione & Backtracking (tutti e 3 gli archetipi completati!) | 3.0 / 5 | **4.5 / 5** ⬆️ | 5 / 5 |
| Ottimizzazione & Pruning | 2.0 / 5 | **3.5 / 5** ⬆️ | 4 / 5 |
| Workflow & Debugging in 2 ore (P1: 109m → 90m → **76m**, P1+P2 in 2h!) | 2.5 / 5 | **4.5 / 5** ⬆️ | 5 / 5 |

---

## 4. Registro Prove Ex-Novo

| # | Data | Repository | DB Usato | Archetipo P1 / P2 | Tempo (P1 / P2) | Esito P1 | Esito P2 | Stima Voto | Note |
| :-: | :--- | :--- | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| 01 | 27/12/2026 | `Simulazione-Esame-PA-01` (v1) | `flightdelays_reduced.sql` | Grafo non orientato `Airport` + 4 vincoli P2 | Interrotta | — | — | — | Interrotta per imprevisto; calibrata troppo "extreme". |
| 01-bis | 29/12/2026 | [`Simulazione-Esame-PA-01`](https://github.com/MatteCx/Simulazione-Esame-PA-01) | `flightdelays_reduced.sql` | `DiGraph` per Compagnia / Ricorsione `K` tratte, `<= T_max`, `u.state != v.state` | ~109m / ~11m+ | ✅ (~19.5/21) | ✅ (29/30 finale) | **~22/30** (2h) / **29/30** (finale) | Salto enorme su DAO, DTO, UI e backtracking in-place. |
| 02 | 30/12/2026 | [`Simulazione-Esame-PA-02`](https://github.com/MatteCx/Simulazione-Esame-PA-02) | `iTunes.sql` | `nx.Graph` brani per Genere (CC, Δ durata) / Ricorsione sottoinsieme (`idx`, `<= D_max`, `<= K_alb`) | **~90m** / fuori tempo | ✅ (~18.5/21) | 🟡 (~4/9 in `model.py`, UI P2 mancante) | **~18.5/30** (solo P1) / **~22.5/30** (con P2) | **-19 min su Parte 1!** NetworkX impeccabile con cheatsheet; assimilato pattern subset `idx`/`i+1`. |
| 03 | 02/01/2027 | [`Simulazione-Esame-PA-03`](https://github.com/MatteCx/Simulazione-Esame-PA-03) | `genes_small.sql` | `nx.Graph` geni per Localizzazione / Ricorsione cammino variabile (`>= S_arco`, pesi crescenti, `u.chr != v.chr`) | **76m** / **43m** (tot **1h59m**) | ✅ (**20.5/21**) | ✅ (**8.0/9** con debug 1m) | **28.5 / 30** *(27.5 a 0:10)* | **Prima prova completata interamente entro le 2 ore!** Collo di bottiglia misurato: 54m su Setup+Query+Grafo (CTE ridondante in `get_edges`). |

---

## 5. Log delle Sessioni

### 02/01/2027 — Svolgimento e Radiografia Tempi `Simulazione-Esame-PA-03` (genes_small)
- **Risultato**: **28.5 / 30** (Parte 1: 20.5/21, Parte 2: 8.0/9 su `b4a28aa`; 27.5/30 a 0:10 prima del fix di reset 2 righe). **Prima simulazione chiusa completamente (P1 + P2 + UI) entro le 2 ore!**
- **Radiografia tempi per fase**:
  - Fase 1 (DTO + `get_nodes` + inizio UI): **25m 48s**
  - Fase 2 (`get_edges` + `build_graph` + `model_test.py`): **28m 07s** *(principale collo di bottiglia: CTE `with base as (...)` che ripeteva `get_nodes` invece di filtrare su `self._index` in Python)*
  - Fase 3 (Parte 1.2 + UI Parte 1): **22m 06s** → **Totale Parte 1: 76m 01s** (-33 min rispetto a `PA-01-bis`!)
  - Fase 4 (Ricorsione Parte 2 + `model_test.py`): **31m 30s**
  - Fase 5 (UI Parte 2 + test): **12m 19s** → **Totale Parte 2: 43m 49s**
- **Micro-dettagli residui**: `<` invece di `<=` per `edge_threshold` (`model/model.py:84`), `self._index.clear()` e `ddGene.value = None` al rebuild, pulizia import inutili generati da PyCharm.
- **Considerazioni oneste sulla difficoltà & Note per la prossima sessione**:
  - `PA-03` era leggermente più lineare lato SQL (niente `LEAST`/`GREATEST`, niente self-join su `playlist_track`) e centrata sulle zone di comfort (grafo non orientato + cammino ricorsivo su `neighbors`), ma aveva comunque complessità piena da esame reale (3 tabelle, duplicati su `funzione`, 3 vincoli simultanei in P2). Gran parte della sensazione di "facilità" viene dal fatto che ormai gestisci DTO, NetworkX, `model_test.py` e UI senza blocchi.
  - **Zone su cui lavorare nella prossima sessione** (per essere blindato anche se all'esame esce una traccia *fuori* dalla zona di comfort):
    1. **Ricorsione a sottoinsiemi / combinazioni (`idx` / `i + 1`)** con budget e contatori (`dict` resettato + controllo nodo iniziale) — ripasso mirato + pratica in 2 ore.
    2. **Aggregazione bidirezionale di archi non orientati** (`A->B` e `B->A` con valori diversi da combinare) gestita rapidamente in Python (`min(u, v), max(u, v)` + `defaultdict`) senza perdere tempo su `LEAST`/`GREATEST`.
    3. **Cammini minimi pesati NetworkX** (`nx.shortest_path(..., weight=...)` + `nx.has_path`) integrati in una prova completa.
    4. **Taglio tempi in Fase 2**: in `get_edges` evitare CTE che ripetono `get_nodes` e filtrare in Python su `self._index` (-15 min netti).

### 30/12/2026 — Svolgimento e Valutazione `Simulazione-Esame-PA-02` (iTunes)
- **Progressi confermati**:
  - **Tempo Parte 1 sceso da ~109m a ~90m (-19 minuti!)** lasciando ~30 minuti per Parte 2.
  - Uso impeccabile di `NETWORKX_CHEATSHEET.md` (`number_connected_components`, `connected_components`, `node_connected_component`) e CTE SQL pulitissima in `DAO.get_edges`.
  - Assimilato l'archetipo ricorsivo a **sottoinsiemi con `idx` / `i + 1`** + backtracking in-place `append`/`pop` + `ps.copy()`.
- **Bug da eliminare per salire a 27–30**:
  - **Parte 1**: `int(ddTrack.value)` chiamato prima del check `is None` (`TypeError`); mancato check `ddGenre.value is None`; `ddTrack` non ordinato e `value = None` mancante; vicini tagliati a `[:5]` invece dell'elenco completo; somma durate arrotondate per singolo brano.
  - **Parte 2**: `self.counter` non resettato e `KeyError` se `start_track` è isolato/unico del suo album; mancato reset di `optimum_playlist` e `total_duration`; mancato check `start_track.milliseconds <= max_duration_ms`; `<` invece di `<=` su `max_duration_ms`; `handle_create_playlist` ancora `pass`.
- **Prossimo passo**:
  - Continuare a ridurre Parte 1 verso **≤ 60–70 min** e fare una mini-pratica mirata sugli algoritmi ricorsivi (reset + check nodo iniziale + casi limite) prima di `PA-03`.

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
