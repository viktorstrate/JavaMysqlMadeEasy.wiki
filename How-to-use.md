# Connecting to a database
To connect to a Mysql database, make an instance of the class Mysql, like so.
```java
Mysql mysql = new Mysql("[HOST]", "[USERNAME]", "[PASSWORD]");
```
- Replace [HOST] with the hostname of the database fx. "localhost" or "example.com".
- Replace [USERNAME] with your username of the database, it's often "root".
- Replace [PASSWORD] with the password, if you have one else use a blank string.

*You can also connect later*
```java
Mysql mysql = new Mysql();
mysql.connect("[HOST]", "[USERNAME]", "[PASSWORD]");
```

# Execute queries
To execute a query, type.
```java
mysql.query("[QUERY]");
```
- Replace [QUERY] with the query, for some common query examples see the example file [here](https://github.com/viktorstrate/JavaMysqlMadeEasy/blob/master/src/test/java/Example.java])

if you select somthing from the database it will return a ResultSet, to save that information and use it type.
```java
ResultSet result = mysql.query("[QUERY]");
```
See more about ResultSet's [here](http://docs.oracle.com/javase/6/docs/api/java/sql/ResultSet.html),
or look at the example file for an example on how to get information [here](https://github.com/viktorstrate/JavaMysqlMadeEasy/blob/master/src/test/java/Example.java]).

# Clean up
When you are done with the mysql database run this to free up memory.
```java
mysql.close();
```


