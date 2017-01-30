**Databoss** can easily be installed via **composer** ([official website](https://getcomposer.org/)) by running below command in a **Command Prompt** or **Terminal** in your project's folder:

```bash
composer require vaibhavpandeyvpz/databoss
```

Then in your `index.php`, you need to include **composer**'s autoloader and create a connection as shown below:

```php
<?php

require_once __DIR__ . '/vendor/autoload.php';

$connection = new Databoss\Connection([
    // ... connection options
]);
```