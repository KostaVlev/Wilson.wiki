The **Company** types are two. **Customer** or **Vendor**. When creating **Company** the user can choose between **Customer** or **Vendor** or **_both_**.

_Main **Company** characteristics:_
* Name
* Company or Person identification number
* Addresses
* Emails
* Phone Numbers
* Contacts
* Invoices
* Contracts


### Customer

The Customer is created when is received query. The Customer can be organization or person. 

_**Customer** characteristics:_
* Queries - Collection of incoming _**Queries**_ from customer. If the _**Query**_ contains the necessary information it resulting in **_Offer_**. Otherwise a _**InfoRequest**_ is send back to the customer to provide more information.
* Offers - Collection of _**Offers**_ sent to the customer. Each approved _**Offer**_ resulting in _**Contract**_.
* Storehouses - Collection of _**Storehouses**_ where are stored all the bought materials and external services needed to complete the _**Contract**_. Each _**Storehouse**_ is connected to _**Contract**_.
* Bills - Collection of _**Bills**_ _sent_ or _waiting to be send_ to the customer. Once a _**Bill**_ is approved from the customer it resulting in _**Invoice**_.


### Vendor