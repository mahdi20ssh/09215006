# CS453 AI Project - [IDC]

**Student:** [mahdi 09215006]  
**GitHub username:** [mahdi20ssh]  
**Project choice:** [Campus Delivery]  
**Assigned variant:** {'variant': 3, 'graph': {'S': ['A', 'B'], 'A': ['S', 'C', 'D'], 'B': ['S', 'E'], 'C': ['A', 'F'], 'D': ['A', 'G'], 'E': ['B'], 'F': ['C', 'G'], 'G': ['D', 'F']}, 'start': 'S', 'goal': 'D', 'removed_edge': ('E', 'G')}
g
**Phase 1 commit:**d740c9e526a49074a417890f7f422b509ba71f7b
## Open the notebook

[Open in Colab](https://colab.research.google.com/github/mahdi20ssh/09215006/blob/master/project.ipynb)

Replace YOUR_USERNAME and any different repo/branch. Private repositories require authorized access; this link does not make the project public.

## Task and scope

The Campus Delivery Agent starts at the Mailroom (`S`) carrying a parcel and must navigate an 8-building undirected, unit-cost campus road network (`S, A, B, C, D, E, F, G`) with road `E–G` removed for Variant 3. The agent tracks its location and parcel status (`carrying` vs. `delivered`), moves legally along open roads, and executes the `DELIVER` service action only at the assigned target building (`D`, Library). This initial checkpoint is a Python simulation with unit-cost static roads and a single parcel/target.

## Files and environment

- `project.ipynb`: agent simulator, BFS, A*, assigned mission outputs and explanations.
- `README.md`: overview and run instructions.
- [List any other required small files.]

Python 3 / Colab CPU. The required two-week checkpoint uses only Python's standard library. Record your Python version in the notebook.

## Run steps

1. Open `project.ipynb` in Colab using authorized GitHub access, or download it and use Colab's Upload tab.
2. [Document any required file uploads; the initial graph is defined in code.]
3. Restart the session and run all cells in order. Inspect the assigned mission outputs.

## Progress

| Milestone | Date | Commit link | Evidence |
|---|---|---|---|
| Setup | |1799148815004006639d1d8dad9951ee5873db9a | Workbook uploaded |
| Agent and simulator | | 3753a1409673164c2ba8f9dd0c94d0dc6d23fd27| Legal actions and task goal |
| BFS baseline | |24b6d4d2909d12833a5702972c6cb26d4bd245eb | Working uninformed search and assigned mission |
| A* search | |7e3f841c0522358ba56656747bb51f70b0135a73 | Working informed search and assigned mission |

The final commit link is submitted in Classroom; do not require a commit to contain a link to itself.

## Search methods

- **BFS (uninformed):** Uses a FIFO queue and a `visited` set without any distance estimate. Because all roads have unit cost `1`, it guarantees the minimum number of moves. On Variant 3, BFS explored `['S', 'A', 'B', 'C', 'D']` and returned the shortest path `['S', 'A', 'D']` (move cost `2`).
- **A\* (informed):** Uses a priority queue ordered by $f(n) = g(n) + h(n)$, where $g(n)$ is the cost so far and $h(n)$ is the supplied admissible heuristic (shortest-path distance to `D` in the original reference graph before removing `E–G`, with $h(D) = 0$). On Variant 3, A\* explored `['S', 'A', 'D']` directly and returned the optimal path `['S', 'A', 'D']` (move cost `2`).

## Sources and assistance

Adapted course template (`cs453-ai-project`). Used Gemini to help explain steps, structure the Task 1–2 writeups, draft and debug the Python code for the simulator, BFS, and A*, and verify outputs against the project requirements. All code was run and verified in Google Colab.

## Phase 2 — Mission data preparation (v2.0)

- `phase2_data.ipynb`: synthetic mission-data inspection, preparation, fixed split and one training chart.
- Run in Colab CPU with pandas and matplotlib. Open this notebook, restart the session and run all cells. [State whether you use the embedded data fallback or provide the supplied CSVs under data/.]
- Keep Phase 1 unchanged. [Link your Phase 1 submitted commit and describe the four pre-mission inputs and target.]
- Submit the repository URL and new final commit URL in Google Classroom after verifying the committed notebook. This replaces the old rules/Bayes Phase 2; retain any previous work/history.
