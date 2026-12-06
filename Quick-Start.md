# Quick start

Three drivers, three open slots, travel time in seconds. Hungarian returns the assignment whose times add up to the smallest total.

|  | North | Center | South |
| --- | ---: | ---: | ---: |
| Ada | 8 | 4 | 7 |
| Bo | 5 | 9 | 6 |
| Chen | 6 | 3 | 5 |

```php
use Rumenx\PhpAssign\Assign;
use Rumenx\PhpAssign\Solver;

$drivers = ['Ada', 'Bo', 'Chen'];
$slots = ['North', 'Center', 'South'];
$eta = [[8, 4, 7], [5, 9, 6], [6, 3, 5]];

$assignment = Assign::minimize($eta);

foreach ($assignment->pairs() as [$driver, $slot]) {
    echo $drivers[$driver] . ' -> ' . $slots[$slot]
        . ' (' . $eta[$driver][$slot] . "s)\n";
}
```

| Driver | Slot | Seconds |
| --- | --- | ---: |
| Ada | Center | 4 |
| Bo | North | 5 |
| Chen | South | 5 |
| **Total** |  | **14** |

The pairs are `[row, column]` in the table you passed. Map them back onto your own records.

`guarantee()` is `optimal` for Hungarian, Jonker–Volgenant, auction, and enumerate. It is `heuristic` for both greedy solvers. The same table with `Solver::Greedy` totals 15.

Next: [Solvers](Solvers), [Costs](Costs), [Examples](Examples).
