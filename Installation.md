# Installation

The recommended way to install DBLayer is through
[Composer](http://getcomposer.org).

```shell
# Install Composer
curl -sS https://getcomposer.org/installer | php
```

Next, run the Composer command to install the latest stable version of DBLayer:

```shell
composer require tesis/db-layer

# Add scripts to composer json:
"scripts": {
    "post-update-cmd": "DBLayer\\Loader::postUpdate",
    "post-install-cmd": "DBLayer\\Loader::postInstall"
}
```
or insert in your composer:

```shell
"require": {
    "tesis/db-layer": "1.0.x-dev"
},
"require-dev": {
    "phpunit/phpunit": "^6.5"
},

"scripts": {
    "post-update-cmd": "DBLayer\\Loader::postUpdate",
    "post-install-cmd": "DBLayer\\Loader::postInstall"
}

# Run: composer update / composer install
```

After installing, you need to require Composer's autoloader:

```php
require 'vendor/autoload.php';
```

You can then later update DBLayer using composer:

```shell
composer update
 ```

Start with

```shell
# Change database credentials, write env.ini file
php vendor/tesis/db-layer/init
```

## Credentials
add/change credentials in config/dbLayer.php file

## Migrate
if you database and / or tables are not yet created,
create them manually or prepare simple migration and seeder file
(examples in database/migrations and database/seeders dir)

```shell
php vendor/tesis/db-layer/migrator
```
after running migrator, new database is created
tables are created
tables are populated

### Example of configuration file
```php
$config = [
    'dbHost' => 'localhost',
    'dbUser' => 'user',
    'dbPass' => 'pass',
    'dbName' => 'test_db',
    'dbCharset' => 'utf8',
    'mapperDir' => 'mappers',
    'mapperFile' => 'dbTablesMapper',
    'mapperType' => 'json',
    'contactEmail' => 'your_email@dot.com',
    'environment' => 'dev',
    'debug' => true
];

```

### Geneate table mapper

run the command bellow and you'll be guided through the process

```shell
php vendor/tesis/db-layer/generator

// Examples of mapper files for databas with 2 tables: users, user_data
// mapper .json file
{
    "meta": {
        "generated": "2018-04-16 11:39:08",
        "database": "test_db"
    },
    "tables": {
        "user_data": {
            "fields": [
                "id",
                "user_id",
                "cat_name",
                "dog_name"
            ],
            "null": [],
            "PK": "id",
            "AI": "id"
        },
        "users": {
            "fields": [
                "uid",
                "name",
                "email",
                "phone",
                "password",
                "address",
                "city",
                "created"
            ],
            "null": [],
            "PK": "uid",
            "AI": "uid"
        }
    }
}

// mapper .php file:
<?php // File: mappers/dbTablesMapper.php
// Database `test_db` tables generated: 04/16/2018 08:47:47

return $tables = [
    "user_data"=> [
        "fields"=> [
            "id",
            "user_id",
            "cat_name",
            "dog_name"
        ],
        "null"=> [],
        "PK"=> "id",
        "AI"=> "id"
    ],
    "users"=> [
        "fields"=> [
            "uid",
            "name",
            "email",
            "phone",
            "password",
            "address",
            "city",
            "created"
        ],
        "null"=> [],
        "PK"=> "uid",
        "AI"=> "uid"
    ]
];

// mapper .ini file
;File: mappers/dbTablesMapper.ini
;Database `test_db` tables generated: 04/10/2018 19:07:32

[user_data]
field[] = "id"
field[] = "user_id"
field[] = "cat_name"
field[] = "dog_name"
PK = "id"
AI = "id"

[users]
field[] = "uid"
field[] = "name"
field[] = "email"
field[] = "phone"
field[] = "password"
field[] = "address"
field[] = "city"
field[] = "created"
PK = "uid"
AI = "uid"
```