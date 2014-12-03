## conn

### event: 'error'(err)
Emit when the connection gets an error.  
`err` error infomation

### event: 'end'()
Emit when the connection is closed.

### conn#connect()

Connect to the mysql server.

### conn#table(name)

Connect to the mysql server.
Select a table and return a query obj to chain.  
`name` table name

### conn#transaction(querys)
Auto transaction procedure.  
`querys` query string list

### conn#close()
Close the connection.

### conn#query(sql)
Query a sql.  
`sql` sql string

### conn#begin()
Begin transaction.

### conn#commit()
Commit transaction.

### conn#rollback()
Rollback transaction.
