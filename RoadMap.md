# Blazor Boilerplate Project Roadmap

Blazor Boilerplate has a decent start but we have several features that could use additional collaborator support to tackle. Below is the initial list. As more collaborator's join please make suggestions on the [Gitter community](https://gitter.im/blazorboilerplate/community)

### Project | Assigned Contributor
* Review Logging and Test on local & published | n/a
* Add Local Storage for User Profile & Theme options | n/a
* Create Wiki for Deployment both IIS and Azure | n/a
* Simple CRUD for Customers -> Orders or or Blog | n/a
* Unit, Integration and Automatized Tests | n/a
* Simple Chat using SignalR - maybe this repo can be a resource: https://github.com/conficient/BlazorChatSample | n/a

### Development branch
#### Breeze
[Breeze](http://breeze.github.io/) integration completed with ToDo example.

With Breeze the API design takes less code and makes easy some complex update.

In this project the [Breeze Controller](http://breeze.github.io/doc-net/webapi-controller-core.html) is [ApplicationController](https://github.com/enkodellc/blazorboilerplate/blob/development/src/Server/BlazorBoilerplate.Server/Controllers/ApplicationController.cs). The [EFPersistenceManager](http://breeze.github.io/doc-net/ef-efpersistencemanager-core.html) is [ApplicationPersistenceManager](https://github.com/enkodellc/blazorboilerplate/blob/development/src/Server/BlazorBoilerplate.Storage/ApplicationPersistenceManager.cs) and the [Breeze.Sharp Entities](http://breeze.github.io/doc-cs/entities-and-complexobjects.html) (i.e. the Dto) are in [BlazorBoilerplate.Shared.Dto.Db](https://github.com/enkodellc/blazorboilerplate/tree/development/src/Shared/BlazorBoilerplate.Shared/Dto/Db).

The [breeze.sharp library](https://github.com/Breeze/breeze.sharp) is rarely updated, so to make BlazorBoilerplate working with Breeze I used my [fork](https://github.com/GioviQ/breeze.sharp). You can find the package in folder [nupkg](https://github.com/enkodellc/blazorboilerplate/tree/development/nupkg) and [nuget.config](https://github.com/enkodellc/blazorboilerplate/blob/development/src/nuget.config) tells Visual Studio to use this folder as a package source.
 






