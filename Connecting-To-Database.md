As of now, **Databoss** can connect to two types of database servers:

- [MySQL](https://www.mysql.com/) (including compatible forks like [MariaDB](https://mariadb.org/))
- [PostgreSQL](https://www.postgresql.org/)

**Note**: To connect to the above mentioned database server(s), corresponding [PDO](http://php.net/manual/en/pdo.drivers.php) extensions must be enabled in your [PHP](https://github.com/vaibhavpandeyvpz/databoss/blob/master) configuration.

Configuration Options
---
To create a **Databoss** connection, you need to pass a few required (and a few optional) configuration options in form a `array` to the `Databoss\Connection` constructor.

Maximum possible options are listed below:

|Name       |Optional |Default                                                                                         |
|-----------|:-------:|:----------------------------------------------------------------------------------------------:|
|`driver`   |**Yes**  |`mysql`                                                                                         |
|`host`     |**Yes**  |`localhost`                                                                                     |
|`port`     |**Yes**  |                                                                                                |
|`database` |**No**   |                                                                                                |
|`username` |**No**   |                                                                                                |
|`password` |**Yes**  |                                                                                                |
|`charset`  |**Yes**  |`utf8`                                                                                          |
|`prefix`   |**Yes**  |                                                                                                |
|`options`  |**Yes**  | [See](https://github.com/vaibhavpandeyvpz/databoss/blob/master/src/ConnectionAbstract.php#L75) |

For e.g. to connect with a [MySQL](https://www.mysql.com/)/[MariaDB](https://mariadb.org/) database, you can create an instance of `Databoss\Connection` as shown below:

```php
<?php

$db = new Databoss\Connection([
    'database' => '<your-db-name>',
    'username' => '<your-db-username>',
    'password' => '<your-db-password>',
]);
```

Similarly to connect to a [PostgreSQL](https://www.postgresql.org/) server, specify `driver` as `pgsql` like it is shown below:
```php
<?php

$db = new Databoss\Connection([
    'driver' => 'pgsql',
    'database' => '<your-db-name>',
    'username' => '<your-db-username>',
    'password' => '<your-db-password>',
]);
```