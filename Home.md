Welcome to the address-book-data wiki!

This project is a jpa main project with entity classes from tables in database. If database does not exists you can create the database by run the maven profile 'create-empty-db' in the init project. This profile executes the java class InitializeDatabase that provides this functionality and creates an empty database.

If you clone the first time this project and want to run the tests you have to run as first the maven profile 'create-empty-db'. You can overwrite the database or create a new database schema with the the maven profile 'create-db'.

Note: if you run the maven profile 'create-db' and the database does not exists than the build fails.
