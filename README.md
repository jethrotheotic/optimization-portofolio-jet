# optimization-portfolio

Optimization models I implement in Python with Gurobi 14 (gurobipy), as part of my 2026–2027 learning plan.
Every model here was formulated and coded by me first; AI was used only to review afterwards.

## Models

| # | Model | Type | Folder | Status |
|---|-------|------|--------|--------|
| 1 | Shortest path | LP (network flow) | [models/01_shortest_path](models/01_shortest_path) | In progress |
| 2 | Traveling salesman (TSP) | MILP | models/02_tsp | Planned |
| 3 | Job scheduling | MILP | models/03_scheduling | Planned |

## Setup

```bash
pip install gurobipy pandas
python models/01_shortest_path/shortest_path.py
```

Requires a Gurobi license (I use a free academic license).

## Repository layout

```
models/        one folder per model, each with its own README
sql/           SQL practice (SQLBolt, Kaggle, LeetCode SQL 50)
```
