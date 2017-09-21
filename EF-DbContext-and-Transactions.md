### 

### Logging queries to ensure:
* https://stackoverflow.com/questions/23804783/log-queries-executed-by-entity-framework-dbcontext

`using (var context = new BlogContext())`
`{`
    `context.Database.Log = Console.Write;`

    `// Your code here...`
`}`

### Example of bad article on that topic
https://coderwall.com/p/jnniww/why-you-shouldn-t-use-entity-framework-with-transactions