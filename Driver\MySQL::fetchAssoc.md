Execute select statement and return 1 row as result.

```php
array fetchAssoc(Statement\AbstractStatement $statement)
```

# Examples

```php
$driver = new Driver\MySQL();
$statement = new Statement\Select(...);
$row = $driver->fetchAssoc($statement);
```