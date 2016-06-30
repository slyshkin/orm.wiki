Execute select statement and return array of objects of specified class.

```php
State\Entity[] fetchAllClass(Statement\AbstractStatement $statement)
```

# Examples

```php
$driver = new Driver\MySQL();
$statement = new Statement\Select(...);
$objects = $driver->fetchAllClass($statement);
```