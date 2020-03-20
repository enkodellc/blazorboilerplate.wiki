### Database Migrations
To create a migration: (https://nbarbettini.gitbooks.io/little-asp-net-core-book/content/chapters/use-a-database/create-migration.html)

1.  Make sure you have installed from the command line execute: **dotnet tool install --global dotnet-ef --version 3.1.2** or to update **dotnet tool update --global dotnet-ef**
2.  Create the new Fields in your BlazorBoilerplate.Shared DataModels or add a new Controller / Model
3.  From the command line (Path set to BlazorBoilerplate.Storage) execute: **dotnet ef migrations add NAME_FOR_MIGRATION --context ApplicationDbContext**
4.  That should create a new Migration for your new table(s) / field(s).

### Misc Help
  `dotnet ef dbcontext list`

  `dotnet ef migrations add InitialCreate --context BlazorBoilerplate.Storage.ApplicationDbContext -o Migrations\ApplicationDb --verbose`

  `dotnet ef migrations add InitialApplicationDbMigration --context BlazorBoilerplate.Storage.ApplicationDbContext -o Migrations\ApplicationDb`  

  `dotnet ef migrations add InitialConfigurationDbMigration --context ConfigurationDbContext -o Migrations\ConfigurationDb`  

  `dotnet ef migrations add PersistedGrantDbContext --context PersistedGrantDbContext -o Migrations\PersistedGrantDb`  




### Models (In Progress)
- ApiLogItem