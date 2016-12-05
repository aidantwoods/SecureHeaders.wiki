## Description
```php
void reset_csp( mixed $report_only = null )
```

`->reset_csp()` is used to reset the CSP.

## Parameters
### report_only
Loosely casted to a boolean, `true` resets the policy configured by [`->cspro`](cspro), `false` resets the policy configured by [`->csp`](csp).