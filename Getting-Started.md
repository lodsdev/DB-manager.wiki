In this tutorial you will learn to make a simple setup of DB Manager.

## Connecting to database
To connect to the database, you must create a DB Manager instance. This can be by either passing the connection parameters separately to the DBManager constructor.

```lua
-- Option 1: SQLite
local conn = DBManager:new({
    dialect = "sqlite",
    storage = "databases/db.sqlite"
})

-- Option 2: MySQL
local conn = DBManager:new({
    dialect = "mysql",
    host = "localhost",
    port = 3306,
    username = "root",
    password = "123456",
    database = "test_db_manager",
})
```