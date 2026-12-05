# Mini Courier Planner
## Design and Analysis of Algorithms — Capstone Project

**Student name:** Mandakani 
**Roll number:** 2501420060  
**Course:** Design and Analysis of Algorithms (DAA) — Capstone Project  
**Submission date:** 2026-12-05  

## 1. Introduction and Problem Statement

Courier companies must prioritize parcels according to delivery urgency, account for limited vehicle capacity, and plan the journey through a network of customer locations. This project combines fundamental Design and Analysis of Algorithms (DAA) techniques into a single Python program (`main.py`) that generates a sorted parcel list, an optimized loading plan, shortest paths between stops, and an approximate closed delivery tour.

## 2. Phase 1 — Courier Problem Design and Planning

The parcel model (`Parcel` in `data.py`) contains a unique identifier (`id`), positive integer weight (`weight` in kg), a non-negative `priority` score, `deadline` in days, and a `destination` node ID. A weighted undirected adjacency list (`make_graph`) represents the road network, where node `0` is the `Depot`. The sample dataset (`datasets/sample.json`) contains 8 parcels, 7 locations, and 12 roads; the vehicle carries at most 16 kg. All road weights are non-negative.

The algorithm pipeline is:

1. **Merge sort (`sorting.py`):** arranges parcels by ascending deadline, breaking ties with higher priority.
2. **0/1 knapsack DP (`packing.py`):** uses dynamic programming to find the subset of parcels with maximum combined priority within vehicle capacity.
3. **Dijkstra's algorithm (`graph.py`):** computes shortest distances and parent trees from the depot and each chosen destination.
4. **Nearest-neighbor TSP (`routing.py`):** visits the closest unvisited delivery stop greedily and returns to the depot.

| Algorithm | Why it was chosen | Time complexity |
|---|---|---|
| Merge sort | Stable, predictable divide-and-conquer sorting | O(n log n) |
| 0/1 knapsack DP | Packages are indivisible and vehicle capacity is limited | O(nW) |
| Dijkstra | Correct shortest paths with non-negative road weights | O((V+E) log V) per source on a simple graph |
| Nearest-neighbor TSP | Efficient approximate ordering without factorial enumeration | O(k²) after calculating distances |

## 3. Phase 2 — Package Prioritization and Box Filling

Merge sort recursively splits the list, sorts each half, and merges by comparing `(deadline, -priority)`. Its output on `datasets/sample.json` is:

`C103 -> C107 -> C104 -> C101 -> C108 -> C105 -> C102 -> C106`

For item `i` and capacity `w`, `dp[i][w]` stores the highest achievable combined priority using the first `i` parcels. The recurrence is:

- If the item does not fit (`weight[i] > w`): `dp[i][w] = dp[i-1][w]`.
- Otherwise: `dp[i][w] = max(dp[i-1][w], priority[i] + dp[i-1][w - weight[i]])`.

The algorithm backtracks through the 2D table to recover the chosen parcel IDs:

| Parcel | Weight (kg) | Priority |
|---|---:|---:|
| C103 | 3 | 55 |
| C107 | 4 | 50 |
| C101 | 4 | 45 |
| C108 | 3 | 40 |
| C105 | 2 | 30 |
| **Total** | **16** | **220** |

The maximum priority is **220** and the vehicle uses all **16 / 16 kg** of capacity. Exhaustive search confirms this optimal value.

## 4. Phase 3 — Route Maker and Graph Processing

Dijkstra starts with the source distance set to `0` and every other distance set to infinity (`inf`). A min-heap (`heapq`) repeatedly pops the vertex with the smallest tentative distance. Edge relaxation updates neighbor distances when a shorter path is found, and `parents` pointers reconstruct physical road paths. Both distance and parent maps are cached for the depot and each required delivery stop (`[0, 1, 2, 3, 5, 6]`).

| Destination node | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---:|---:|---:|---:|---:|---:|---:|
| Shortest distance from depot | 0 | 5 | 8 | 4 | 9 | 13 | 13 |

The nearest-neighbor heuristic starts at depot `0`, selects the closest unvisited delivery stop (breaking distance ties by smaller node ID), and returns to the depot after visiting all stops:

- **Delivery order:** `0 -> 3 -> 2 -> 1 -> 5 -> 6 -> 0`
- **Total route length:** `4 + 6 + 3 + 11 + 2 + 13 = 39 units`
- **Expanded physical road path:** `0 -> 3 -> 2 -> 1 -> 2 -> 5 -> 6 -> 3 -> 0`

Each required customer location appears once in the planned delivery order, while the expanded road path can revisit intermediary nodes (`2`, `3`) when travelling along shortest paths. Nearest-neighbor is a greedy approximation and does not guarantee a globally optimal TSP tour.

## 5. Phase 4 — Performance Testing and Optimization

The benchmark script (`performance.py`) generates five seeded connected datasets (10, 50, 100, 200, and 400 parcels with up to 500 road nodes) and records the best of three runs in milliseconds via `time.perf_counter`. It also compares custom merge sort against Python's built-in `sorted()`, and 2D DP against space-optimized 1D DP (`max_priority_1d`).

Nine unit tests (`test_planner.py`) verify sorting order, optimal 2D packing, empty/zero-capacity edge cases, 1D DP equivalence, independent Floyd-Warshall distance verification, route length, duplicate delivery destinations, unreachable nodes, and zero delivery stops. Five random small trials compare knapsack DP against exhaustive brute-force search (`PASS`).

### Measured Benchmark Table (`outputs/runtime_results.csv`)

| Parcels | Nodes | Capacity | Merge Sort (ms) | Built-in Sort (ms) | DP 2D (ms) | DP 1D (ms) | Dijkstra (ms) | TSP (ms) | Route Length | Status |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| 10 | 15 | 20 | 0.036 | 0.005 | 0.109 | 0.035 | 0.202 | 0.010 | 47 | PASS |
| 50 | 60 | 100 | 0.269 | 0.028 | 2.467 | 1.012 | 3.789 | 0.090 | 201 | PASS |
| 100 | 120 | 200 | 1.020 | 0.090 | 12.968 | 5.304 | 18.357 | 0.388 | 484 | PASS |
| 200 | 250 | 400 | 1.169 | 0.118 | 39.410 | 19.120 | 77.052 | 1.721 | 985 | PASS |
| 400 | 500 | 800 | 3.377 | 0.362 | 170.440 | 84.191 | 346.543 | 5.203 | 1859 | PASS |

### Optimization Analysis

- **Sorting:** Merge sort scales cleanly in `O(n log n)`, while Python's C-implemented Timsort (`sorted()`) runs ~9x faster at 400 parcels (0.362 ms vs. 3.377 ms).
- **Knapsack space & speed:** 2D DP uses `O(nW)` memory to enable backtracking; 1D DP (`max_priority_1d`) cuts auxiliary space to `O(W)` and reduces runtime from 170.440 ms to 84.191 ms at 400 parcels (without item reconstruction).
- **Graph shortest paths:** Running full single-source Dijkstra from the depot and all `k` stops is the primary runtime bottleneck (346.543 ms at 400 parcels). Caching `parents` avoids recomputing paths during route expansion.
- **TSP routing:** Nearest-neighbor runs quickly (`5.203 ms` at 400 parcels) once distances are precomputed, though tour length can be improved.

Future improvements include **2-opt local search** for tour refinement, hard deadline constraints, multi-vehicle dispatch, and target-limited Dijkstra searches that stop early once all required stops are settled.

## 6. Phase 5 — Final Report and Demonstration

The `main.py` program integrates Phases 1–3 and outputs the parcel/graph design, sorted parcels, DP table, optimal packing plan, shortest-path matrix, and approximate delivery tour. On `datasets/sample.json`, the planner selects 5 parcels (`16 / 16 kg`, priority `220`) and generates a closed route of length `39 units`.

## 7. Limitations and Conclusion

The system plans a single trip for a single vehicle. Deadlines guide the parcel sorting order, while knapsack selection maximizes priority scores, so deadlines are not enforced as hard constraints. The nearest-neighbor tour is an approximation rather than an exact TSP optimum, and disconnected stops raise a clear error instead of silently producing invalid routes.

Overall, the project demonstrates the practical integration of divide-and-conquer sorting, dynamic programming, shortest-path graph algorithms, and greedy TSP approximation, supported by automated unit tests and empirical scaling benchmarks.

## 8. How to Run

Install Python 3.10+ and run the following in the project directory:

```bash
python -m pip install -r requirements.txt
python main.py
python -m unittest -v
python performance.py
```
