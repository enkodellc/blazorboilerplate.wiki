This is an idiots guide to adding Entity Framework Models to your project.
1. Create your Model in the Project / Folder - BlazorBoilerplate.Infrastructure.Storage DataModels
2. Powershell -> `cd Server\BlazorBoilerplate.Storage`
3. Update BlazorBoilerplate.Storage ApplicationDbContext to have the DbSet for the new Tables if added
4. Build Solution
5. Execute `dotnet ef --startup-project ../BlazorBoilerplate.Server/ migrations add MIGRATION_NAME -c ApplicationDbContext --verbose --no-build --configuration Debug -o "Migrations/ApplicationDb`  - Replace MIGRATION_NAME 
Step 6 -> Review BlazorBoilerplate.Storage Migrations/ApplicationDb for the new migration

More details are found in Utils/Scripts/ef-migrations.cmd