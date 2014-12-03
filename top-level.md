## top-level

### top-level#config(options)

Config aa-mysql, it will be the default configuration of subsequent connections.  
`options` supports the following properties:  
* `host` mysql server url `default: localhost`
* `port` listening port of mysql server `default: 3306`
* `user` user of mysql server `default: root`
* `pass` password of mysql server `default: empty`
* `prefix` prefix string of table `default: empty`
* `db` default database to operate `default: empty`
* `connLimit` maximum connections of connection pool `default: 20`
* `deadTime` a connection will be killed if it have no any action in deadTime `default: 30(seconds)`

### top-level#create()

Create a new connection.  
`@return` [conn](https://github.com/amoa400/aa-mysql/wiki/conn)

### top-level#createPool()

Create a new connection pool.  
`@return` [pool](https://github.com/amoa400/aa-mysql/wiki/pool)