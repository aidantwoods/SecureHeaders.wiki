## Description
```php
void safe_mode_exception ( string $name )
```

`->safe_mode_exception()` is used to add an exception to safe mode.

## Parameters
### name
Specify the name of the header that you wish to be exempt from safe mode warnings and auto-modification.

(Note that if you want to turn safe mode off for all headers, use [`->safe_mode(false)`](safe_mode) – safe mode is **not** on by default.)

## Examples
If you would like to enable safe mode and allow full use of the HSTS header, but still protect against accidental misuse of the HPKP header, the following would work.
```php
$headers->hsts();
$headers->safe_mode();
$headers->safe_mode_exception('strict-transport-security');
```

