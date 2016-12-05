## Description
```php
string cspro_hash(
    string $friendly_directive,
    string $string
    [, string $algo = 'sha256'
    [, mixed $is_file = null ] ]
)
```

`->cspro_hash()` is an alias for [`->csp_hash`](csp_hash) with [report_only](csp_hash#report_only) set to true.