# Model Basics
In this tutorial you will learn what models are in DB Manager and how to use them.

## Concept
The core of DB Manager lies in its models, which are abstractions that represent tables in a database. In the context of the database manager, a model is essentially a class.

Through a model, the DB Manager gains insights into the entity it represents, including the name of the corresponding table in the database and its respective columns (along with their data types).

Each model in the DB Manager is assigned a name, which doesn't necessarily have to match the name of the corresponding table in the database. Typically, models have singular names (e.g., User), while tables have plural names (e.g., Users). However, this configuration can be customized as needed.

## Model Definition
Models can be defined in two equivalent ways in DB Manager:

* Calling `DBManager:define(modelName, modelDefinition)`

Let's consider an example to better understand this concept. Suppose we need to create a model that represents a list of bank accounts, which have attributes such as id, name, and balance. In the database, the corresponding table is named Banks.

### Using define method:
```lua
-- it's important save the data in a variable
local conn = DBManager:new({ dialect = "sqlite" })

-- it's obrigatory define a primary key
local Bank = conn:define('Bank', {
    id = {
        type = DBManager.INTEGER, -- we will use INTEGER because we are using sqlite
        primaryKey = true,
        autoIncrement = true
    },
    name = {
        type = DBManager.STRING(), -- we will use STRING because we are using sqlite
        allowNull = false
    },
    balance = {
        type = DBManager.FLOAT(), -- we will use FLOAT because we are using sqlite
        -- allowNull defaults to true
    }
})

-- `conn:define` returns the model, so we can use it directly
print(Bank == conn.models.Bank) -- true
```

## Model synchronization

To synchronize a model with the database, we can use the model:sync() function. By making this call, the DB Manager automatically executes an SQL query to ensure that the model and the corresponding database table are aligned.

> **_NOTE:_** Model synchronization is a critical process as it allows for the preservation of all database data to a local cache table. This feature enables us to optimize our queries by looking at the cache table instead of directly accessing the database.

* Bank:sync() - This creates the table if it doesn't exist (and does nothing if it already exists)

Example:
```lua
Bank:sync()
print("The table for the Bank model was just (re)created!")
```

### Synchronizing all models at once
You can use `DBManager:sync()` to automatically synchronize all models. Example:
```lua
local conn = DBManager({ dialect = "sqlite" })

conn:sync()
print("All models were synchronized successfully.")
```

## Dropping tables
To drop a table related to a model:
```lua
Bank:drop()
print("Bank table dropped!")
```
To drop all tables:
```lua
conn:drop()
print("All tables of database dropped!")
```

