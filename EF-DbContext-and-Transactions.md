### MSDN is also not clear
https://msdn.microsoft.com/en-us/library/dn456843(v=vs.113).aspx

> In all versions of Entity Framework, whenever you execute SaveChanges() to insert, update or delete on the database the framework will wrap that operation in a transaction. This transaction lasts only long enough to execute the operation and then completes. When you execute another such operation a new transaction is started.

* Will two updates in the same dbContext be executed within the same transaction?

### Logging queries to ensure:
* https://stackoverflow.com/questions/23804783/log-queries-executed-by-entity-framework-dbcontext

`	using (var context = new BlogContext())
	{
		context.Database.Log = Console.Write;
		// Your code here...
	}`

### Example of bad article on that topic
https://coderwall.com/p/jnniww/why-you-shouldn-t-use-entity-framework-with-transactions