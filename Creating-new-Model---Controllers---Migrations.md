### Database Migrations
To create a migration: (https://nbarbettini.gitbooks.io/little-asp-net-core-book/content/chapters/use-a-database/create-migration.html)

1.  Make sure you have installed from the command line execute: **dotnet tool install --global dotnet-ef --version 3.0.0-preview7.19362.6**
2.  Create the new Fields in your BlazorBoilerplate.Shared Models or add a new Controller / Model
3.  From the command line (Path set to BlazorBoilerplate.Server) execute: **dotnet ef migrations add NAME_FOR_MIGRATION**
4.  That should create a new Migration for your new table(s) / field(s).

### Models (In Progress)
- ApiLogItem