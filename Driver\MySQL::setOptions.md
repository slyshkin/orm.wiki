Set PDO connection options.

```php
void setOptions(array $options)
```

# Examples

```php
$driver = new Driver\MySQL();
$driver->setOptions([
    PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
]);
```