# Examples

Each example is one batch. Names, maps, and queues stay in your code. The package sees a cost table and returns pairs.

The totals below are the ones `tests/AssignTest.php` checks, and they match [rust-assign](https://github.com/RumenDamyanov/rust-assign) and [go-assign](https://github.com/RumenDamyanov/go-assign).

**On this page**

- [Driver balancing](Examples#driver-balancing)
- [Couriers and forbidden orders](Examples#couriers-and-forbidden-orders)
- [Taxis when requests outnumber cars](Examples#taxis-when-requests-outnumber-cars)
- [Shift roster](Examples#shift-roster)
- [Machines and jobs](Examples#machines-and-jobs)
- [Clinic rooms](Examples#clinic-rooms)
- [Warehouse aisles](Examples#warehouse-aisles)
- [Reviewers in seniority order](Examples#reviewers-in-seniority-order)
- [A cost computed from coordinates](Examples#a-cost-computed-from-coordinates)
- [Comparing every solver](Examples#comparing-every-solver)
- [What you do with the pairs](Examples#what-you-do-with-the-pairs)

---

## Driver balancing

Idle drivers and open slots. The cost is ETA in seconds. Hungarian minimizes the sum for this cycle. Greedy takes the single cheapest pair first.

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

$optimal = Assign::minimize($eta);
$greedy = Assign::minimize($eta, Solver::Greedy);

foreach ($optimal->pairs() as [$driver, $slot]) {
    echo $drivers[$driver] . ' -> ' . $slots[$slot]
        . ' (' . $eta[$driver][$slot] . "s)\n";
}
```

| Solver | Total | Plan |
| --- | ---: | --- |
| Hungarian | 14 | Ada–Center 4, Bo–North 5, Chen–South 5 |
| Greedy | 15 | Chen–Center 3, Bo–North 5, Ada–South 7 |

> Greedy takes the cheapest cell. Hungarian takes the cheapest complete plan. On this cycle that gap is one second.

The next cycle builds a new table from whoever is free then. Previous pairs are not an input.

---

## Couriers and forbidden orders

Three couriers, three orders. The bike cannot take the catering order, so that cell is `null`.

|  | Noodles | Catering | Pharmacy |
| --- | ---: | ---: | ---: |
| Bike | 10 | forbidden | 12 |
| Car | 7 | 9 | 8 |
| Scooter | 15 | 6 | 11 |

```php
$couriers = ['bike', 'car', 'scooter'];
$orders = ['noodles', 'catering', 'pharmacy'];
$eta = [
    [10, null, 12],
    [7, 9, 8],
    [15, 6, 11],
];

$assignment = Assign::minimize($eta);
// total 24, pairs [0, 0], [1, 2], [2, 1]
```

| Courier | Order | Minutes |
| --- | --- | ---: |
| Bike | Noodles | 10 |
| Car | Pharmacy | 8 |
| Scooter | Catering | 6 |
| **Total** |  | **24** |

Jonker–Volgenant and auction return the same total.

---

## Taxis when requests outnumber cars

Two free cars, three requests. Both cars are assigned. One request stays in `unassignedCols()`.

|  | Station | Hospital | Airport |
| --- | ---: | ---: | ---: |
| Car 12 | 4 | 8 | 6 |
| Car 40 | 9 | 3 | 7 |

```php
$requests = ['station', 'hospital', 'airport'];
$eta = [[4, 8, 6], [9, 3, 7]];

$assignment = Assign::minimize($eta);
// total 7, pairs [0, 0] and [1, 1], unassigned column 2

echo 'still waiting: ' . $requests[$assignment->unassignedCols()[0]];
```

| Car | Request | Minutes |
| --- | --- | ---: |
| Car 12 | Station | 4 |
| Car 40 | Hospital | 3 |
| — | Airport | waiting |

> Sending car 12 to the airport and car 40 to the hospital would total 9.

---

## Shift roster

Workers score shifts. A high score is a shift they want. Maximize the sum.

|  | Morning | Afternoon | Night |
| --- | ---: | ---: | ---: |
| Nia | 9 | 2 | 7 |
| Omar | 4 | 8 | 3 |
| Priya | 6 | 5 | 8 |

```php
$preference = [[9, 2, 7], [4, 8, 3], [6, 5, 8]];
$assignment = Assign::maximize($preference);
// total 25, pairs [0, 0], [1, 1], [2, 2]
```

| Worker | Shift | Points |
| --- | --- | ---: |
| Nia | Morning | 9 |
| Omar | Afternoon | 8 |
| Priya | Night | 8 |
| **Total** |  | **25** |

`total()` is 25 in the points you stored. It is not a negated working value.

---

## Machines and jobs

Setup cost for four machines and four jobs. The optimal total is 140.

|  | Bracket | Shaft | Plate | Housing |
| --- | ---: | ---: | ---: | ---: |
| Lathe | 82 | 83 | 69 | 92 |
| Press | 77 | 37 | 49 | 92 |
| Welder | 11 | 69 | 5 | 86 |
| Mill | 8 | 9 | 98 | 23 |

```php
$setup = [
    [82, 83, 69, 92],
    [77, 37, 49, 92],
    [11, 69, 5, 86],
    [8, 9, 98, 23],
];
$assignment = Assign::minimize($setup);
// pairs [0, 2], [1, 1], [2, 0], [3, 3]
```

| Machine | Job | Setup |
| --- | --- | ---: |
| Lathe | Plate | 69 |
| Press | Shaft | 37 |
| Welder | Bracket | 11 |
| Mill | Housing | 23 |
| **Total** |  | **140** |

---

## Clinic rooms

Three doctors, two rooms. The cost is overtime minutes. One doctor has no room.

|  | Room A | Room B |
| --- | ---: | ---: |
| Doctor 0 | 12 | 30 |
| Doctor 1 | 18 | 10 |
| Doctor 2 | 25 | 8 |

```php
use Rumenx\PhpAssign\Solver;

$overtime = [[12, 30], [18, 10], [25, 8]];
$assignment = Assign::minimize($overtime, Solver::JonkerVolgenant);
// total 20, pairs [0, 0] and [2, 1], unassigned row 1
```

| Doctor | Room | Minutes |
| --- | --- | ---: |
| Doctor 0 | A | 12 |
| Doctor 2 | B | 8 |
| Doctor 1 | — | unassigned |
| **Total** |  | **20** |

> Giving room B to doctor 1 instead would total 22.

---

## Warehouse aisles

Three pickers, three aisles, walking distance. The best plan is the identity: total 8.

|  | Aisle 0 | Aisle 1 | Aisle 2 |
| --- | ---: | ---: | ---: |
| Picker 0 | 4 | 9 | 2 |
| Picker 1 | 8 | 3 | 7 |
| Picker 2 | 6 | 5 | 1 |

```php
$distance = [[4, 9, 2], [8, 3, 7], [6, 5, 1]];
$assignment = Assign::minimize($distance, Solver::Auction);
// total 8, pairs [0, 0], [1, 1], [2, 2]
```

Auction, Hungarian, and Jonker–Volgenant share this total.

---

## Reviewers in seniority order

Rows are reviewers, already sorted by seniority. `Solver::GreedyByRow` gives the first reviewer their favorite remaining paper. Hungarian maximizes the sum.

|  | Paper 0 | Paper 1 | Paper 2 |
| --- | ---: | ---: | ---: |
| Senior | 3 | 5 | 9 |
| Middle | 8 | 7 | 6 |
| Junior | 9 | 2 | 1 |

```php
$fit = [[3, 5, 9], [8, 7, 6], [9, 2, 1]];

$fairSum = Assign::maximize($fit);
// total 25, pairs [0, 2], [1, 1], [2, 0]

$seniority = Assign::maximize($fit, Solver::GreedyByRow);
// total 19, pairs [0, 2], [1, 0], [2, 1]
```

| Rule | Total | Plan |
| --- | ---: | --- |
| Hungarian | 25 | Senior–paper 2 (9), middle–paper 1 (7), junior–paper 0 (9) |
| Greedy by row | 19 | Senior–paper 2 (9), middle–paper 0 (8), junior–paper 1 (2) |

Sort the rows before a greedy-by-row call when seniority, arrival time, or contract rank is the priority.

---

## A cost computed from coordinates

Two drivers and three slots on a grid. Manhattan distance is the cost. Build the table in your code, then call `Assign::minimize()`.

|  | x | y |
| --- | ---: | ---: |
| Driver 0 | 0 | 0 |
| Driver 1 | 10 | 2 |
| Slot 0 | 1 | 0 |
| Slot 1 | 9 | 3 |
| Slot 2 | 4 | 4 |

```php
$drivers = [[0, 0], [10, 2]];
$slots = [[1, 0], [9, 3], [4, 4]];
$costs = [];
foreach ($drivers as $driver) {
    $row = [];
    foreach ($slots as $slot) {
        $row[] = abs($driver[0] - $slot[0]) + abs($driver[1] - $slot[1]);
    }
    $costs[] = $row;
}

$assignment = Assign::minimize($costs);
// total 3, pairs [0, 0] and [1, 1], unassigned column 2
```

The distances are `1, 12, 8` and `11, 2, 8`. Driver 0 takes slot 0 (1). Driver 1 takes slot 1 (2). Slot 2 stays open.

Write `null` into a cell when a driver is too far, or the slot needs a vehicle the driver does not have.

---

## Comparing every solver

```php
$eta = [[8, 4, 7], [5, 9, 6], [6, 3, 5]];
foreach (Solver::cases() as $solver) {
    $assignment = Assign::minimize($eta, $solver);
    echo $solver->name() . ' ' . $assignment->total()
        . ' ' . $assignment->guarantee()->value . PHP_EOL;
}
```

| Solver | Total | Guarantee |
| --- | ---: | --- |
| Hungarian | 14 | optimal |
| Jonker–Volgenant | 14 | optimal |
| Auction | 14 | optimal |
| Greedy | 15 | heuristic |
| Greedy by row | 14 | heuristic |
| Enumerate | 14 | optimal |

Greedy by row prints 14 here because walking these rows happens to pick the optimal pairs. On `[[4, 1], [3, 2], [5, 0]]`, global greedy totals 3 and greedy by row totals 4. Hungarian totals 3.

---

## What you do with the pairs

```php
foreach ($assignment->pairs() as [$driver, $slot]) {
    dispatch($drivers[$driver], $slots[$slot]);
}
foreach ($assignment->unassignedCols() as $slot) {
    holdForNextCycle($slots[$slot]);
}
```

`dispatch` and `holdForNextCycle` are yours. They can write a database row, notify a phone, or leave the order in a queue.
