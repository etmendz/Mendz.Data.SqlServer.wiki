# SqlServerDbDataContext
Provides the database context for an SQL Server database.
## Constructors
Name | Description
---- | -----------
SqlServerDbDataContext() | Initializes an SqlServerDbDataContext.
## Properties
None.
## Inherited Properties
Name | Description
---- | -----------
IDbConnection Context | Gets the context instance.
IDbTransaction Transaction | Gets the transaction.
## Methods
Name | Description
---- | -----------
CreateContextAsync() | Creates a context asynchronously.
CreateContextAsync(CancellationToken) | Creates a context asynchronously with a cancellation token.
## Inherited Methods
Name | Description
---- | -----------
CreateContext() | Creates a context instance.
BeginTransaction((IsolationLevel) | Begins a transaction. Default is IsolationLevel.ReadCommitted.
EndTransaction(EndTransactionMode) | Ends a transaction. Default is EndTransactionMode.Commit.
Dispose() | Disposes the SqlServerDbDataContext instance.