Set MySQL connection charset over PDO. Charset parameter should be [[charset constant|Driver\MySQL#charset-constants]].

```php
void setCharset(string $charset)
```

# Examples

```php
$driver = new MySQL\Driver();
$driver->setCharset(MySQL\Driver::UTF8);
```