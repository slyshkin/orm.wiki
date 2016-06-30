Set MySQL connection charset over PDO. Charset parameter should be Charset constant.

```php
setCharset(string $charset)
```

# Examples

```php
$driver = new MySQL\Driver();
$driver->setCharset(MySQL\Driver::UTF8);
```