Welcome to the db-layer wiki!
# Introduction

Welcome to the Tesis DBLayer, containing sql-generator, mysqli and pdo layer!

... A simple DB layer for mysqli extension and PDO class. It is based on mappers, files holding database table fields, primary key and auto_increment properties, which is helpful to compare fields for CRUD or select operations, and to provide better way to prevent SQL injections (only existing fields are selected, or inserted, ...)


## DBLayer features:

- creating table mapper with sql-generator on the existing database
- process queries dynamically with built-in mysqli/pdo layer
- simple migrator and seeder to populate a database
- PDO and MySqli Layer are using prepared statement and along with generated mapper are much safer regarding SQL injections


## Why?

I've been working on many projects with legacy code base, having non-normalized tables and I was searching for an approach that might help me during development process. With generated mapper, I can check easiliy which columns do we have in a table, checking primary key and auto_increment property.

In the past I used few different approaches:

- mapping table columns in a model, which might not be consistent enough
- checking on runtime table columns and create dynamic SQL statements, which might be slow

new approach: create a mapper in json, ini or php format and validate table properties against it might be faster and more important, it helps to prevent SQL injection, as non-existing columns cannot be inserted


## How layers are working?

we have a mapper with all columns in a table and when we are performing SQL operations, the layer validates the fields for CRUD or select statements.
If the the field doesn't exist, it simply skip it.
This way, an additonal security for SQL injection is provided.

PDO and mysqli layer provide the same builder for all sql queries.

## Todos
- providing better console operations (maybe using Symphony console )
- providing more layers such as postgree, mariaDb, sqlite, mongoDb

### Basic methods in DbAdapterInterface:

#### 1 Opening and closing connection

```code
openConnection();
closeConnection($conn);
```

#### 2 Crud operations

```sh
insert();
update(array $data = null);
delete($id = '');
```

#### 3 Search operations

A get() is a base method implemented in first() and all() method, which provides a query for limited searches,
ie get(4) searches for 4 records with specified filters

```sh
// Get all records
get();

// Get limited number of records
get(4)
```

B Find first record with the specified filter

```sh
first();
```

C find all records

```sh
all();
```

#### 4 helper methods for executing a specific query for a build query
execute();

#### 5 execute query with specified sql statement

```sh
executeSql($sql = '');
```

### Config file

contains information for DB access (host, user, password, db name and mapper location file) and is created during the installation

### .env.ini file:

same content as config file and is created after the installation with running
init process

```