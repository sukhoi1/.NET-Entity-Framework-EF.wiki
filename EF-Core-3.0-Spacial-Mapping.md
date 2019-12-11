https://docs.microsoft.com/en-us/ef/core/modeling/spatial

> optionsBuilder.UseSqlServer(
>     @"Data Source=(localdb)\MSSQLLocalDB;Initial Catalog=WideWorldImporters",
>     x => x.UseNetTopologySuite());