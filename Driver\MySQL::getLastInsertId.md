Return last insert ID by SQL insert statement over PDO.

```php
string getLastInsertId(void)
```

# Examples

```php
$driver = new Driver\MySQL();
$statement = new Statement\Insert(...);
$driver->query($statement);
$lastId = $driver->getLastInsertId();
```