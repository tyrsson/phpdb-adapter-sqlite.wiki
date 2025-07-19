# Supported Parameters

```php
return [
    'db' => [
        'driver'     => 'sqlite', 
        'connection' => [
            'dsn'      => 'C:/path/to/your_database.db, // sqlite, dsn is the only supported parameter
            'charset'  => 'utf8',
            'driver_options' => [], // driver_options
        ],
        'options'    => [ // new config value,
            'buffer_results' => false, // buffer_results, gets passed to Statement, default is false
        ],
        'profiler' => Profiler::class|true, // new config value
    ],
];
```

## Possible Values

* driver
  - string 'sqlite'
  - string classname Pdo\Pdo::class
* charset
  - string 'utf-8' or any valid sqlite charset
* options
  - array of valid PDO\Sqlite driver options