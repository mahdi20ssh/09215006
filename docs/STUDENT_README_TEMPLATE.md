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
| Setup | | | Workbook uploaded |
| Agent and simulator | | | Legal actions and task goal |
| BFS baseline | | | Working uninformed search and assigned mission |
| A* search | | | Working informed search and assigned mission |

The final commit link is submitted in Classroom; do not require a commit to contain a link to itself.

## Search methods

[Identify BFS as uninformed and A* as informed. Explain the supplied heuristic and describe the assigned mission outputs. No separate results table or limitations essay is required.]

## Sources and assistance

[Cite adapted course code, other sources, AI tool/help/verification or none used.]

## Phase 2 — Mission data preparation (v2.0)

- `phase2_data.ipynb`: synthetic mission-data inspection, preparation, fixed split and one training chart.
- Run in Colab CPU with pandas and matplotlib. Open this notebook, restart the session and run all cells. [State whether you use the embedded data fallback or provide the supplied CSVs under data/.]
- Keep Phase 1 unchanged. [Link your Phase 1 submitted commit and describe the four pre-mission inputs and target.]
- Submit the repository URL and new final commit URL in Google Classroom after verifying the committed notebook. This replaces the old rules/Bayes Phase 2; retain any previous work/history.
