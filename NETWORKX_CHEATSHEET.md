# NetworkX Cheat Sheet — Esame PA

Prontuario rapido e pronto all'uso per non perdere tempo sulla documentazione di NetworkX durante le 2 ore d'esame.

---

## Ricerca Istantanea: *"La traccia chiede X → usa Y"*

| Se la traccia chiede... | Funzione NetworkX |
| :--- | :--- |
| Grafo non orientato / orientato | `nx.Graph()` / `nx.DiGraph()` |
| Svuotare il grafo al rebuild | `G.clear()` |
| Quanti nodi / archi ha il grafo | `G.number_of_nodes()`, `G.number_of_edges()` |
| Tutti i nodi raggiungibili da `u` (escluso `u`) | `nx.descendants(G, u)` *(su `DiGraph`)* / `nx.node_connected_component(G, u) - {u}` *(su `Graph`)* |
| Verificare se `v` è raggiungibile da `u` | `nx.has_path(G, u, v)` |
| Quante componenti connesse ci sono (`Graph`) | `nx.number_connected_components(G)` |
| Componente connessa di un nodo `u` (`Graph`) | `nx.node_connected_component(G, u)` |
| Vicini diretti (su `DiGraph` = solo uscenti!) | `G.neighbors(u)` (oppure `G.successors(u)` / `G.predecessors(u)`) |
| Grado di un nodo (`Graph` / `DiGraph`) | `G.degree(u)` / `G.out_degree(u)` / `G.in_degree(u)` |
| Cammino minimo (per numero di archi) | `nx.shortest_path(G, u, v)` |
| Cammino minimo (per somma pesi) | `nx.shortest_path(G, u, v, weight="weight")` |
| Lunghezza/peso del cammino minimo | `nx.shortest_path_length(G, u, v, weight="weight")` |
| Sottografo con soli archi `weight > S` | `G.edge_subgraph([(u, v) for u, v, d in G.edges(data=True) if d["weight"] > S])` |
| Collegare tutti i nodi di un gruppo tra loro (clique) | `G.add_edges_from(nx.complete_graph(nodi).edges())` |

---

## 1. Creazione, Reset e Costruzione

```python
import networkx as nx

G = nx.Graph()      # semplice, NON orientato
G = nx.DiGraph()    # semplice, ORIENTATO

# SEMPRE all'inizio di build_graph():
G.clear()

# Aggiunta nodi (DTO devono avere __eq__ e __hash__ coerenti!)
G.add_node(u)
G.add_nodes_from(lista_nodi)

# Aggiunta archi con uno o più attributi
G.add_edge(u, v)
G.add_edge(u, v, weight=12.5, n_voli=4)

# Aggiunta multipla di archi pesati: lista di tuple (u, v, peso)
G.add_weighted_edges_from([(u1, v1, w1), (u2, v2, w2)])
```

---

## 2. Ispezione Nodi, Archi e Pesi

```python
G.number_of_nodes()         # int
G.number_of_edges()         # int
u in G                      # True/False se il nodo è nel grafo
G.has_edge(u, v)            # True/False (su DiGraph controlla u -> v)

# Leggere o aggiornare un attributo di un arco
w = G[u][v]["weight"]
n = G[u][v]["n_voli"]
G[u][v]["weight"] += 1

# Iterare sui nodi e sugli archi
for u in G.nodes():
    ...

for u, v, data in G.edges(data=True):
    peso = data["weight"]
```

---

## 3. Vicini, Gradi e Ordinamenti Tipici d'Esame

> **Attenzione su `DiGraph`**: `G.neighbors(u)` restituisce **solo i successori** (archi uscenti `u -> v`), equivale a `G.successors(u)`. Per gli archi entranti (`v -> u`) usa `G.predecessors(u)`.

```python
# Vicini
list(G.neighbors(u))        # adiacenti (Graph) / uscenti (DiGraph)
list(G.successors(u))       # solo DiGraph: archi u -> v
list(G.predecessors(u))     # solo DiGraph: archi v -> u

# Gradi
G.degree(u)                 # grado totale
G.out_degree(u)             # solo DiGraph: archi uscenti
G.in_degree(u)              # solo DiGraph: archi entranti

# Somma dei pesi degli archi incidenti a u (pattern classicissimo!)
somma_pesi = sum(G[u][v]["weight"] for v in G.neighbors(u))

# Ordinamento a doppio criterio: numero DECRESCENTE, stringa CRESCENTE
top5 = sorted(G.nodes(), key=lambda n: (-G.out_degree(n), n.iata_code))[:5]

# Ordinamento vicini: peso CRESCENTE, stringa CRESCENTE
vicini = sorted(
    [(v, G[u][v]["weight"]) for v in G.neighbors(u)],
    key=lambda x: (x[1], x[0].iata_code)
)
```

---

## 4. Componenti Connesse e Raggiungibilità

### Grafi NON orientati (`nx.Graph`)
```python
# Numero di componenti connesse
n_cc = nx.number_connected_components(G)

# Set di tutti i nodi nella stessa componente connessa di u (INCLUDE u!)
cc_u = nx.node_connected_component(G, u)
raggiungibili_da_u = cc_u - {u}

# Lista di tutte le componenti connesse (ordinate per dimensione decrescente)
componenti = sorted(nx.connected_components(G), key=len, reverse=True)
cc_piu_grande = componenti[0]
```

### Grafi ORIENTATI (`nx.DiGraph`)
```python
# Tutti i nodi raggiungibili da u seguendo gli archi orientati (ESCLUDE u!)
raggiungibili = nx.descendants(G, u)      # set di nodi

# Tutti i nodi da cui si può raggiungere u (ESCLUDE u!)
antenati = nx.ancestors(G, u)             # set di nodi

# Verificare se esiste almeno un cammino da u a v (funziona sia su Graph che DiGraph!)
if nx.has_path(G, u, v):
    ...

# Componenti debolmente / fortemente connesse (solo DiGraph)
nx.number_weakly_connected_components(G)
nx.number_strongly_connected_components(G)
```

### Alberi di visita rapidi (1 riga, senza scrivere BFS/DFS a mano!)
```python
# Nodi raggiungibili via DFS / BFS (INCLUDE u, quindi togli 1 o usa - {u})
tree_dfs = nx.dfs_tree(G, source=u)
tree_bfs = nx.bfs_tree(G, source=u)
nodi_raggiungibili = set(tree_bfs.nodes()) - {u}
```

---

## 5. Cammini Minimi (Dijkstra / BFS)

> **Attenzione**: se non esiste alcun cammino tra `u` e `v`, `shortest_path` solleva `nx.NetworkXNoPath`! Controlla prima con `nx.has_path(G, u, v)` oppure usa `try/except nx.NetworkXNoPath`.

```python
if nx.has_path(G, u, v):
    # Minimo numero di archi (non pesato)
    path_min_archi = nx.shortest_path(G, source=u, target=v)

    # Peso totale minimo (Dijkstra — richiede pesi >= 0!)
    path_min_peso = nx.shortest_path(G, source=u, target=v, weight="weight")
    dist_min = nx.shortest_path_length(G, source=u, target=v, weight="weight")
else:
    path_min_peso, dist_min = [], None
```

---

## 6. Sottografi e Filtraggio Rapido

Utile quando un esercizio chiede di analizzare solo un sottoinsieme di nodi o solo gli archi con `weight > S`:

```python
# Sottografo indotto da un insieme di nodi
sub_nodi = G.subgraph(lista_o_set_nodi)

# Sottografo contenente solo gli archi con peso > soglia
archi_validi = [(u, v) for u, v, d in G.edges(data=True) if d["weight"] > soglia]
sub_archi = G.edge_subgraph(archi_validi)

# Peso minimo e massimo tra tutti gli archi del grafo
pesi = [d["weight"] for _, _, d in G.edges(data=True)]
w_min, w_max = (min(pesi), max(pesi)) if pesi else (0, 0)
```
