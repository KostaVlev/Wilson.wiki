In the **Storehouse** are stored **Resources** which wait to be redirected to **Project** or they are returned from a **Project**. The **Project Storehouse** is a **Storehouse** where are all the **Resources** used for a **Project** to be completed. **Resource** can be material, service or any expense that is made for the **Project**. **Project Storehouse** also keep track of all the billed to the customer **Resources**.

_**Storehouse** characteristics:_
* **Name**
* **Resources** - Collection of _**Resources**_ used in the _**Project**_.
* **Transfers** - Collection of _**Transfers**_ which keeps track of the _**Resource**_ path.
* **Invoices** - Collection of _**Invoices**_ which are related to the _**Storehouse**_.

_**Project Storehouse** characteristics:_
* **Project** - Each _**Project Storehouse**_ is connected to _**Project**_.

### Resource
The **Resource** is material or service used in the process of work to complete a **Project**. 

_**Resource** characteristics:_
* **Name**
* **Reference Code** - Core provided by the **Vendor**.
* **Quantity**
* **Unit** - Measurement unit.
* **Unit Price**


### Transfer
**Transfer** is used for transferring **Resources** between **Storehouses**. 

_**Transfer** characteristics:_
* **Date** - Transfer date.
* **Resource** - The _**Resource**_ which will be transferred.
* **From Storehouse** - From which _**Storehouse**_ the _**Resource**_ will be taken.
* **To Storehouse**- To which _**Storehouse**_ the _**Resource**_ will be send.
* **Quantity** - The _**Resource**_ quantity which will be send to other _**Storehouse**_.
* **User** - The _**User**_ who completed the transfer.


***

_See also:_

[Helper modules](https://github.com/KostaVlev/Wilson/wiki/Helper-modules)


***

[Return to Home](https://github.com/KostaVlev/Wilson/wiki)