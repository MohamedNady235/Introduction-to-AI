# Lab 2: BFS and DFS (tree and graph)

Two notebooks, both complete and executed from top to bottom. Every `__________` placeholder from the template is filled in, and the outputs are from a real run.

| Notebook | Covers |
|---|---|
| `lab-02-bfs-tree-and-graph.ipynb` | BFS on a tree (`collections.deque`) and on a graph (plain list) |
| `lab-02-dfs-tree-and-graph.ipynb` | DFS on a tree (`queue.LifoQueue`) and on a graph (plain list) |

## How to run

```bash
pip install -r ../requirements.txt
jupyter notebook
```

Open a notebook and use *Run All* (Cell, then Run All). The setup cell has to run before the examples because it holds the drawing and animation helpers.

## Results

| Notebook | Example | Path found | Visit order | Nodes visited |
|---|---|---|---|---|
| BFS | Tree, A to H | `A -> B -> F -> H` (3 steps) | A, B, C, D, E, F, G, H | 8 |
| BFS | Graph, A to F | `A -> C -> F` (2 steps) | A, B, C, D, E, F | 6 |
| DFS | Tree, A to G | `A -> D -> G` (2 steps) | A, B, E, F, H, C, D, G | 8 |
| DFS | Graph, A to C | `A -> B -> E -> F -> C` (4 steps) | A, B, D, G, E, F, C | 7 |

BFS returns the path with the fewest steps in both examples. DFS does not: on the graph it takes four steps where one step (`A -> C`) was enough, because it follows the first branch all the way down before trying the next one.

## What the code does

Each algorithm stores a whole path in the queue or stack, so when the goal comes out the path is already known and no parent pointers are needed.

- **BFS:** `append` to add at the back, `popleft()` or `pop(0)` to take from the front. First in, first out, so the search moves level by level.
- **DFS:** `put()` or `append` to push, `get()` or `pop()` to take the newest. Children are pushed in reverse order so the first child listed is the one explored first.
- **Tree version:** no `visited` set, because a tree has no cycles and cannot reach a node twice.
- **Graph version:** a `visited` list is required. The same node can be queued more than once, so each path is checked when it comes out and skipped if its node was already handled.
