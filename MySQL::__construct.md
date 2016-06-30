Create RsORM MySQL driver, wrapper of PDO class. Driver doesn`t extend PDO class, but initializes it by the first query execution.

```php
__construct(string $host = null, int $port = null, string $user = null,
string $pass = null, string$dbname = null)
```

# Examples

## With no parameters

```php
try {
    $driver = new Driver\MySQL();
} catch (\Exception $e) {
    echo "Connection failed: {$e->getMessage()}";
}
```

## With parameters

```php
try {
    $driver = new Driver\MySQL("127.0.0.1", 1234, "root", "123456", "testdb");
} catch (\Exception $e) {
    echo "Connection failed: {$e->getMessage()}";
}
```