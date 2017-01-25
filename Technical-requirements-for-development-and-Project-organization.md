## Technical requirements

***Wilson*** is [ASP.Net Core](https://docs.microsoft.com/en-us/aspnet/core/) project.

Minimum system requirements:
 
* Visual Studio 2015 With Update 3 [Download](https://www.visualstudio.com/downloads/) or higher.
* .NET Core tools preview for Visual Studio [Download](https://www.microsoft.com/net/core#windowsvs2015).
* SQL Server 2014 Express [Download](https://www.microsoft.com/en-US/download/details.aspx?id=42299) or higher.


## Project organization

The main project directory is **Wilson**. Inside the main directory will be created second directory **Tests** where will be placed all the test projects.

Each project is created in new sub-directory of the main directory.


### Wilson.Core

This is a .Net Core library project and contains all the Entities. It contains sub-directory for each module where the entities are placed.


### Wilson.Data 

.Net Core Console application project. Here are placed all the data related to the database.


### Wilson.Repositories

.Net Core library project for the repositories. This project will mirror the Wilson.Core organization.


### Wilson.Web

This is a ASP.Net Core MVC project.