## Description
```php
void add_header (
    string $name
    [, string $value = null
    [, boolean $attempt_name_correction = true ] ]
)
```

`->add_header()` is used to add a header to SecureHeaders' internal header list.

## Parameters
### name
The name of the header to add to SecureHeaders' internal header list.

### value
The value of the header

### attempt_name_correction
Whether to automatically strip a colon and any subsequent characters from the header name, and whether to auto-capitalise letters after dashes and at the beginning of the header name Like-Standard-Header-Names