Welcome to the address-book-data wiki!

This project is a jpa main project with entity classes from tables in database. If database does not exists you can create the database by run the maven profile 'create-empty-db' in the init project. This profile executes the java class InitializeDatabase that provides this functionality and creates an empty database.

If you clone the first time this project and want to run the tests you have to run as first the maven profile 'create-empty-db'. You can overwrite the database or create a new database schema with the the maven profile 'create-db'.

Note: if you run the maven profile 'create-db' and the database does not exists than the build fails.

If the build fails with the following exception:
```
[INFO] --- exec-maven-plugin:1.5.0:java (default) @ user-management-init ---
[WARNING] 
java.lang.reflect.InvocationTargetException
	at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
	at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:62)
	at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
	at java.lang.reflect.Method.invoke(Method.java:498)
	at org.codehaus.mojo.exec.ExecJavaMojo$1.run(ExecJavaMojo.java:294)
	at java.lang.Thread.run(Thread.java:745)
Caused by: org.postgresql.util.PSQLException: ERROR: database "usermanagement" is being accessed by other users
  Detail: There is 1 other session using the database.
	at org.postgresql.core.v3.QueryExecutorImpl.receiveErrorResponse(QueryExecutorImpl.java:2458)
	at org.postgresql.core.v3.QueryExecutorImpl.processResults(QueryExecutorImpl.java:2158)
	at org.postgresql.core.v3.QueryExecutorImpl.execute(QueryExecutorImpl.java:291)
	at org.postgresql.jdbc.PgStatement.executeInternal(PgStatement.java:432)
	at org.postgresql.jdbc.PgStatement.execute(PgStatement.java:358)
	at org.postgresql.jdbc.PgStatement.executeWithFlags(PgStatement.java:305)
	at org.postgresql.jdbc.PgStatement.executeCachedSql(PgStatement.java:291)
	at org.postgresql.jdbc.PgStatement.executeWithFlags(PgStatement.java:269)
	at org.postgresql.jdbc.PgStatement.executeUpdate(PgStatement.java:249)
	at de.alpharogroup.jdbc.ConnectionsExtensions.dropPostgreSQLDatabase(ConnectionsExtensions.java:105)
	at de.alpharogroup.db.init.AbstractDatabaseInitialization.deleteAndCreateEmptyDatabaseWithoutTables(AbstractDatabaseInitialization.java:263)
	at de.alpharogroup.db.init.AbstractDatabaseInitialization.initializeDatabase(AbstractDatabaseInitialization.java:385)
	at de.alpharogroup.db.init.InitializeDatabase.main(InitializeDatabase.java:34)
	... 6 more
```
That means that an other user is connected to the database. Solution is to disconnect all users from the database.