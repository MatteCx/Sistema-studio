# Roadmap di Preparazione all'Esame

Piano progressivo suddiviso in **4 fasi** costruito sui punti di forza e sulle lacune emerse dall'analisi delle 8 repository.

---

## Fase 1 — Copertura delle Lacune di Laboratorio (Fondamenta + 2 pt Bonus)
**Obiettivo**: colmare gli argomenti mancanti (`Laboratory-11` e `Laboratory-12`) e fissare i pattern SQL/UI di base (`Laboratory-10`).

- [ ] **Fix `Laboratory-10`**
  - [ ] Correggere la query in `DAO` aggregando i bonifici in modo **non orientato** (`LEAST(id_filiale_origine, id_filiale_destinazione)`, `GREATEST(...)`) ed escludendo self-loop (`<>`).
  - [ ] Spostare `self.G.clear()` dentro `Model.costruisci_grafo()` (rispetto MVC).
  - [ ] Sostituire `isdigit()` + `raise RuntimeError` nel Controller con `try/except ValueError` su `float(...)` + `self._view.show_alert(...)`.
- [ ] **Completare `Laboratory-11` (Rete Ferroviaria)**
  - [ ] Creare DTO `Stazione` con `@dataclass`, `__eq__` e `__hash__` su `id`.
  - [ ] Implementare `DAO` + costruzione grafo non orientato non pesato (`nx.Graph`) filtrato per `anno <= year`.
  - [ ] Implementare componenti connesse e grado dei nodi.
  - [ ] Implementare e confrontare **almeno 2 tecniche di raggiungibilità**: NetworkX (`dfs_tree`/`bfs_tree`), DFS ricorsiva e BFS/DFS iterativa (`visitati` / `da_visitare`).
- [ ] **Completare `Laboratory-12` (Rete Logistica)**
  - [ ] Creare DTO `Magazzino` / `Rotta` e costruire il grafo pesato (`distanza * fattore_strada`).
  - [ ] Implementare calcolo peso minimo/massimo e conteggio archi rispetto alla soglia `S`.
  - [ ] Implementare Parte 2 (UI + Controller + Model): cammino minimo con archi di peso `> S` e almeno 2 archi, sia con **NetworkX** che con **ricorsione**.

**Criterio di uscita Fase 1**: tutti e 3 i laboratori funzionano end-to-end, superano il test del doppio click e i relativi commit sono pushati su GitHub.

---

## Fase 2 — Blindare la Parte 1 (Obiettivo: 21/21 garantiti in ≤ 50 minuti)
**Obiettivo**: rendere impeccabile la costruzione di DTO, DAO, grafi e UI, eliminando i bug di stato sporco.

- [ ] **Correggere e completare Parte 1 di `Exam-Simulation-iTunes`**
  - [ ] Aggiungere `__eq__` coerente con `__hash__` in `Album`.
  - [ ] Modificare `DAO.get_edges` affinché restituisca solo `(playlist_id, album_id)` (o coppie di ID) e risolva i nodi tramite `self._id_map`, senza creare `Album` duplicati con durata parziale.
  - [ ] Aggiungere `self._graph.clear()`, reset `self._id_map`, `dd_album.options.clear()`, `dd_album.value = None`, controllo `selected_album is None`.
- [ ] **Completare Parte 1 di `Exam--Simulation-UFO`**
  - [ ] Rimuovere la chiamata duplicata `populate_dd()` in `UI/view.py`.
  - [ ] Sistemare indentazione di `__str__`/`__repr__` e rendere `State` hashable (`__eq__`/`__hash__` su `id`).
  - [ ] Importare `networkx`, inizializzare `self._graph = nx.Graph()` e `self._id_map = {}`.
  - [ ] Correggere `DAO.get_weights(year, shape)` evitando il prodotto cartesiano (contare gli avvistamenti per stato o su `s.state = n.state1 OR s.state = n.state2`).
  - [ ] Popolare `dd_shape` (non `dd_year`!) con `.clear()` e `self._view.update()`, e stampare la somma dei pesi incidenti per stato.
- [ ] **Rifinire Parte 1 di `Esame_15-09-2026` e `Esame_20-01-2026`**
  - [ ] Aggiungere i `self._view.update_page()` mancanti in `Esame_15-09-2026`.
  - [ ] Aggiungere ordinamento esplicito dei vicini e del dropdown in `Esame_15-09-2026`.
  - [ ] Aggiungere `.clear()` del dropdown e controlli su `dd.value is None` in entrambi gli appelli.

**Criterio di uscita Fase 2**: sei in grado di completare la Parte 1 di una traccia nuova in **45–50 minuti** senza errori di stato o crash UI.

---

## Fase 3 — Padronanza della Parte 2 (Obiettivo: 28–30/30 con Ricorsione & Pruning)
**Obiettivo**: padroneggiare i 3 archetipi di ricorsione d'esame (cammino massimo pesato, sottoinsieme ottimo con vincolo di budget/durata, ciclo/itinerario di lunghezza fissa `K`) scrivendo codice pulito, corretto e veloce.

- [ ] **Correggere Parte 2 di `Esame_20-01-2026`**
  - [ ] Rimuovere `450000` hardcoded in `DAO.find_valid_artists` e usare `%s`.
  - [ ] Parsare `d_min` come `float` (minuti) anziché `MM:SS`.
  - [ ] Spostare `return` **fuori** da `if pw > self.track_weight:`.
  - [ ] Resettare `self.track` e `self.track_weight` all'ingresso di `find_best_track`, verificare che il nodo sorgente soddisfi `d_min`, gestire il caso "nessun percorso trovato", usare `ps.pop()` invece di `ps.remove()`.
- [ ] **Correggere Parte 2 di `Esame_15-09-2026`**
  - [ ] Resettare `self.best_score = 0` e `self.best_solution = []` in `best_path()`.
  - [ ] Gestire il caso "nessun itinerario trovato" senza `IndexError`.
  - [ ] Aggiungere `self._view.update_page()` in `handle_cercaItinerario`.
  - [ ] Aggiungere **pruning (upper bound)** per rendere veloce `K=6` anche con `n_voli` basso.
- [ ] **Implementare Parte 2 di `Exam-Simulation-iTunes`** (archetipo: *ricerca sottoinsieme ottimo con vincolo `<= dTOT`*).
- [ ] **Implementare Parte 2 di `Exam--Simulation-UFO`** (archetipo: *cammino semplice con pesi strettamente crescenti e massimizzazione distanza geodetica `geopy`*).
- [ ] **Ottimizzare `Exam-Simulation-Laboratory-13`**: pre-filtrare la lista di adiacenza per `weight > soglia`, mantenere un `visited: set` ($O(1)$) e aggiornare `self._best` a ogni ingresso ricorsivo (non solo sulle foglie).

**Criterio di uscita Fase 3**: ogni archetipo di Parte 2 viene implementato in **35–45 minuti** con reset completo, gestione del caso vuoto e prestazioni fluide.

---

## Fase 4 — Simulazioni Cronometrate in Condizioni d'Esame (2 Ore)
**Obiettivo**: gestire il tempo e lo stress d'esame arrivando agli ultimi 10 minuti con un programma già testato.

**Ripartizione target delle 2 ore (120 minuti)**:
- **00–10 min**: lettura attenta del testo + schema DB + verifica dati/esempi negli screenshot.
- **10–55 min**: implementazione Parte 1 (DTO → DAO → Model → Controller/View) + test immediato.
- **55–65 min**: **checkpoint Parte 1** (test doppio click, input errati, edge case — metti al sicuro i 21 punti!).
- **65–105 min**: implementazione Parte 2 (ricorsione + backtracking + eventuale pruning + output UI).
- **105–120 min**: test completo end-to-end di Parte 1 + Parte 2 usando [`CHECKLIST_ESAME.md`](./CHECKLIST_ESAME.md).

- [ ] Simulazione cronometrata #1 (2h, traccia completa da zero)
- [ ] Simulazione cronometrata #2 (2h, traccia completa da zero)
- [ ] Simulazione cronometrata #3 (2h, traccia completa da zero)
