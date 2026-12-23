# Catalogo degli Errori Ricorrenti (dalle tue 8 Repository)

Questo file raccoglie i **bug reali** riscontrati nel tuo codice, classificati per gravità. Rileggilo prima di ogni simulazione per trasformare ogni errore in un automatismo corretto.

---

## 1. Errori Critici di UI e Stato (Rischio alto sui 21 punti di Parte 1)

### 1.1 Dimenticare `self._view.update_page()` / `self._view.update()`
- **Dove è successo**: `Esame_15-09-2026/UI/controller.py` (`handle_statiRaggiungibili` e `handle_cercaItinerario`).
- **Effetto**: l'output non compare a schermo e i controlli della Parte 2 restano disabilitati.
- **Pattern corretto**: l'ultima riga di **ogni** handler del Controller (sia nel ramo normale sia dopo un `show_alert`) deve aggiornare la pagina.

### 1.2 Non ripulire grafo, mappe, dropdown e liste al ricalcolo
- **Dove è successo**:
  - `Exam-Simulation-iTunes/model/model.py` (`self._graph` e `self.index` mai svuotati).
  - `Exam-Simulation-iTunes/UI/controller.py` e `Esame_20-01-2026/UI/controller.py` (`dd.options` appese senza `.clear()`).
  - `Laboratory-10/UI/controller.py` (`self._model.G.clear()` chiamato dal Controller invece che dal Model).
- **Pattern corretto**:
  ```python
  # Nel Model (all'inizio di build_graph):
  self._graph.clear()
  self._id_map.clear()

  # Nel Controller (prima di ripopolare un dropdown):
  self._view.dd_item.options.clear()
  self._view.dd_item.value = None
  ```

### 1.3 Non validare dropdown `None` e formati di input
- **Dove è successo**:
  - `Esame_15-09-2026`, `Esame_20-01-2026`, `Exam-Simulation-iTunes`: click sul bottone senza selezionare dal dropdown → `TypeError` o `NetworkXError`.
  - `Laboratory-10`: uso di `isdigit()` (rifiuta i float) e `raise RuntimeError(...)` invece di `show_alert`.
  - `Esame_20-01-2026`: parsing `MM:SS` al posto di `float` in minuti come richiesto dalla traccia.
- **Pattern corretto**:
  ```python
  if self._view.dd_item.value is None:
      self._view.show_alert("Selezionare un elemento dal menu.")
      return

  try:
      val = float(self._view.txt_input.value.strip())
      if val <= 0:
          raise ValueError
  except (ValueError, AttributeError):
      self._view.show_alert("Inserire un numero valido maggiore di 0.")
      return
  ```

---

## 2. Errori di DTO, SQL e Costruzione Archi

### 2.1 `__hash__` senza `__eq__` coerente + DTO duplicati nel DAO
- **Dove è successo**: `Exam-Simulation-iTunes/model/album.py` (`@dataclass(frozen=True)` genera `__eq__` su tutti i 4 campi, ma `__hash__` usa solo `id`) + `DAO.get_edges` che crea nuovi `Album` con durata parziale → perdita silenziosa degli archi. In `Exam--Simulation-UFO/model/state.py`, `State` non è proprio hashable e `__str__`/`__repr__` sono indentati fuori dalla classe.
- **Pattern corretto**:
  ```python
  @dataclass
  class MioDTO:
      id: int
      nome: str

      def __eq__(self, other):
          return isinstance(other, MioDTO) and self.id == other.id

      def __hash__(self):
          return hash(self.id)

      def __str__(self):
          return f"{self.nome} ({self.id})"
  ```
  E nel `DAO`: per gli archi restituisci **solo gli ID** `(id1, id2, weight)` e risolvi gli oggetti nel `Model` tramite `self._id_map[id1]`.

### 2.2 Aggregazione SQL sbagliata su grafi non orientati
- **Dove è successo**: `Laboratory-10/database/dao.py` (`GROUP BY id_origine, id_destinazione` separa `A→B` e `B→A` falsando la media e sovrascrivendo i pesi in `nx.Graph`).
- **Pattern corretto**:
  ```sql
  SELECT LEAST(id_origine, id_destinazione) AS u,
         GREATEST(id_origine, id_destinazione) AS v,
         AVG(importo) AS peso
  FROM bonifico
  WHERE id_origine <> id_destinazione
  GROUP BY u, v
  ```

### 2.3 Valori hardcoded di debug lasciati nel DAO e JOIN con prodotto cartesiano
- **Dove è successo**:
  - `Esame_20-01-2026/database/dao.py`: `WHERE t.milliseconds >= 450000` al posto di `%s`.
  - `Exam--Simulation-UFO/database/dao.py`: doppio join su `sighting s1` e `sighting s2` (prodotto cartesiano e perdita degli stati con 0 avvistamenti).
- **Regola**: mai mettere numeri magici nelle query; se testi una query in console, parametrizza subito con `%s`.

---

## 3. Errori Critici nella Parte 2 (Ricorsione & Backtracking)

### 3.1 `return` del caso base indentato nel posto sbagliato
- **Dove è successo**: `Esame_20-01-2026/model/model.py`:
  ```python
  # SBAGLIATO: se pw <= self.track_weight, continua a ricorrere oltre max_n_artists!
  if len(ps) == self.max_n_artists:
      if pw > self.track_weight:
          self.track_weight = pw
          self.track = list(ps)
          return
  ```
- **Pattern corretto**:
  ```python
  if len(ps) == self._max_len:
      if pw > self._best_weight:
          self._best_weight = pw
          self._best_path = list(ps)
      return  # SEMPRE fuori dall'if interno!
  ```

### 3.2 Mancato reset di `best_solution` / `best_score` tra chiamate successive
- **Dove è successo**: `Esame_15-09-2026/model/model.py` e `Esame_20-01-2026/model/model.py`.
- **Pattern corretto**: nel metodo pubblico che avvia la ricorsione, azzera **sempre** `self._best_path = []` e `self._best_score = 0` (o `-1` / `float("-inf")`).

### 3.3 Crash quando nessuna soluzione esiste o nodo iniziale non valido
- **Dove è successo**:
  - `Esame_15-09-2026/model/model.py`: se nessun ciclo di lunghezza `K` esiste, `self.best_solution` resta `[sp]` e il ciclo di stampa va in `IndexError`.
  - `Esame_20-01-2026/model/model.py`: il nodo di partenza non viene controllato rispetto al vincolo `d_min`.
- **Pattern corretto**: verifica i vincoli sul nodo iniziale prima di far partire la ricorsione e gestisci esplicitamente `if not best_path:` nel Controller mostrando un messaggio chiaro.

### 3.4 Overhead inutile e assenza di pruning
- **Dove è successo**: `ps.remove(node)` ($O(N)$) invece di `ps.pop()` ($O(1)$) in `Esame_20-01-2026`; `set(ps)` ricalcolato a ogni chiamata in `Exam-Simulation-Laboratory-13`; nessun upper bound su `K=6` in `Esame_15-09-2026`.
- **Pattern corretto**: mantieni `visited: set` in parallelo a `parziale: list` (`visited.add(n)` / `visited.remove(n)` + `parziale.append(n)` / `parziale.pop()`) e aggiungi un check di upper bound quando i passi rimanenti non possono superare `self._best_score`.
