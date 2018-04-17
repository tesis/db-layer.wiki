# MysqliLayer

For each operation we can check errors and affectedRows:

```php

// String
$class->error
// 0 or -1 failure, otherwise success
$class->affectedRows
// Array
$class->errorInfo

[
    [message] => Connection not established, check your credentials
    [file] => ...
    [line] => 106
    [trace] => #0 ...
]

```

## Connect

```php
<?php

require_once __DIR__ .'/vendor/autoload.php';

use Tesis\DBLayer\Database\MySqliLayer;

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

$conn = null;
if(is_null($conn)) {
    $mysqliLayer = new MysqliLayer($config);
    if($mysqliLayer->error === '') {
        echo PHP_EOL . ' conn is active ' . PHP_EOL;
        // Assign globaly
        $conn = $mysqliLayer->conn;
    } else {
        echo PHP_EOL . ' conn NOT active: '  . $mysqliLayer->error . PHP_EOL;
    }
}

```
## Insert

```php

$class = $mysqliLayer;
$data = [
            'uid' => 1,
            'name' => 'tereza',
            'email' => 'email',
            'phone' => 'phone',
            'password' => 'password',
            'address' => 'address',
            'city' => 'city',
            'created' => 'data_created',
        ];
$class->table('users')->insert($data, true);

// Output:  Insert Fail:
Error: Incorrect datetime value: 'data_created' for column 'created' at row 1
Affected rows: -1

//--------------------------------------------

$data = [
            'uid' => 1,
            'name' => 'tereza',
            'email' => 'email',
            'phone' => 'phone',
            'password' => 'password',
            'address' => 'address',
            //'city' => 'city',
            'created' => '2018-18-18',
        ];
$class->table('users')->insert($data, true);

// Output
Error: Missing required fields: city
Affected rows: -1

//--------------------------------------------

$data = [
            'uid' => 1,
            'name' => 'tereza',
            'email' => 'email',
            'phone' => 'phone',
            'password' => 'password',
            // 'address' => 'address',
            //'city' => 'city',
            'created' => '2018-1-1',
        ];

$class->table('users')->insert($data, true);

// Output
Error: Missing required fields: address, city
Affected rows: -1

//--------------------------------------------
$data = [
            'uid' => 1,
            'name' => 'tereza',
            'email' => 'email',
            'phone' => 'phone',
            'password' => 'password',
            'address' => 'address',
            'city' => 'city',
            'created' => '2018-13-03',
        ];
$insert = $class->table('users')->insert($data, true);

// Output
Error: Incorrect datetime value: '2018-13-03' for column 'created' at row 1
Affected rows: -1

//--------------------------------------------
$data = [
            'uid' => 1,
            'name' => 'tereza',
            'email' => 'email',
            'phone' => 'phone',
            'password' => 'password',
            'address' => 'address',
            'city' => 'city',
            'created' => '0000-00-00',
        ];
$class->table('users')->insert($data, true);

// Output
Error: Incorrect datetime value: '0000-00-00' for column 'created' at row 1
Affected rows: -1
// Only for custom insert is valid, because there are settings to let you insert data that are not validated, thus is less safe (mode is set to '')
//--------------------------------------------
$data = [
            'uid' => 1,
            'name' => 'tereza',
            'email' => 'email',
            'phone' => 'phone',
            'password' => 'password',
            'address' => 'address',
            'city' => 'city',
            'created' => '2018-03-03',
        ];
$class->table('users')->insert($data, true);

// Output Pass
Error:
Affected rows: 1

//--------------------------------------------
$data = [
            'uid' => 1,
            'name' => 'tereza',
            'email' => 'email',
            'phone' => 'phone',
            'password' => 'password',
            'address' => 'address',
            'city' => 'city',
            'created' => '2018-03-03',
        ];
$class->table('users')->insert($data, true);

// Output
Error: Duplicate entry '1' for key 'PRIMARY'
Affected rows: -1

//--------------------------------------------

// Insert custom: insert dummy data for fields that are not in data array
- there are settings to let you insert data that are not validated against the mapper, thus is less safe
(properties are read from the table, as we need to know type of the field to insert dummy data, ie: empty or 0, or 0000-00-00 for date)
- mode is set to ''

$data = [
            'name' => 'tereza-pck',
            'email' => 'email-pck',
            'phone' => 'phone',
            'password' => 'password',
            'created' => '2018-1-1',
        ];
$class->table('users', false)->insertCustom($data);

// Output Pass
Error:
Affected rows: 1

```

## Update

```php

// Update non-existing record with wrong data
$data = [
            'uid' => 1,
            'name' => 'tereza simcic',
            'created' => 'date',
        ];
$class->table('users')->update($data, true);

// Output
Error:
Affected rows: 0

//--------------------------------------------
// Update non-existing record
$data = [
            'uid' => 1,
            'name' => 'tereza simcic',
            'created' => '2018-05-03',
        ];
$class->table('users')->update($data, true);

// Output
Error:
Affected rows: 0

//--------------------------------------------
// Update existing record
$data = [
            'uid' => 1,
            'name' => 'tereza simcic',
            'created' => '2018-05-03',
        ];
$class->table('users')->update($data, true);

// Output
Error:
Affected rows: 1

//--------------------------------------------
// Update existing record - wrong date (fail)
$data = [
            'uid' => 1,
            'name' => 'tereza simcic',
            'created' => 'wrong date',
        ];
$class->table('users')->update($data, true);

// Output
Error: Incorrect datetime value: 'wrong date' for column 'created' at row 1
Affected rows: -1

```
## Delete

```php

// Delete non-existing record  - Fail
$class->table('users')->delete(2);
// add field to search for, useful if you want to delete many data with same records or if you have other unique fields
// $class->table('users')->delete(1, 'uid');

// Output
Error:
Affected rows: 0

//---------------------------------
// Delete existing record
$class->table('users')->delete(1);
// $class->table('users')->delete(1, 'uid');

// Output
Error:
Affected rows: 1

```

## Select

### Select with raw SQL statement

```php

$sql = "SELECT * from users";
$res = $class->executeSql($sql);

// $res is empty if no records, otherwise an array of data

Array
(
    [0] => stdClass Object
        (
            [uid] => 169
            [name] => Tereza Simcic
            [email] => tereza.simcic@gmail.com
            [phone] => 1234567890
            [password] => password
            [address] => 4092 Big Circle
            [city] => Borneo
            [created] => 2017-08-31 16:21:20
        )

    [1] => stdClass Object
        (
            [uid] => 170
            [name] => Tereza
            [email] => tereza@gmail.com
            [phone] => 1234567890
            [password] => password
            [address] => 4092 Big Circle
            [city] => Borneo
            [created] => 2017-08-31 16:21:20
        )

)

// Output
Error:
Affected rows: 1

```

### Select - join

```php

// set validation to false: ->table('users', false)
// Recommended to set fields with table name prefix, to avoid ambiguity error
$fields = 'users.uid, users.name, users.address, user_data.cat_name, user_data.dog_name';

$class
   ->table('users', false)
   ->select($fields)
   ->join('user_data', 'users.uid = user_data.user_id')
   ->get();

$res = $class->execute();
// $res (array|false)

// Output
Error:
Affected rows: 1

```

### Select - builder

```php

// Build select + where + get to get all records
$class
    ->table('users')
    ->select('uid, name, email')
    ->where('uid', 1)
    ->get();
$res = $class->execute();

// $res (array|false)

// Output
Error:
Affected rows: 1

//--------------------------------------------
// Build select + where + all - get all records
$class
    ->table('users')
    ->select('uid, name, email, address')
    ->where('address', 'address')
    ->all();

$all = $class->execute();

// $class->sql = 'SELECT uid,name,email,address FROM users WHERE address="address"'

// Output

Error:
Affected rows: 3

//--------------------------------------------
// Build select + where + first - get first record

$class
    ->table('users')
    ->select('uid, name, email, address')
    ->where('address', 'address')
    ->first();

$class->table('users')->select('uid, name, email, address')->where('address', 'address')->first();
$res = $class->execute();

// $class->sql = 'SELECT uid,name,email,address FROM users WHERE address="address" LIMIT 1'


$class->table('users')->select('uid, name, email, address')->first();
$res = $class->execute();

// $class->sql = 'SELECT uid,name,email,address FROM users LIMIT 1'

// Output
Error:
Affected rows: 1

//--------------------------------------------
// Build select + where + get 2 - get only 2 records
$class->table('users')->select('uid, name, email')->where('address', 'address')->get(2);
$res = $class->execute();

// $class->sql = 'SELECT uid,name,email,address FROM users WHERE address="address" LIMIT 2'

// Output
Error:
Affected rows: 2

//--------------------------------------------

// Build select + where + orWhere get 2 - get 2 records
$class->table('users')->select('uid, name, email,address')->where('address', 'address')->orWhere('email', 'email1')->get(2);
$res = $class->execute();

// $class->sql = 'SELECT uid,name,email,address FROM users WHERE address="address" OR email="email1" LIMIT 2'

// Output
Error:
Affected rows: 2

//--------------------------------------------

// Build select + where + andWhere get 2
$class->table('users')->select('uid, name, email,address')->where('address', 'address')->andWhere('email', 'email1')->get(2);
$res = $class->execute();

// $class->sql = 'SELECT uid,name,email,address FROM users WHERE address="address" AND email="email1" LIMIT 2'

// Output
Error:
Affected rows: 2

```