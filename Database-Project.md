Welcome to the CS3876232020 wiki!

Our SQL Project uses 4 classes to work: `Connection.java`,  `DirectAccess.java`, `TableHelper.java`, and  `SqlAcid.java`.

The `Connection` Class is in charge of taking in a user input(database name, username, password, and driver) connecting to a Server, and how the state of what the user has sent should be handled (should we auto-commit after each transaction or not? How should each statement be handled? etc.). It encapsulates a good chunk of Java's connection class methods to suit our needs. It also handles ending a connection once everything is over.

The `DirectAccess` Class is in charge of handling the creation of statements and handling the SQL Query and results. For now, it only handles update type SQL queries but can be expanded to handle Results Sets and have specific types of queries.

The `TableHelper` Class is in charge of handling the initial setup every time the program is done. It ensures that we can demonstrate what's happening in SqlAcid.java's Main Method without issue. It also handles printing our table to the Terminal as a visual of what's going on with our tables at any current moment.

The `SqlAcid` Class shows the three classes working together to show an ACID database. We initialize our Connection object and start a connection using our inputted credentials. Then we create a Direct Access Object to handle the creation of a statement object (passed from the connection object). This private statement object is how it handles our SQL queries. We ensure to set Auto-commit to false and setTransaction Isolation to `SERLIZABLE` since we want to set when and where we commit what we've done.

Before we get to the crux of this project, we ensure to show what the table looks like thanks to `TableHelper.java`'s printTable method. With that handled, we deleted "d1" from the tables Depot and Stock. Due to the foreign key constraint, we ensured that we deleted from Stock first and then from depot. If this query is valid, we print the state of the table, commit our changes and close out any loose ends.
If something were to go wrong, we've capsulated everything in a `try-catch-finally` block. The `catch` block ensures that we rollback in the event of an error to maintain the database previous state.