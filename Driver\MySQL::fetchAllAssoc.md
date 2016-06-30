Execute select statement and return selected rows as result.

```php
fetchAllAssoc(Statement\AbstractStatement $statement)
```

# Examples

```php
$driver = new Driver\MySQL();
$statement = new Statement\Select(...);
$rows = $driver->fetchAllAssoc($statement);
```