# Development

```bash
composer install
composer quality
wiki/scripts/update-wiki.sh
```

`composer quality` runs Pest, PHPStan, and PHPCS. `composer test` is Pest alone. `composer coverage` prints the line coverage.

`tests/AssignTest.php` locks the totals used in the wiki. Those totals are the same ones in the Rust crate and the Go module.

`--push` publishes `wiki/pages` to the GitHub wiki. Turn the wiki on and create one page in the browser before the first push.

Back to [Home](Home).
