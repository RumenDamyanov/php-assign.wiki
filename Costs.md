# Costs

A cost table has one row per agent and one column per task. The number in a cell is whatever you want optimized: seconds, cents, a preference point, a setup charge. The solver adds those numbers. It does not convert units.

## Integers

Every finite cell is a PHP `int`. `null` forbids the pair. `0` is a real cost.

Scale before the call.

- Travel time: milliseconds, or whole seconds.
- Money: cents.
- Preferences: points, already rounded.
- A floating ETA: multiply by 1000 and round to an int in your code, so two exact solvers cannot disagree about a fraction.

If a sum does not fit in a PHP int, the error reason is `total_overflow` and no pairs are returned. A single cost near `PHP_INT_MAX` is `cost_out_of_range`.

## Shape

```php
$eta = [[8, 4, 7], [5, 9, 6], [6, 3, 5]];
$orders = [[10, null, 12], [7, 9, 8], [15, 6, 11]];
```

The table must be a list of lists. An associative array, a row that is not a list, or a float cell throws `AssignException` with reason `invalid_matrix`. Rows of different lengths are `ragged`.

Build the table yourself when the cost comes from coordinates:

```php
$costs = [];
foreach ($drivers as $driver) {
    $row = [];
    foreach ($slots as $slot) {
        $row[] = abs($driver[0] - $slot[0]) + abs($driver[1] - $slot[1]);
    }
    $costs[] = $row;
}
```

## Rectangular tables

Two taxis and three requests is a 2×3 table. Both taxis are assigned and one request stays in `unassignedCols()`. Three doctors and two rooms leave one doctor in `unassignedRows()`.

Exact solvers assign as many pairs as the shorter side allows, when the allowed cells permit it, and then optimize the sum. Greedy stops when its rule cannot place another pair.

## Objective

`Assign::minimize()` is the small total: travel time, setup cost, overtime.

`Assign::maximize()` is the large total: preference points, a fit score. The number from `total()` is still the sum of your original cells.

## Limits

A side longer than 2048 is reason `too_large`. Enumerate refuses a longer side above 10 with reason `enumerate_limit`.

## Reading the result

| Method | What you get |
| --- | --- |
| `pairs()` | `[row, column]` list, sorted by row |
| `total()` | Sum of the original costs of those pairs |
| `columnFor($row)` | The column, or `null` |
| `rowFor($column)` | The row, or `null` |
| `unassignedRows()` | Indexes still waiting |
| `unassignedCols()` | Indexes still waiting |
| `guarantee()` | `optimal` or `heuristic` |
| `solver()` | The rule that produced the result |
| `count()` | Number of pairs |

Keep `array $drivers` and `array $slots` next to the table, and index them with the pairs.
