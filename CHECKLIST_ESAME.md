# Checklist Operativa d'Esame (Prontuario Digitale)

Tieni aperto questo file durante le simulazioni e il giorno dell'esame (materiale digitale consentito).

---

## 1. Avvio Rapido (Minuti 0–10)

- [ ] Leggi **tutto** il testo prima di scrivere codice (controlla gli screenshot di esempio: tipo di input `int` vs `float`, ordinamento output, unità di misura es. ms vs minuti).
- [ ] Ispeziona lo schema SQL: chiavi primarie, eventuali `NULL` o stringhe vuote, relazioni dirette o bidirezionali.
- [ ] Verifica il `DB_connect.py` e testa la connessione con una query semplice.

---

## 2. Scheletro Pulito dei 4 Livelli

### DTO (`model/<entita>.py`)
- [ ] `@dataclass` con campi coerenti ai tipi del DB.
- [ ] `__eq__` e `__hash__` definiti **entrambi** sull'`id` (indispensabile per usare l'oggetto come nodo NetworkX o chiave di dict/set).
- [ ] `__str__` leggibile (e `__lt__` se serve ordinare gli oggetti).

### DAO (`database/dao.py`)
- [ ] Sempre `conn = DBConnect.get_connection()`, controllo `if conn is None: return []`, e chiusura in `cursor.close(); conn.close()`.
- [ ] Query sempre parametrizzate con `%s` — **zero valori hardcoded**.
- [ ] Per grafi non orientati: usa `LEAST(a, b), GREATEST(a, b)` oppure `a < b` ed escludi self-loop (`a <> b`).
- [ ] Per gli archi, restituisci `(id1, id2, peso)` anziché ricreare DTO duplicati.

### Model (`model/model.py`)
- [ ] `__init__`: inizializza subito `self._graph = nx.Graph()` (o `nx.DiGraph()`), `self._id_map = {}`, `self._best_path = []`, `self._best_score = 0`.
- [ ] `build_graph(...)`: inizia **sempre** con `self._graph.clear()` e `self._id_map.clear()`.
- [ ] Esponi metodi getter puliti (non far toccare `self._graph` al Controller e non formattare stringhe UI nel Model).

### Controller (`UI/controller.py`)
- [ ] Valida ogni input numerico con `try/except ValueError` + controllo intervallo + `self._view.show_alert(...)` + `return`.
- [ ] Prima di usare un dropdown, controlla `if self._view.dd.value is None: self._view.show_alert(...); return`.
- [ ] Prima di ripopolare un dropdown: `dd.options.clear()` e `dd.value = None`.
- [ ] Prima di scrivere risultati in una `ListView`: `controls.clear()`.
- [ ] Chiudi **sempre** ogni handler con `self._view.update_page()` (o `self._view.update()`).

---

## 3. Checkpoint Parte 1 (Minuti 55–65 — Metti al sicuro i 21 punti!)

Prima di iniziare la Parte 2, esegui questi 5 test sulla GUI:
- [ ] **Test input errato**: campo vuoto, testo non numerico, numero fuori range → appare l'alert, nessun crash.
- [ ] **Test ordine sbagliato**: clicca i bottoni prima di creare il grafo o senza selezionare dal dropdown → appare l'alert o il bottone è disabilitato, nessun crash.
- [ ] **Test del Doppio Click**: crea il grafo con parametro `X`, poi ricrealo con parametro `Y` → numero nodi/archi aggiornato correttamente, dropdown senza duplicati.
- [ ] **Verifica numeri**: confronta numero nodi, numero archi e ordinamento output con gli screenshot della traccia.
- [ ] **Salva/committa** una versione funzionante della Parte 1 prima di toccare codice per la Parte 2.

---

## 4. Schema Standard Parte 2 (Ricorsione & Backtracking)

```python
def find_best_path(self, start_node, ...):
    # 1. Reset completo dello stato
    self._best_path = []
    self._best_score = 0  # oppure float("-inf")

    # 2. Controllo vincoli sul nodo iniziale (se richiesto)
    if not self._is_valid_start(start_node):
        return [], 0

    # 3. Strutture di supporto O(1)
    parziale = [start_node]
    visited = {start_node}

    self._ricorsione(parziale, visited, 0, ...)
    return self._best_path, self._best_score


def _ricorsione(self, parziale, visited, current_score, ...):
    # 4. Caso base (lunghezza fissa) O aggiornamento continuo (lunghezza variabile)
    if len(parziale) == self._target_len:
        if current_score > self._best_score:
            self._best_score = current_score
            self._best_path = list(parziale)  # SEMPRE copia!
        return  # SEMPRE fuori dall'if interno!

    # 5. Pruning opzionale (upper bound)
    # remaining = self._target_len - len(parziale)
    # if current_score + remaining * self._max_edge_weight <= self._best_score:
    #     return

    last = parziale[-1]
    for neighbor in self._graph.neighbors(last):
        if neighbor not in visited and self._check_constraints(last, neighbor, ...):
            weight = self._graph[last][neighbor]["weight"]
            parziale.append(neighbor)
            visited.add(neighbor)

            self._ricorsione(parziale, visited, current_score + weight, ...)

            # 6. Backtracking O(1)
            parziale.pop()
            visited.remove(neighbor)
```

---

## 5. Checklist Ultimi 10 Minuti (Prima della Consegna)

- [ ] Nessun valore hardcoded rimasto in `DAO`, `Model` o `Controller`.
- [ ] Nessun `print()` di debug sporco o file temporanei rotti.
- [ ] Testata la Parte 2 **due volte di fila** (verifica reset di `best_score` e `best_path`).
- [ ] Testato il caso **"nessuna soluzione trovata"** (messaggio pulito in UI, zero `IndexError`).
- [ ] Verificato che il programma parta pulito eseguendo `python main.py`.
