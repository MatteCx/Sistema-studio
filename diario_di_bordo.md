# Diario di Bordo — Preparazione Esame PA

Unico file operativo per tracciare progressi, prove ex-novo svolte, errori ricorrenti e obiettivi da qui all'esame.

---

## 1. Obiettivo e Criteri d'Esame

- **Esame**: 2 ore in laboratorio, progetto Python OOP/MVC + SQL + NetworkX + Ricorsione/Ottimizzazione + Flet UI.
- **Punteggio**: Parte 1 fino a **21/30** (verificata in esecuzione con discussione) + Parte 2 fino a **30/30** (codice consegnato) + **2 punti laboratori** (Lode con **≥ 31.50**).

---

## 2. Fotografia Iniziale (Baseline al 23/12/2026)

### Stato delle 8 Repository Analizzate
*(Le repository originali non vengono modificate.)*

| Repository | Parte 1 | Parte 2 | Note principali |
| :--- | :---: | :---: | :--- |
| `Laboratory-10` | 🟡 Con bug | N/A | SQL manca `LEAST`/`GREATEST` (bidirezionalità); input usa `isdigit()` + `RuntimeError` invece di `show_alert`. |
| `Laboratory-11` | ❌ Non svolta | ❌ Non svolta | Solo template docente (manca pratica su CC e DFS/BFS iterativa vs ricorsiva). |
| `Laboratory-12` | ❌ Non svolta | ❌ Non svolta | Solo template docente (manca pratica su cammino minimo NX vs ricorsione). |
| `Exam-Simulation-Laboratory-13` | ✅ Fornita | ✅ Corretta | Buona ricorsione; migliorabile solo su overhead (`set(ps)` a ogni chiamata). |
| `Exam--Simulation-UFO` | ❌ Incompleta | ❌ Non svolta | Crash avvio, `networkx` non importato, `State` non hashable, `get_weights` con prodotto cartesiano. |
| `Exam-Simulation-iTunes` | 🟡 Con bug | ❌ Non svolta | Bug `__hash__` senza `__eq__` + `get_edges` con durata parziale (perde archi); grafo/dropdown non puliti. |
| `Esame_20-01-2026` | ✅ Solida (bug minori) | 🟡 Bug critici | `450000` hardcoded in SQL, `d_min` parsato come `MM:SS` invece di `float`, `return` dentro `if`, no reset. |
| `Esame_15-09-2026` | 🟡 Bug UI | 🟡 Bug stato | Migliore struttura su entrambe le parti; mancano `update_page()`, reset `best_score` e gestione `IndexError` su soluzione vuota. |

### Matrice Competenze

| Competenza | Baseline (23/12) | Attuale | Target |
| :--- | :---: | :---: | :---: |
| OOP, MVC, DTO (`__eq__`, `__hash__`, `id_map`) | 3.0 / 5 | 3.0 / 5 | 5 / 5 |
| SQL / DAO (aggregazioni, bidirezionalità, parametrizzazione) | 3.5 / 5 | 3.5 / 5 | 5 / 5 |
| NetworkX (grafi, componenti connesse, cammini minimi) | 3.5 / 5 | 3.5 / 5 | 5 / 5 |
| UI Flet & Controller (validazione, alert, reset, `update_page`) | 2.5 / 5 | 2.5 / 5 | 5 / 5 |
| Ricorsione & Backtracking (casi base, reset, edge case) | 3.0 / 5 | 3.0 / 5 | 5 / 5 |
| Ottimizzazione & Pruning (complessità su grafi densi) | 2.0 / 5 | 2.0 / 5 | 4 / 5 |
| Gestione del tempo in 2 ore | 2.5 / 5 | 2.5 / 5 | 5 / 5 |

---

## 3. Priorità Attive (Roadmap Sintetica)

- [ ] Ricevere le prove d'esame dell'anno scorso (solo come riferimento interno per l'agente, senza bruciarle) e le specifiche per generare prove ex-novo.
- [ ] Allenare in modo mirato i temi scoperti da **Lab 11** (DFS/BFS iterativa vs ricorsiva) e **Lab 12** (cammino minimo NX vs ricorsione) tramite prove ex-novo.
- [ ] Azzerare i bug di UI/stato sporco (**Test del Doppio Click** sempre superato su Parte 1).
- [ ] Consolidare la Parte 2 su tutti e 3 gli archetipi (cammino max pesato, sottoinsieme ottimo con budget, ciclo/percorso di lunghezza `K`) con reset pulito e pruning.
- [ ] Eseguire simulazioni cronometrate da **2 ore** (target: Parte 1 in ≤ 55 min, Parte 2 in ≤ 45 min, test finale 15–20 min).

---

## 4. Registro Prove Ex-Novo Svolte

| # | Data | Titolo Prova Ex-Novo | Archetipo Parte 1 / Parte 2 | Tempo (P1 / P2) | Esito P1 | Esito P2 | Stima Voto | Errori chiave / Note |
| :-: | :--- | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| — | — | *Nessuna prova ancora svolta* | — | — | — | — | — | In attesa di avvio prima sessione PA |

---

## 5. Log delle Sessioni

### 23/12/2026 — Setup Sistema di Studio e Audit Iniziale
- **Attività svolte**:
  - Eseguito audit completo di tutte le 8 repository (`Laboratory-10..12`, `Exam-Simulation-Laboratory-13`, `UFO`, `iTunes`, `Esame_20-01-2026`, `Esame_15-09-2026`).
  - Creata la repository `MatteCx/Sistema-studio` con struttura essenziale: `README.md`, `AGENTS.md` e `diario_di_bordo.md`.
  - Impostata la regola anti-spoiler in `AGENTS.md` per generare prove ex-novo durante le sessioni di studio PA.
- **Prossimo passo**:
  - Allegare le prove d'esame dell'anno scorso e definire le istruzioni di generazione delle nuove prove d'esame in `AGENTS.md`.
