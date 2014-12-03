## pool

### pool#get()

Get an available connection.

### pool#release(conn)

Release a connection to pool.  
`conn` connection

### pool#table(name)
Select a table and return a query obj to chain.  
`name` table name

### pool#query(sql)
Query a sql.  
`sql` sql string
