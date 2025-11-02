Tems will adhere to "Modular monolith" principles and it has the following folder structure:

```
- Host
   - Program.cs
- Common
- Modules
   - Module1
       - Example1.API
       - Example1.Contract
       - Example1.Application
       - Example1.Infrastructure
```

### Host
Host acts like a "shell" for the modular monolith. Host is where application is created and builded (using WebApplicationBuilder). Also, Host is responsible for registering module services via DI, together with module-specific endpoints, defined in Module1.API.

This is where the application is created and lanched. 

### Common
Class library for storing reusable pieces of code, such as enums, extension methods and other common code and classes that will be shared within the project.

### Modules
This is a solution & physical folder, containing modules.

### Example1
An example module that can be kept for now in git to have a reference when we'll be creating new modules.

### Example1.API
The actual API layer of the module. It conains endpoint definitions using FastEndpoints library and is responsible for dependency injection across the application.

### Example1.Contracts
Contracts is used to store contracts exposed to other modules. E.g.: other modules will be able to call Example module only via referencing Example.Contract project. Modules can not reference other layer of any other module, such as API, Infrastructure or Application. Only Contract layer can be referenced by other modules for inter-module communication.

### Example1.Application
This is where the actual business logic resides. It contains services implementations, and also defines interfaces for data access & calling third party apis which are implemented by the infrastructure layer.

### Example1.Infrastructure
This layer is responsible for implementing infrastructure-related interfaces defined by the Application layer and its main responsibility is to handle the communication to external systems, such as 3rd party API's, database, file-system, cloud resources etc. 

