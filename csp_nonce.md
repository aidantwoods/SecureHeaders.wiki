## Description
```php
string csp_nonce(
    string $friendly_directive
    [, mixed $report_only = null ]
)
```

`->csp_nonce()` can be used to securely generate a nonce value, and have it be added to the [`$friendly_directive`](#friendly_directive) in CSP.

**Make sure not to use nonces where the content given the nonce is partially of user origin! This would allow an attacker to bypass the protections of CSP!**

## Parameters
### friendly_directive
The (case insensitive) [friendly name](friendly_directives_and_sources#directives) that the nonce should be to be added to.

### report_only
Loosely casted as a boolean. Indicates that the hash should be added to the report only policy `true`, or the enforced policy `false`.

## Return Values
Returns the nonce value