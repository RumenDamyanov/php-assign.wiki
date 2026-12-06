# Examples

```php
use Rumenx\PhpAssign\Assign;
use Rumenx\PhpAssign\Solver;

$eta = [[8, 4, 7], [5, 9, 6], [6, 3, 5]];
$optimal = Assign::minimize($eta);
// 14: Ada to Center, Bo to North, Chen to South

$greedy = Assign::minimize($eta, Solver::Greedy);
// 15

$orders = [[10, null, 12], [7, 9, 8], [15, 6, 11]];
Assign::minimize($orders)->total(); // 24

$taxis = [[4, 8, 6], [9, 3, 7]];
Assign::minimize($taxis)->unassignedCols(); // [2]

$preference = [[9, 2, 7], [4, 8, 3], [6, 5, 8]];
Assign::maximize($preference)->total(); // 25
```

`null` forbids a pair. Row order is the priority used by `Solver::GreedyByRow`.

# Solvers

Hungarian, Jonker–Volgenant, and auction are exact and agree on the total. Greedy takes the cheapest remaining pair. Greedy by row walks the rows you supplied. Enumerate checks every permutation when the longer side is at most 10.

# Development

```bash
composer quality
wiki/scripts/update-wiki.sh
```

Back to [Home](Home).
