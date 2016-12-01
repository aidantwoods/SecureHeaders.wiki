# done_on_output

```php
void done_on_output ( void )
```

`->done_on_output()` is used to start output buffering with [`ob_start`](https://secure.php.net/manual/function.ob-start.php), and automatically calls [`->done()`](function.done) upon the first byte of output.