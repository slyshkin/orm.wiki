Execute select statement and return 1 object of specified class.

```php
State\Entity fetchClass(Statement\AbstractStatement $statement)
```

# Examples

```php
$driver = new Driver\MySQL();
$statement = new Statement\Select(...);
$object = $driver->fetchClass($statement);
```