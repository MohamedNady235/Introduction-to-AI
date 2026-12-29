# Introduction to AI: Lab Solutions

Notebook solutions for the Introduction to AI course labs, plus the final-revision question banks for the course.

## Layout

| Path | What it is |
|---|---|
| `labs/lab-01-intelligent-agents.ipynb` | Lab 1: agents, PEAS, environments and the vacuum-cleaner world |
| `labs/lab-02-bfs-tree-and-graph.ipynb` | Lab 2: Breadth-First Search on a tree and on a graph |
| `labs/lab-02-dfs-tree-and-graph.ipynb` | Lab 2: Depth-First Search on a tree and on a graph |
| `labs/README.md` | Lab 2 in detail: the result of every run and how the code is written |
| `question-banks/` | Final-revision question banks, one PDF per lecture |
| `requirements.txt` | Packages the notebooks need |
| `LICENSE` | MIT |

## Lab 1: Intelligent agents

- The agent definition with the sensors and actuators diagram.
- PEAS and environment classification as tables: language tutor, delivery drone, Sudoku, rock-paper-scissors, image classifier.
- The vacuum-cleaner world: an environment class, a simple reflex agent and a model-based agent, then a comparison of both over 200 runs in three settings (deterministic, dirt comes back, suction fails).

## Lab 2: Uninformed search

Both notebooks are complete and executed from top to bottom: every placeholder is filled in, and the saved outputs come from a real run.

| | BFS | DFS |
|---|---|---|
| Tree example | queue from `collections.deque` | stack from `queue.LifoQueue` |
| Graph example | plain list used as a queue | plain list used as a stack |
| Needs a `visited` set | only on the graph | only on the graph |
| Finds the shortest path | yes | no |

The DFS notebook opens with a short Python data-structures primer (list, stack, queue, set, dictionary) before the search sections.

The animation colours are the same in both notebooks: orange is the node being visited, green already visited, yellow waiting in the queue or stack, grey not seen yet, and red is the final path.

The paths, visit orders and node counts for every run, plus how each algorithm is written: [`labs/README.md`](labs/README.md).

## Question banks

Final-revision banks, one PDF per lecture. Each one opens with a short summary of the lecture, then 15 to 17 multiple-choice questions and 5 essay questions with model answers. They are written in Arabic with the technical terms in English. Lectures 5 and 9 are not included.

| File | Lecture |
|---|---|
| `question-banks/lecture-01-question-bank.pdf` | Introduction to AI and intelligent agents |
| `question-banks/lecture-02-question-bank.pdf` | Uninformed search |
| `question-banks/lecture-03-question-bank.pdf` | Informed (heuristic) search |
| `question-banks/lecture-04-question-bank.pdf` | Adversarial search (games) |
| `question-banks/lecture-06-question-bank.pdf` | Local search and genetic algorithms |
| `question-banks/lecture-07-question-bank.pdf` | Knowledge-based agents (propositional logic) |
| `question-banks/lecture-08-question-bank.pdf` | Learning agents (ML, kNN and evaluation) |

## Requirements

Python 3.10 or newer.

```bash
pip install -r requirements.txt
```

## How to run

```bash
git clone https://github.com/MohamedNady235/Introduction-To-AI.git
cd Introduction-To-AI
jupyter notebook labs/lab-01-intelligent-agents.ipynb
```

Run the cells from top to bottom. The animation cells need the setup cells above them.

## Author

Mohamed Nady Mousa

- GitHub: [@MohamedNady235](https://github.com/MohamedNady235)
- LinkedIn: [Mohamed Nady Mousa](https://www.linkedin.com/in/mohamed-nady-36449b381/)
