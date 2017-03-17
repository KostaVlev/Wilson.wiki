The ***Projects*** module keeps organized all the company projects. To each ***Project*** is assigned ***Employee*** who is Project manager and is responsible for all the ***Project*** activities. The Project manager also is approving ***Bills*** which are created for the completed work on the ***Project***. After the ***Bill*** is approved then it is send to the customer for acceptance. Once the ***Bill*** is accepted form the customer, all the materials and services sold the customer are stored in the project ***Storehouse*** and for the accepted ***Bill*** can be created Invoice (_For Invoice creating see [Accounting module](https://github.com/KostaVlev/Wilson/wiki/Accounting)_).

## Most significant Project objects 

### Project

_***Project*** characteristics:_ 
* **Name** - The project name. 
* **Start Date** - When the projects starts.
* **Start End** - When the projects is expected to end.
* **Start Actual End Date** - When the projects actually was finished.
* **Guarantee Period In Months** - When the projects guarantee period in months. The counting starts after the Actual end date.
* **In Progress** - Is the project in progress.
* **Manager** - The employee who is Project manager.
* **Storehouse** - The project storehouse.
* **Bills** - The project Bills.

### Bill

_***Bill*** characteristics:_ 
* **Date** - When the bill is created. 
* **Amount** - The bill amount.
* **Html Content** - The bill as Html.
* **Is Approved** - Is the bill approved by the Project manager.
* **Is Accepted** - is the bill accepted by the customer.
* **Project** - The related project.
* **Storehouse Items** - The items _(materials or services)_ that are used in the work process on the project.


***


_See also:_

[Accounting module](https://github.com/KostaVlev/Wilson/wiki/Accounting)



***

[Return to Home](https://github.com/KostaVlev/Wilson/wiki)