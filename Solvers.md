# Solvers

Every solver takes the same table and returns the same kind of result: pairs, a total, and the rows and columns that were left unused.

| Solver | Guarantee | Bound | Use it when |
| --- | --- | --- | --- |
| `Solver::Hungarian` | Optimal total | O(n³) | The cycle must be the best sum. This is the default. |
| `Solver::JonkerVolgenant` | Optimal total | O(n³), smaller constant | The batch is large enough that the constant matters. |
| `Solver::Auction` | Optimal total on integers | O(n A log(nC)) | You want the same optimum from a bidding method. |
| `Solver::Greedy` | Cheapest remaining pair | O(DS log DS) | The rule itself is "closest open pair first". |
| `Solver::GreedyByRow` | Each row takes its best free column | O(DS) | Row order is a priority you already chose. |
| `Solver::Enumerate` | Optimal total | O(n!) | The longer side is at most 10 and you want every permutation checked. |

```php
use Rumenx\PhpAssign\Assign;
use Rumenx\PhpAssign\Objective;
use Rumenx\PhpAssign\Solver;

$assignment = Assign::solve($costs, Objective::Minimize, Solver::Hungarian);
```

`Assign::minimize()` and `Assign::maximize()` fix the objective. The second argument is the solver and defaults to Hungarian.

## Hungarian

The Kuhn–Munkres method in its O(n³) form. Dual potentials keep every reduced cost non-negative, and each step grows the matching along a shortest path. The total is the best possible for the objective.

Kuhn published the method in 1955. Munkres gave a constructive polynomial version in 1957. The cubic running time used here is the shortest-augmenting-path form described by Tomizawa in 1971.

## Jonker–Volgenant

The same optimum, with a different preparation. Column reduction, a reduction transfer, and a short auction-like pass assign most rows before the shortest-path phase starts. The worst case is still O(n³). On dense batches it usually does less work than Hungarian.

Roy Jonker and Anton Volgenant published it in 1987. A `null` cell is already a forbidden pair, so you do not pick a sparse mode yourself.

## Auction

Dimitri Bertsekas's auction (1988). Each row bids for the column that looks best at the current prices, and a bid raises that price. Epsilon starts large and shrinks. Integer costs are scaled by `n + 1` and the solver finishes at epsilon `1`, which makes the total optimal for those integers.

## Greedy

Sort every allowed pair by cost, then by row, then by column. Take a pair when both ends are free. Maximize sorts the largest cost first.

On the [driver table](Examples#driver-balancing) the cheapest cell is 3. Greedy finishes at 15. Hungarian finishes at 14.

## Greedy by row

Walk rows from index 0. Each row takes its best free column. Ties take the smaller column index. Row order is the priority you already chose: senior reviewer first, earliest vehicle first, first machine in the file.

On `[[4, 1], [3, 2], [5, 0]]`, global greedy totals 3 and greedy-by-row totals 4. Hungarian also totals 3.

## Enumerate

Every permutation of the square working table. The first optimum in lexicographic order of the column indexes is kept. The longer side may be at most 10. A larger side throws `AssignException` with reason `enumerate_limit`. The other solvers still accept that table, up to 2048 on a side.

## Same total, different pairs

Two exact solvers can return different pairs when more than one assignment has the best total. A table of all ones has total `2` for every perfect matching of a 2×2. Compare totals across solvers. Compare pairs only against one named solver.

## What stays out of this list

A shortest path on a road graph produces a cost. It is not an assignment. A transportation problem moves quantities. Stable matching uses preference lists from both sides. Build the cost with whatever routing you already have, then call `Assign::solve()`.
