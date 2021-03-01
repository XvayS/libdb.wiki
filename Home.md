# Plugins

## DB_Plugin_MySQL

**Description**

MySQL and MariaDB (an opensource fork of MySQL) are powerful, server based database managers which support very large databases and high concurrency. `libdb` uses opensource MariaDB library to connect MySQL and MariaDB databases seemlessly. When shipping your script, you will need to add `libmariadb.dll` (Windows) and `libmariadb.so` (Linux) to your package.

There is no additional driver to install, all is ready to connect a MySQL or MariaDB server. For more information about MariaDB: https://mariadb.org/.

After calling [DB_UseMySQL()](#db_usemysql), a MySQL or MariaDB database has to be connected using [DB_Open()](#db_open) before using any other database functions. MySQL specific parameters have to be passed in the `DatabaseName` parameter of [DB_Open()](#db_open):

- `host`            - Name of host or IP address to connect to.
- `port`            - Port number to connect to at the server host.
- `dbname`          - The database name.


If you are running MySQL/MariaDB server on the same machine as `soldatserver`, you would like to use a socket connection instead of a TCP.
To do so you should specify `host=localhost` in the `DatabaseName` parameter and make sure there is a socket path configured in the `my.cnf` file (usually in `/etc/mysql/`):

```ini
[mysqld]
socket=/tmp/mysql.sock

[client]
socket=/tmp/mysql.sock
```

**Remarks**

See also [DB_UseMySQL()](#db_usemysql).

## DB_Plugin_ODBC

**Description**

ODBC is a standard application programming interface (API) for accessing database management systems (DBMS). The designers of ODBC aimed to make it independent of database systems and operating systems.

After calling [DB_UseODBC()](#db_useodbc), a database has to be opened using [DB_Open()](#db_open) with a registered ODBC database name as `DatabaseName` before using any other database functions.

It is possible to obtain a list of available ODBC drivers by calling the function [DB_ExamineDrivers()](#db_examinedrivers).

**Remarks**

See also [DB_UseODBC()](#db_useodbc).

## DB_Plugin_PostgreSQL

**Description**

PostgreSQL is a powerful, server based database manager which support very large databases and high concurrency. It is free to use in commercial projects. There is no additional driver to install, all is ready to connect a PostgreSQL server. For more information about PostgreSQL: https://www.postgresql.org/

After calling [DB_UsePostgreSQL()](#db_usepostgresql), a PostgreSQL database has to be connected using [DB_Open()](#db_open) before using any other database functions.
PostgresSQL specific parameters can be passed in the `DatabaseName` parameter of [DB_Open()](#db_open):

- `host`            - Name of host to connect to.
- `hostaddr`        - Numeric IP address of host to connect to.
- `port`            - Port number to connect to at the server host.
- `dbname`          - The database name. Defaults to be the same as the user name.
- `connect_timeout` - Maximum wait for connection, in seconds (write as a decimal integer string).

    Zero or not specified means wait indefinitely.
    It is not recommended to use a timeout of less than `2` seconds.

**Remarks**

See also [DB_UsePostgreSQL()](#db_usepostgresql).

## DB_Plugin_SQLite

**Description**

SQLite is a file based, serverless database manager. There is no driver or additional files to install, all is ready to use. SQLite is widely spread accross the industry and is considered to be one of the best embedded database manager available. For more information about SQLite: https://www.sqlite.org/

To create a new empty database, create an empty file first. Database commands can now be used to create tables and add records.

After calling [DB_UseSQLite()](#db_usesqlite), a SQLite database has to be opened using [DB_Open()](#db_open) before using any other database functions.

**Remarks**

See also [DB_UseSQLite()](#db_usesqlite).

# Functions

## DB_AffectedRows()
```pascal
Function DB_AffectedRows(DatabaseID: LongInt): LongInt;
```

**Description**

Returns the number of rows affected by the last [DB_Update()](#db_update) operation.

**Parameters**

- `DatabaseID` - Specifies the database to use.

**Return value**

Returns the number of the affected rows.

## DB_CheckNull()

```pascal
Function DB_CheckNull(DatabaseID: LongInt; Column: Word): Boolean;
```

**Description**

Checks if the content of the specified database column is null. This command is only valid after a successful [DB_FirstRow()](#db_firstrow), [DB_PreviousRow()](#db_previousrow) or [DB_NextRow()](#db_nextrow).

**Parameters**

- `DatabaseID` - Specifies the database to use.
- `Column`     - Specifies the column to use. [DB_ColumnIndex()](#db_columnindex) is available to get the index of a named column.

**Return value**

Returns `True` is the data is null, `False` otherwise.

## DB_Close()

```pascal
Procedure DB_Close(DatabaseID: LongInt);
```

**Description**

Close the specified `DatabaseID` (and connections/transactions if any). No further operations are allowed on this database.

All remaining opened databases are automatically closed when the program ends.

**Parameters**

- `DatabaseID` - Specifies the database to close.

## DB_ColumnIndex()

```pascal
Function DB_ColumnIndex(DatabaseID: LongInt; ColumnName: WideString): Word;
```

**Description**

Returns the index of the column after executing a query with [DB_Query()](#db_query) in the opened `DatabaseID`. This can be useful for use with commands like [DB_GetLong()](#db_getlong) which require a column index.

**Parameters**

- `DatabaseID` - Specifies the database to close.
- `ColumnName` - Specifies the name of the column to get the index of.

**Return value**

Returns the index of the specified column. This is only valid after having executed a query with [DB_Query()](#db_query).

## DB_ColumnName()

```pascal
Function DB_ColumnName(DatabaseID, Column: Integer): PChar;
```

**Description**
Return the name of the specified column in the `DatabaseID`.

**Parameters**

- `DatabaseID` - Specifies the database to use.
- `Column`     - Specifies the column to use.

**Return value**

Returns the name of the column.

## DB_Columns()

```pascal
Function DB_Columns(DatabaseID: LongInt): Word;
```

**Description**

Returns the numbers of columns (fields) in the opened `DatabaseID`.

**Parameters**

- `DatabaseID` - Specifies the database to use.

**Return value**

Returns the number of columns in the database.

## DB_ColumnSize()

```pascal
Function DB_ColumnSize(DatabaseID: LongInt; Column: Word): LongInt;
```

**Description**

Return the size of the specified column in the `DatabaseID`. It is especially useful when the size of the column can change depending of the records, like a string column.

**Parameters**

- `DatabaseID` - Specifies the database to use.
- `Column`     - Specifies the column to use.

**Return value**

Returns the size of the column in bytes.

## DB_ColumnType()

```pascal
Function DB_ColumnType(DatabaseID: LongInt; Column: Word): TDatabaseColumnType;
```

**Description**

Return the type of the specified column in the `DatabaseID`.

**Parameters**

- `DatabaseID` - Specifies the database to use.
- `Column`     - Specifies the column to use.

**Return value**

Returns the type of the given column.

Type values can be:

- `DB_Type_Undefined` - The type is undefined or the function has failed (e.g. it was not possible to determine the data type)
- `DB_Type_Long`      - Numeric format (a `LongInt` in Pascal)
- `DB_Type_String`    - String format (a `PChar` in Pascal)
- `DB_Type_Float`     - Numeric float format (a `Single` in Pascal)
- `DB_Type_Double`    - Numeric double format (a `Double` in Pascal)
- `DB_Type_Quad`      - Numeric quad format (an `Int64` in Pascal)

## DB_DriverDescription()

```pascal
Function DB_DriverDescription(): PChar;
```

**Description**

Returns the description of the current database driver. Drivers are listed using the [DB_ExamineDrivers()](#db_examinedrivers) and [DB_NextDriver()](#db_nextdriver) functions.

**Return value**

Returns the description string.

**Remarks**

This is an ODBC database specific command.

## DB_DriverName()

```pascal
Function DB_DriverName(): PChar;
```

**Description**

Return the name of the current database driver. Drivers are listed using the [DB_ExamineDrivers()](#db_examinedrivers) and [DB_NextDriver()](#db_nextdriver) functions.

**Return value**

Returns the name of the driver.

**Remarks**

This is an ODBC database specific command.

## DB_Error()

```pascal
Function DB_Error(): PChar;
```

**Description**

Returns a description of the last database error in text format. This is especially useful with the following functions: [DB_Open()](#db_open), [DB_Query()](#db_query) and [DB_Update()](#db_update).

**Return value**

Returns the error description.

**Example**

```pascal
// Get all the records in the 'players' table
If DB_Query(0, 'SELECT * FROM players') Then Begin
    // ...
    DB_FinishQuery(0);
End Else
    WriteLn('Error: Can`t execute the query: ' + DB_Error);
```

## DB_ExamineDrivers()

```pascal
Function DB_ExamineDrivers(): Boolean;
```

**Description**

Examines the database drivers available on the system.

**Return value**

If ODBC isn't installed or no drivers are available, it returns `False`, otherwise [DB_NextDriver()](#db_nextdriver) can be used to list all the drivers.

**Remarks**

This is an ODBC database specific command.

**Example**

```pascal
If DB_ExamineDrivers Then Begin
  WriteLn('List of ODBC drivers installed:');
  While DB_NextDriver Do
    WriteLn('Name: ' + DB_DriverName + '; Description: ' + DB_DriverDescription);
End Else
  WriteLn('No ODBC drivers installed!');
```

## DB_FinishQuery()

```pascal
Procedure DB_FinishQuery(DatabaseID: LongInt);
```

**Description**

Finish the current database SQL query and release its associated resources. Query related functions like [DB_FirstRow()](#db_firstrow) or [DB_NextRow()](#db_nextrow) can't be used anymore.

**Parameters**

- `DatabaseID` - Specifies the database to use.

**Example**

```pascal
// Get all the records in the 'players' table
If DB_Query(0, 'SELECT * FROM players') Then Begin
  While DB_NextRow(0) Do // Loop for each record
    WriteLn(DB_GetString(0, 0)); // Display the content of the first column
 
  DB_FinishQuery(0);
End;
```

## DB_FirstRow()

```pascal
Function DB_FirstRow(DatabaseID: LongInt): Boolean;
```

**Description**

Retrieves information about the first `DatabaseID` row. The [DB_QueryX()](#db_queryx) with a DB_Cursor_Dynamic has to be used instead of [DB_Query()](#db_query) to have this command working.

**Parameters**

- `DatabaseID` - Specifies the database to use.

**Return value**

Returns `False`, then no row is available.

**Remarks**

To access fields within a row, [DB_GetLong()](#db_getlong), [DB_GetFloat()](#db_getfloat), [DB_GetString()](#db_getstring), etc., can be used.

## DB_GetDouble()

```pascal
Function DB_GetDouble(DatabaseID: LongInt; Column: Word): Double;
```

**Description**

Returns the content of the specified database column as a double precision floating-point number. This command is only valid after a successful [DB_FirstRow()](#db_firstrow), [DB_PreviousRow()](#db_previousrow)DatabaseRow() or [DB_NextRow()](#db_nextrow).

**Parameters**

- `DatabaseID` - Specifies the database to use.
- `Column`     - Specifies the column to use. [DB_ColumnIndex()](#db_columnindex) is available to get the index of a named column.

**Return value**

Returns a double precision floating-point value.

**Remarks**

To determine the type of a column, [DB_ColumnType()](#db_columntype) can be used.

> Note: This function can be called only once for each column. Therefore if this value needs to be used more than once, the data has to be stored in a variable, since all subsequent calls will return the wrong value. This is an ODBC limitation.

## DB_GetFloat()

```pascal
Function DB_GetFloat(DatabaseID: LongInt; Column: Word): Single;
```

**Description**

Returns the content of the specified database column as a floating-point number. This command is only valid after a successful [DB_FirstRow()](#db_firstrow), [DB_PreviousRow()](#db_previousrow)DatabaseRow() or [DB_NextRow()](#db_nextrow).

**Parameters**

- `DatabaseID` - Specifies the database to use.
- `Column`     - Specifies the column to use. [DB_ColumnIndex()](#db_columnindex) is available to get the index of a named column.

**Return value**

Returns a single precision floating-point value.

**Remarks**

To determine the type of a column, [DB_ColumnType()](#db_columntype) can be used.

> Note: This function can be called only once for each column. Therefore if this value needs to be used more than once, the data has to be stored in a variable, since all subsequent calls will return the wrong value. This is an ODBC limitation.

## DB_GetLong()

```pascal
Function DB_GetLong(DatabaseID: LongInt; Column: Word): LongInt;
```

**Description**

Returns the content of the specified `DatabaseID` column as an integer number. This command is only valid after a successful [DB_FirstRow()](#db_firstrow), [DB_PreviousRow()](#db_previousrow)DatabaseRow() or [DB_NextRow()](#db_nextrow).

**Parameters**

- `DatabaseID` - Specifies the database to use.
- `Column`     - Specifies the column to use. [DB_ColumnIndex()](#db_columnindex) is available to get the index of a named column.

**Return value**

Returns the content of the column as an integer value.

**Remarks**

To determine the type of a column, [DB_ColumnType()](#db_columntype) can be used.

> Note: This function can be called only once for each column. Therefore if this value needs to be used more than once, the data has to be stored in a variable, since all subsequent calls will return the wrong value. This is an ODBC limitation.

## DB_GetQuad()

```pascal
Function DB_GetQuad(DatabaseID: LongInt; Column: Word): Int64;
```

**Description**

Returns the content of the specified `DatabaseID` column as a quad number. This command is only valid after a successful [DB_FirstRow()](#db_firstrow), [DB_PreviousRow()](#db_previousrow) or [DB_NextRow()](#db_nextrow).

**Parameters**

- `DatabaseID` - Specifies the database to use.
- `Column`     - Specifies the column to use. [DB_ColumnIndex()](#db_columnindex) is available to get the index of a named column.

**Return value**

Returns the content of the column as a quad value.

**Remarks**

To determine the type of a column, [DB_ColumnType()](#db_columntype) can be used.

> Note: This function can be called only once for each column. Therefore if this value needs to be used more than once, the data has to be stored in a variable, since all subsequent calls will return the wrong value. This is an ODBC limitation.

## DB_GetString()

```pascal
Function DB_GetString(DatabaseID: LongInt; Column: Word): PChar;
```

**Description**

Returns the content of the specified `DatabaseID` column as a string. This command is only valid after a successful [DB_FirstRow()](#db_firstrow), [DB_PreviousRow()](#db_previousrow)DatabaseRow() or [DB_NextRow()](#db_nextrow).

**Parameters**

- `DatabaseID` - Specifies the database to use.
- `Column`     - Specifies the column to use. [DB_ColumnIndex()](#db_columnindex) is available to get the index of a named column.

**Return value**

Returns the content of the column as a string.

**Remarks**

To determine the type of a column, [DB_ColumnType()](#db_columntype) can be used.

> Note: This function can be called only once for each column. Therefore if this value needs to be used more than once, the data has to be stored in a variable, since all subsequent calls will return the wrong value. This is an ODBC limitation.

## DB_IsDatabase()

```pascal
Function DB_IsDatabase(DatabaseID: LongInt): Boolean;
```

**Description**

This function evaluates if the given `DatabaseID` number is a valid and correctly-initialized database.

**Parameters**

- `DatabaseID` - Specifies the database to use.

**Return value**

Returns `True` if `DatabaseID` is a valid database connection and `False` otherwise.

**Remarks**

This function is bullet-proof and can be used with any value. If return value is `True` then the object is valid and initialized, otherwise it returns `False`. This is a good way to check that the database is ready to use.

## DB_NextDriver()

```pascal
Function DB_NextDriver(): Boolean;
```

**Description**

Retrieves information about the next available database driver. This function must be called after [DB_ExamineDrivers()](#db_examinedrivers). To get information about the current driver, [DB_DriverName()](#db_drivername) and [DB_DriverDescription()](#db_driverdescription) can be used.

**Return value**

If return value is `False`, no more drivers are available.

**Remarks**

This is an ODBC database specific command.

## DB_NextRow()

```pascal
Function DB_NextRow(DatabaseID: LongInt): Boolean;
```

**Description**

Retrieves information about the next database row in the `DatabaseID`. To access fields within a row, [DB_GetLong()](#db_getlong), [DB_GetFloat()](#db_getfloat), [DB_GetString()](#db_getstring), etc., can be used.

**Parameters**

- `DatabaseID` - Specifies the database to use.

**Return value**

If return value is `False`, then no more rows are available (i.e. reached the end of the table).

## DB_Open()

```pascal
Function DB_Open(DatabaseID: LongInt; DatabaseName, User, Password: WideString; Plugin: TDatabasePluginType): LongInt;
```

**Description**

Opens a new database connection.

**Parameters**

- `DatabaseID`   - Specifies the number by which to refere to the new database. `DB_Any` can be used to auto-generate this number.
- `DatabaseName` - Specifies the name of the database to open.
- `User`         - Specifies the user name for the connection. This can be an empty string if no user is required.
- `Password`     - Specifies the password for the connection. This can be an empty string if no password is required.
- `Plugin`       - This parameter is used to specify the database plugin to use. Possible values are:
    - [DB_Plugin_ODBC](#db_plugin_odbc)       - The database will use ODBC backend ([DB_UseODBC()](#db_useodbc) has to be called first).
    - [DB_Plugin_SQLite](#db_plugin_sqlite)     - The database will use SQLite backend ([DB_UseSQLite()](#db_usesqlite) has to be called first).
    - [DB_Plugin_PostgreSQL](#db_plugin_postgresql) - The database will use PostgreSQL backend ([DB_UsePostgreSQL()](#db_usepostgresql) has to be called first).
    - [DB_Plugin_MySQL](#db_plugin_mysql)      - The database will use MySQL backend ([DB_UseMySQL()](#db_usemysql) has to be called first).

**Return value**

Returns nonzero if the database connection was established successfully and zero if not. Error information can be received with the [DB_Error()](#db_error) command. If `DB_Any` was used for the `DatabaseID` parameter, then the generated connection number is returned.

## DB_PreviousRow()

```pascal
Function DB_PreviousRow(DatabaseID: LongInt): Boolean;
```

**Description**

Retrieves information about the previous database row in the `DatabaseID`. The flag `DB_Cursor_Dynamic` has to be specified to [DB_QueryX()](#db_queryx) to have this command working. To access to fields inside a row, [DB_GetLong()](#db_getlong), [DB_GetFloat()](#db_getfloat), [DB_GetString()](#db_getstring), etc., can be used.

**Parameters**

- `DatabaseID` - Specifies the database to use.

**Return value**

If return value is `False`, then no more rows are available (i.e. reached the start of the table).

**Remarks**

If this function returns `False` despite additional rows being available before the current one, then the ODBC driver does not support data retrieval in a backwards direction. It is not mandatory for an ODBC driver to support this function (unlike [DB_NextRow()](#db_nextrow)). Of course, if this function works, it will work on every computer using the same driver.

## DB_Query()

```pascal
Function DB_Query(DatabaseID: LongInt; Query: WideString): Boolean;
```

**Description**

Executes a SQL query on the given database. Only queries which doesn't change the database records are accepted ("SELECT"-like queries). To perform database modification, use [DB_Update()](#db_update).

**Parameters**

- `DatabaseID` - Specifies the database to use.
- `Query`      - Specifies the query to execute.

**Return value**

Returns `True` if the query was successful or `False` if it failed (due to a SQL error or a badly-formatted query).

**Remarks**

If the query has succeeded then [DB_NextRow()](#db_nextrow) can be used to list returned records (see the example below). In the event of an error, the error text can be retrieved with [DB_Error()](#db_error). It is safe to use [DB_NextRow()](#db_nextrow) even if the request doesn't return any records. To get the number of columns returned by the query, use [DB_Columns()](#db_columns).

Once the query results aren't needed anymore, [DB_FinishQuery()](#db_finishquery) has to be called to release all the query resources.

The query can contain placeholders for bind variables. Such variables must be set before calling the function using [DB_SetString()](#db_setstring), [DB_SetLong()](#db_setlong), etc. After executing the query, the bound variables are cleared and have to be set again for future calls. The syntax for specifying bind variables in SQL is dependent on the database. The example below demonstrate the syntax.

**See also**

[DB_QueryX()](#db_queryx)

**Example**

```pascal
// Get all the records in the 'players' table
If DB_Query(0, 'SELECT * FROM players') Then Begin
  While DB_NextRow(0) Do // Loop for each record
    WriteLn(DB_GetString(0, 0)); // Display the content of the first field

  DB_FinishQuery(0);
End;
```

Bind variables with SQLite, MySQL and ODBC:
```pascal
// SQLite, MySQL and ODBC shares the same syntax for bind variables. It is indicated by the '?' character
DB_SetString(0, 0, 'Major''s Pain');

If DB_Query(0, 'SELECT * FROM players WHERE name=?') Then Begin
  // ...
  DB_FinishQuery(0);
End;
```

Bind variables with PostgreSQL:

```pascal
// PostgreSQL uses another syntax: $1, $2.. into the statement to indicate the undefined parameter
DB_SetString(0, 0, 'Major''s Pain');

If DB_Query(0, 'SELECT * FROM players WHERE name=$1') Then Begin
  // ...
  DB_FinishQuery(0);
End;
```

## DB_QueryX()

```pascal
Function DB_QueryX(DatabaseID: LongInt; Query: WideString; Cursor: TDatabaseCursorType): Boolean;
```

**Description**

Executes a SQL query on the given database. Only queries which doesn't change the database records are accepted ("SELECT"-like queries). To performs database modification, use [DB_Update()](#db_update).

**Parameters**

- `DatabaseID` - Specifies the database to use.
- `Query`      - Specifies the query to execute.
- `Cursor`     - Specifies the database cursor type to use. Possible values are:
    - `DB_Cursor_Static`  - Performs the query to access the result in a sequential manner. It's not possible to rewind with [DB_PreviousRow()](#db_previousrow) or [DB_FirstRow()](#db_firstrow) on some drivers, but it is the faster way to get the data (it's default for the [DB_Query()](#db_query)).
    - `DB_Cursor_Dynamic` - Performs the query to access the result in a random manner using [DB_PreviousRow()](#db_previousrow) or [DB_FirstRow()](#db_firstrow). It can be slower, or even unsupported on some drivers.

**Return value**

Returns `True` if the query was successful or `False` if it failed (due to a SQL error or a badly-formatted query).

**Remarks**

See [DB_Query()](#db_query) for more information.

## DB_SetDouble()

```pascal
Procedure DB_SetDouble(DatabaseID: LongInt; StatementIndex: Word; Value: Double);
```

**Description**

Set a double value as a bind variable for the next call to [DB_Query()](#db_query) or [DB_Update()](#db_update).

**Parameters**

- `DatabaseID`     - Specifies the database to use.
- `StatementIndex` - Specifies the index of the bind variable within the statement. The first variable has index `0`.
- `Value`          - Specifies the value to use for the bind variable.

**Remarks**

Bind variables make constructing statements with variable data easier, because there is no need to add the data into the string. The statement string can contain the placeholders and the data is bound before executing the statement. This method also avoids vulnerabilities due to possible SQL injection which can be done if data (such as strings) is directly inserted in the statement text. Since the statement only contains the placeholder, there is no danger.

See [DB_Query()](#db_query) and [DB_Update()](#db_update) for examples how to specify bind variables in an SQL statement.

## DB_SetFloat()

```pascal
Procedure DB_SetFloat(DatabaseID: LongInt; StatementIndex: Word; Value: Single);
```

**Description**

Set a float value as a bind variable for the next call to [DB_Query()](#db_query) or [DB_Update()](#db_update).

**Parameters**

- `DatabaseID`     - Specifies the database to use.
- `StatementIndex` - Specifies the index of the bind variable within the statement. The first variable has index `0`.
- `Value`          - Specifies the value to use for the bind variable.

**Remarks**

Bind variables make constructing statements with variable data easier, because there is no need to add the data into the string. The statement string can contain the placeholders and the data is bound before executing the statement. This method also avoids vulnerabilities due to possible SQL injection which can be done if data (such as strings) is directly inserted in the statement text. Since the statement only contains the placeholder, there is no danger.

See [DB_Query()](#db_query) and [DB_Update()](#db_update) for examples how to specify bind variables in an SQL statement.

## DB_SetLong()

```pascal
Procedure DB_SetLong(DatabaseID: LongInt; StatementIndex: Word; Value: LongInt);
```

**Description**

Set a long value as a bind variable for the next call to [DB_Query()](#db_query) or [DB_Update()](#db_update).

**Parameters**

- `DatabaseID`     - Specifies the database to use.
- `StatementIndex` - Specifies the index of the bind variable within the statement. The first variable has index `0`.
- `Value`          - Specifies the value to use for the bind variable.

**Remarks**

Bind variables make constructing statements with variable data easier, because there is no need to add the data into the string. The statement string can contain the placeholders and the data is bound before executing the statement. This method also avoids vulnerabilities due to possible SQL injection which can be done if data (such as strings) is directly inserted in the statement text. Since the statement only contains the placeholder, there is no danger.

See [DB_Query()](#db_query) and [DB_Update()](#db_update) for examples how to specify bind variables in an SQL statement.

## DB_SetNull()

```pascal
Procedure DB_SetNull(DatabaseID: LongInt; StatementIndex: Word);
```

**Description**

Set a bind variable to a `NULL` value for the next call to [DB_Query()](#db_query) or [DB_Update()](#db_update).

**Parameters**

- `DatabaseID`     - Specifies the database to use.
- `StatementIndex` - Specifies the index of the bind variable within the statement. The first variable has index `0`.

**Remarks**

Bind variables make constructing statements with variable data easier, because there is no need to add the data into the string. The statement string can contain the placeholders and the data is bound before executing the statement. This method also avoids vulnerabilities due to possible SQL injection which can be done if data (such as strings) is directly inserted in the statement text. Since the statement only contains the placeholder, there is no danger.

See [DB_Query()](#db_query) and [DB_Update()](#db_update) for examples how to specify bind variables in an SQL statement.

## DB_SetQuad()

```pascal
Procedure DB_SetQuad(DatabaseID: LongInt; StatementIndex: Word; Value: Int64);
```

**Description**

Set a quad value as a bind variable for the next call to [DB_Query()](#db_query) or [DB_Update()](#db_update).

**Parameters**

- `DatabaseID`     - Specifies the database to use.
- `StatementIndex` - Specifies the index of the bind variable within the statement. The first variable has index `0`.
- `Value`          - Specifies the value to use for the bind variable.

**Remarks**

Bind variables make constructing statements with variable data easier, because there is no need to add the data into the string. The statement string can contain the placeholders and the data is bound before executing the statement. This method also avoids vulnerabilities due to possible SQL injection which can be done if data (such as strings) is directly inserted in the statement text. Since the statement only contains the placeholder, there is no danger.

See [DB_Query()](#db_query) and [DB_Update()](#db_update) for examples how to specify bind variables in an SQL statement.

## DB_SetString()

```pascal
Procedure DB_SetString(DatabaseID: LongInt; StatementIndex: Word; Value: WideString);
```

**Description**

Set a string value as a bind variable for the next call to [DB_Query()](#db_query) or [DB_Update()](#db_update).

**Parameters**

- `DatabaseID`     - Specifies the database to use.
- `StatementIndex` - Specifies the index of the bind variable within the statement. The first variable has index `0`.
- `Value`          - Specifies the value to use for the bind variable.

**Remarks**

Bind variables make constructing statements with variable data easier, because there is no need to add the data into the string. The statement string can contain the placeholders and the data is bound before executing the statement. This method also avoids vulnerabilities due to possible SQL injection which can be done if data (such as strings) is directly inserted in the statement text. Since the statement only contains the placeholder, there is no danger.

See [DB_Query()](#db_query) and [DB_Update()](#db_update) for examples how to specify bind variables in an SQL statement.

## DB_Update()

```pascal
Function DB_Update(DatabaseID: LongInt; Query: WideString): Boolean;
```

**Description**

Executes a modification query on the given database. This command doesn't return any record. To perform a "SELECT"-like query, use [DB_Query()](#db_query).

**Parameters**

- `DatabaseID` - Specifies the database to use.
- `Query`      - Specifies the query to execute.

**Return value**

Returns `True` if the query was successful or `False` if it failed (due to a SQL error or a badly-formatted query).

**Remarks**

This function is similar to [DB_Query()](#db_query) but is independent from the [DB_NextRow()](#db_nextrow) function. Therefore it's not possible to do a "SELECT"-like request with this function. This function is useful for updating records in the database. In the event of an error, the error text can be retrieved with [DB_Error()](#db_error).

The update request can contain placeholders for bind variables. Such variables must be set before calling the function using [DB_SetString()](#db_setstring), [DB_SetLong()](#db_setlong), etc. After executing the update, the bound variables are cleared and have to be set again for future calls. The syntax for specifying bind variables in SQL is dependent on the database. The example below demonstrate the syntax.

**Example**

```pascal
If Not DB_Update(0, 'UPDATE players SET status = 1 WHERE id > 10') Then
  WriteLn('Update failed: ' + DB_Error);
```

Bind variables with SQLite, MySQL and ODBC:

```pascal
// SQLite, MySQL and ODBC shares the same syntax for bind variables. It is indicated by the '?' character
DB_SetLong(0, 0, 1);
DB_SetLong(0, 1, 10);
DB_Update(0, 'UPDATE players SET status = ? WHERE id > ?');
```

Bind variables with PostgreSQL:

```pascal
// PostgreSQL uses another syntax: $1, $2.. into the statement to indicate the undefined parameter
DB_SetLong(0, 0, 1);
DB_SetLong(0, 1, 10);
DB_Update(0, 'UPDATE players SET status = $1 WHERE id > $2');
```

## DB_UseMySQL()

```pascal
Procedure DB_UseMySQL(LibraryPath: WideString);
```

**Description**

Initialize the MySQL/MariaDB database environment for future use.

**Parameters**

- `LibraryPath` - File path of the dynamic library to use. As most Linux distribution ship with packaged `libmysql.so`, it can be set to the correct path of the named library, so the `libmaria.so` doesn't have to be bundled with the script. If this parameter is not specified (by passing an empty string as a parameter value), `libmariadb.dll` (Windows) or `libmariadb.so` (Linux) bundled and placed near to `libdb.dll` or `libdb.so` will be used.

**Example**

```pascal
DB_UseMySQL('');

// You should have a server running on localhost
If DB_Open(0, 'host=localhost port=3306 dbname=test', 'mysql', 'mysql', DB_Plugin_MySQL) Then
  WriteLn('Connected to MySQL')
Else
  WriteLn('Connection failed: ' + DB_Error);
```

## DB_UseODBC()

```pascal
Function DB_UseODBC(): Boolean;
```

**Description**

Initialize the ODBC database environment for future use. It attempts to load the ODBC driver and allocate the required resources.

**Return value**

If return value is `False`, then the ODBC driver is not available or is too old (ODBC 3.0 or higher is needed) and database functions should not be used.

**Remarks**

It is possible to obtain a list of available drivers by calling the function [DB_ExamineDrivers()](#db_examinedrivers).

**Example**

```pascal
If DB_UseODBC Then
  If DB_Open(0, 'MySQL-ODBC', 'mysql', 'mysql', DB_Plugin_ODBC) Then
    WriteLn('Connected to MySQL via ODBC')
  Else
    WriteLn('Connection failed: ' + DB_Error)
Else
  WriteLn('Failed to initialize ODBC: ' + DB_Error);
```

## DB_UsePostgreSQL()

```pascal
Procedure DB_UsePostgreSQL();
```

**Description**

Initialize the PostgreSQL database environment for future use.

**Example**

```pascal
DB_UsePostgreSQL;

// You should have a server running on localhost
If DB_Open(0, 'host=localhost port=5432', 'postgres', 'postgres', DB_Plugin_PostgreSQL) Then
  WriteLn('Connected to PostgreSQL')
Else
  WriteLn('Connection failed: ' + DB_Error);
```

## DB_UseSQLite()

```pascal
Procedure DB_UseSQLite();
```

**Description**

Initialize the SQLite database environment for future use.

**Example**

```pascal
Var
  FileStream: TFileStream;
  FilePath: String;
Begin
  FilePath := 'test.db';

  If File.CheckAccess(FilePath) Then
    If File.Exists(FilePath) Then Begin
      WriteLn('File was found: ' + FilePath)
    End Else Begin
      WriteLn('File was not found: ' + FilePath);
      Try
        FileStream := File.CreateFileStream;
        FileStream.SaveToFile(FilePath);
        FileStream.Free;
        WriteLn('File was created: ' + FilePath);
      Except
        WriteLn('Exception: ' + ExceptionParam);
        Exit;
      End;
    End
  Else Begin
    WriteLn('Access denied: ' + FilePath);
    Exit;
  End;

  DB_UseSQLite;

  If DB_Open(0, FilePath, '', '', DB_Plugin_SQLite) Then
    WriteLn('Connected to SQLite')
  Else
    WriteLn('Connection failed: ' + DB_Error);
  End;
End;
```

## DB_GetVersion()

```pascal
Function DB_GetVersion(): Word;
```

**Description**

Returns the version number of the `libdb` library.

**Example**

```pascal
WriteLn('You are using the "libdb v' + FormatFloat('#0.0', 0.1 * DB_GetVersion) + '" library.');
```
