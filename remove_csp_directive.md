## Description
```php
boolean remove_csp_directive(
    string $directive
    [, mixed $report_only = null ]
)
```

`->remove_csp_directive()` is used to remove a previously added directive from CSP.

## Parameters
### directive
The directive (case insensitive) to remove.

### report_only
Loosely casted as a boolean, `true` ensures the function acts on the report only policy, `false` (the default, as `null` casts to false) ensures the function acts on the enforced policy.