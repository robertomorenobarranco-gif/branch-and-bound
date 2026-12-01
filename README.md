# Branch & Bound Explorer

Interactive web application that shows how the **Branch-and-Bound** algorithm solves an Integer Programming problem.

```
Maximize   z = 8x1 + 11x2
subject to 5x1 + 7x2 <= 40
           4x1 + 2x2 <= 24
           x1, x2 >= 0 and integer
```

**Optimal integer solution:** x1 = 1, x2 = 5, z* = 63 (LP relaxation: x1 = 4.889, x2 = 2.222, z = 63.556).

## Features
1. **Problem formulation:** shows the objective and constraints. The problem can also be edited.
2. **LP relaxation:** solves the continuous relaxation with a two-phase simplex written from scratch.
3. **Branch-and-Bound:** branching, bounding, and pruning (by bound, by infeasibility, by integrality).
4. **Interactive search tree:** generated dynamically at run time. You can step forward and back, auto-play, and click any node to see its LP solution, its branching constraints, and why the algorithm made its decision.
5. **Feasible-region plot:** shows each node's subregion, the branching cuts, the integer points, and the incumbent.
6. **Final results:** optimal solution, objective value, number of explored nodes, and pruning statistics.

Options: depth-first, breadth-first, or best-bound node selection; most-, first-, or last-fractional branching variable; down or up branch first.

## Tech
Plain HTML, CSS, and JavaScript in a single `index.html` file. No libraries are used; the simplex and Branch-and-Bound logic are implemented by hand. Deployed with GitHub Pages.
