## Description
```php
string csp_hash_file(
    string $friendly_directive,
    string $string
    [, string $algo = 'sha256'
    [, mixed $report_only = null ] ]
)
```

`->csp_hash_file()` is an alias for [`->csp_hash`](csp_hash) with [is_file](csp_hash#is_file) set to true.