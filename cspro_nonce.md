## Description
```php
string cspro_nonce(
    string $friendly_directive
)
```

`->cspro_nonce()` is an alias for [`->csp_nonce()`](csp_nonce) with [report_only](csp_nonce#report_only) set to true.

**Make sure not to use nonces where the content given the nonce is partially of user origin! This would allow an attacker to bypass the protections of CSP!**