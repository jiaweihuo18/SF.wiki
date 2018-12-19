1. Create an aspenetcore library project
2. Set the project to be the start up project
3. Need to modify project file to specify run time package reference
4. Install EntityFrameworkCore.Design, EntityFrameworkCore.SqlSever and EntityFrameworkCore.Tools
5. Open package manager console and run ```Scaffold-DbContext "Server=.\SQLEXPRESS;Database=ADCDBContext;Trusted_Connection=True;" Microsoft.EntityFrameworkCore.SqlServer -OutputDir Models -V``` but of course change connection string and database
6. It generates all the models on in the Models folder and you could rename DBContext to whatever you need
7. Run ```dotnet ef migrations add InitialCreate```  to generate initial migrations
8. Enable migration upon deployment
9. Use ```dotnet ef migrations add MigrationName``` to add a new migration
 
Reference:
https://github.com/dotnet/cli/issues/8735
https://docs.microsoft.com/en-us/ef/core/get-started/aspnetcore/existing-db
https://docs.microsoft.com/en-us/ef/core/miscellaneous/cli/dotnet#dotnet-ef-dbcontext-scaffold
https://docs.microsoft.com/en-us/ef/core/miscellaneous/cli/powershell#scaffold-dbcontext
https://docs.microsoft.com/en-us/aspnet/core/data/ef-mvc/migrations?view=aspnetcore-2.0#introduction-to-migrations
https://docs.microsoft.com/en-us/ef/ef6/modeling/code-first/data-annotations
https://blog.rsuter.com/automatically-migrate-your-entity-framework-core-managed-database-on-asp-net-core-application-start/
http://thedatafarm.com/data-access/the-secret-to-running-ef-core-2-0-migrations-from-a-net-core-or-net-standard-class-library/
https://stackoverflow.com/questions/22708519/ef-migration-shows-empty-up-down-methods
https://stackoverflow.com/questions/37780136/asp-core-migrate-ef-core-sql-db-on-startup
https://blog.rsuter.com/automatically-migrate-your-entity-framework-core-managed-database-on-asp-net-core-application-start/
https://www.learnentityframeworkcore.com/walkthroughs/aspnetcore-application
 
https://exceptionnotfound.net/using-entity-framework-dbcontext-with-dependency-injection/