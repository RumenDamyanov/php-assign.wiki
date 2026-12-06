## php-assign

Pair each row of a cost table with at most one column and return the total. You choose the solver. Your program decides what a row and a column are.

| | |
| --- | --- |
| Repository | [RumenDamyanov/php-assign](https://github.com/RumenDamyanov/php-assign) |
| Package | `rumenx/php-assign` |
| Same totals | [rust-assign](https://github.com/RumenDamyanov/rust-assign), [go-assign](https://github.com/RumenDamyanov/go-assign) |

### Start here

- [Installation](Installation)
- [Quick start](Quick-Start)
- [Solvers](Solvers)
- [Costs](Costs)
- [Examples](Examples)
- [Development](Development)

### One batch

A driver-balancing cycle, a dispatch wave, or a roster build is one call. Build the table, read `pairs()`, and apply them. The package keeps no memory of the previous call.

`Assign::minimize()` uses Hungarian. Pass `Solver::Greedy` or `Solver::GreedyByRow` when the rule itself is the product decision. The numbers are on [Examples](Examples).
