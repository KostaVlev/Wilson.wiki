## Technical requirements

***Wilson*** is [ASP.Net Core 1.1.1](https://docs.microsoft.com/en-us/aspnet/core/) project.

Minimum system requirements:
 
* Visual Studio 2017 [Download](https://www.visualstudio.com/vs/whatsnew/) or higher.
* SQL Server 2014 Express [Download](https://www.microsoft.com/en-US/download/details.aspx?id=42299) or higher.


## Project organization

The main project directory is **Wilson**. Inside the main directory will be created second directory **Tests** where will be placed all the test projects.

Each project is created in new sub-directory of the main directory.

### Accounting
#### Wilson.Accounting.Core

This is a .Net Core library project and contains all the Entities.

#### Wilson.Accounting.Data 

.Net Core library project. Here is placed all the data related to the database creating and access.

### Company
#### Wilson.Companies.Core

This is a .Net Core library project and contains all the Entities.

#### Wilson.Companies.Data 

.Net Core library project. Here is placed all the data related to the database creating and access.

### Projects
#### Wilson.Projects.Core

This is a .Net Core library project and contains all the Entities.

#### Wilson.Projects.Data 

.Net Core library project. Here is placed all the data related to the database creating and access.

### Scheduler
#### Wilson.Schedulers.Core

This is a .Net Core library project and contains all the Entities.

#### Wilson.Schedulers.Data 

.Net Core library project. Here is placed all the data related to the database creating and access.

### Inventory
#### Wilson.Inventories.Core

This is a .Net Core library project and contains all the Entities.

#### Wilson.Inventories.Data 

.Net Core library project. Here is placed all the data related to the database creating and access.

### Web
#### Wilson.Web

This is a ASP.Net Core MVC project.