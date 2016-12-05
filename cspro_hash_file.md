## Description
```php
string cspro_hash_file(
    string $friendly_directive,
    string $string
    [, string $algo = 'sha256' ]
)
```

`->cspro_hash_file()` is an alias for [`->csp_hash`](csp_hash) with [report_only](csp_hash#report_only) set to true, and [is_file](csp_hash#is_file) set to true.