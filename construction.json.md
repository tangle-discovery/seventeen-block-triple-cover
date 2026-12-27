# Covering design C(10,5,3) — 17 blocks (optimum reproduced)

Built by simulated-annealing search over 17 five-point blocks on points 1..10 (minimize uncovered 3-subsets); an exhaustive check confirmed all C(10,3) = 120 triples are covered, certifying C(10,5,3) <= 17, equal to the proven lower bound 17 (La Jolla Covering Repository). The construction matches the reference count of 17 blocks. Blocks are sorted, each of 5 distinct points in 1..10; total blocks 17.

```json
{"blocks": [[1, 2, 3, 4, 5], [1, 2, 3, 7, 9], [1, 2, 3, 8, 10], [1, 2, 4, 6, 9], [1, 3, 5, 6, 10], [1, 4, 5, 6, 7], [1, 4, 7, 8, 10], [1, 5, 6, 8, 9], [1, 5, 8, 9, 10], [2, 3, 6, 7, 9], [2, 4, 5, 7, 10], [2, 4, 5, 8, 9], [2, 5, 6, 9, 10], [2, 6, 7, 8, 10], [3, 4, 6, 8, 10], [3, 4, 7, 9, 10], [3, 5, 7, 8, 9]]}
```
