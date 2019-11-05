> var provider = services.AddDbContext<SomeContext>(…);
> var context = provider.GetRequiredService<SomeContext>();
> context.GetService<Microsoft.EntityFrameworkCore.Migrations.IMigrator>();
> IF NOT EXISTS(SELECT * FROM [__EFMigrationsHistory] WHERE [MigrationId] = N'20200101000911_DemoMigration')
> BEGIN
>     CREATE PROCEDURE [dbo].[SomeStoredProcedure] -- Note: there is no GO, but CREATE PROCEDURE requires GO (batch call)
>     AS
>     BEGIN
>     	-- ToDo: something
>     END
> END;

Fix: 
* https://github.com/aspnet/EntityFrameworkCore/issues/10726
* https://stackoverflow.com/questions/16729520/incorrect-syntax-near-the-keyword-procedure (apply EXEC ('') instead of GO)

Similar Questions / Solutions:
	• https://github.com/aspnet/EntityFrameworkCore/issues/10726
		○ https://github.com/aspnet/EntityFrameworkCore/issues/12911#issuecomment-416699916
	• https://stackoverflow.com/questions/16729520/incorrect-syntax-near-the-keyword-procedure
	• https://devblogs.microsoft.com/dotnet/announcing-ef-core-3-0-and-ef-6-3-general-availability/
		○ How to get EF Core 3.0

NuGet update:
	• Package Microsoft.EntityFrameworkCore.SqlServer 3.0.0 is not compatible with netstandard2.0 (.NETStandard,Version=v2.0)
	• https://stackoverflow.com/questions/45703733/package-microsoft-entityframeworkcore-sqlserver-is-incompatible-with-all-fra