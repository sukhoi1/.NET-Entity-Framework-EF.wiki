Source: https://stackoverflow.com/questions/17169020/debug-code-first-entity-framework-migration-codes

// Startup.cs
>             if (System.Diagnostics.Debugger.IsAttached == false)
>             {
>                 System.Diagnostics.Debugger.Launch();
>             }


// Migration Class
>             if (System.Diagnostics.Debugger.IsAttached)
>             {
>                 System.Diagnostics.Debugger.Break();
>             }