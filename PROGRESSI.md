# Tracciamento Progressi

Aggiorna questa pagina alla fine di ogni sessione di studio o simulazione.

---

## 1. Stato Repository (Laboratori, Simulazioni, Appelli)

Legenda: ❌ Da fare | 🟡 In corso / Con bug | ✅ Completata & Verificata (Double-Click Test OK)

| Repository | Argomento Principale | Parte 1 | Parte 2 | Bug Risolti | Test Doppio Click | Note |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| `Laboratory-10` | Rete Bancaria (`nx.Graph` pesato, media bidirezionale) | 🟡 | N/A | 0/3 | ❌ | Fix `LEAST`/`GREATEST`, `G.clear()`, `show_alert` |
| `Laboratory-11` | Rete Ferroviaria (CC, DFS/BFS ricorsiva e iterativa) | ❌ | ❌ | — | ❌ | Da svolgere da zero |
| `Laboratory-12` | Rete Logistica (peso derivato, cammino minimo NX + ricorsione) | ❌ | ❌ | — | ❌ | Da svolgere da zero |
| `Exam-Simulation-Laboratory-13` | Geni (cammino max peso con soglia `> S`) | ✅ | ✅ | — | ✅ | Opzionale: `visited` set + update non solo su foglie |
| `Exam--Simulation-UFO` | Avvistamenti UFO (pesi archi + `geopy` pesi crescenti) | ❌ | ❌ | 0/6 | ❌ | Fix crash avvio, DTO, SQL `get_weights`, Parte 2 |
| `Exam-Simulation-iTunes` | Album & Playlist (clique + subset ottimo `<= dTOT`) | 🟡 | ❌ | 0/4 | ❌ | Fix `__eq__` + `get_edges`, reset stato, Parte 2 |
| `Esame_20-01-2026` | Artisti iTunes (`nx.Graph` + cammino lunghezza `n_art`) | 🟡 | 🟡 | 0/6 | ❌ | Fix `450000`, `float` `d_min`, `return` ricorsione, reset |
| `Esame_15-09-2026` | Flight Delays (`nx.DiGraph` + ciclo ottimo `K` stati) | 🟡 | 🟡 | 0/4 | ❌ | Fix `update_page()`, reset `best_score`, `IndexError` |

---

## 2. Monitoraggio Competenze Chiave

Aggiorna il tuo livello di confidenza (da 1 a 5) man mano che avanzi nella roadmap:

| Competenza | Baseline (23/12) | Attuale | Target Esame |
| :--- | :---: | :---: | :---: |
| OOP, MVC, DTO (`__eq__`, `__hash__`, `id_map`) | 3/5 | 3/5 | 5/5 |
| SQL / DAO (aggregazioni, `LEAST`/`GREATEST`, CTE, no hardcoding) | 3.5/5 | 3.5/5 | 5/5 |
| NetworkX (grafi orientati/non orientati, pesi, CC, cammini minimi) | 3.5/5 | 3.5/5 | 5/5 |
| UI Flet & Controller (validazione input, alert, reset, `update_page`) | 2.5/5 | 2.5/5 | 5/5 |
| Ricorsione & Backtracking (casi base, reset stato, `pop()`, no crash) | 3/5 | 3/5 | 5/5 |
| Ottimizzazione & Pruning (prestazioni su grafi densi) | 2/5 | 2/5 | 4/5 |
| Gestione del tempo in 2 ore | 2.5/5 | 2.5/5 | 5/5 |

---

## 3. Registro Simulazioni Cronometrate (2 Ore)

| Data | Traccia | Tempo Parte 1 | Tempo Parte 2 | Parte 1 OK? | Parte 2 OK? | Stima Voto | Errori principali commessi |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| _es. GG/MM_ | _Nome traccia_ | _48 min_ | _45 min_ | _✅_ | _✅_ | _29/30_ | _Nessun errore bloccante_ |

---

## 4. Diario delle Sessioni di Studio

### 23/12/2026 — Audit iniziale e creazione Sistema di Studio
- Completata analisi di tutte le 8 repository esistenti.
- Identificate le priorità: completare `Laboratory-11` e `Laboratory-12`, eliminare i bug di stato/UI, consolidare la Parte 2 (casi base, reset, pruning).
- Creata la repository `Sistema-studio` con roadmap, catalogo errori e checklist d'esame.

<!-- Copia questo blocco per ogni nuova sessione:
### GG/MM/AAAA — Titolo sessione
- **Fase roadmap**: Fase X
- **Attività svolte**:
  - ...
- **Bug incontrati / lezioni apprese**:
  - ...
- **Prossimo passo**:
  - ...
-->
