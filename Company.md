The **Company** types are two. **Customer** or **Vendor**. When creating **Company** the user can choose between **Customer** or **Vendor** or **_both_**.

_Main **Company** characteristics:_
* **Name** - Company name or Person name
* **Id Number** - Company or Person identification number
* **Address** - Company/Person main address which is used for Invoicing.
* **Addresses** - Collection of addresses for correspondence or deliveries.
* **Email** - Company office or Person contact address.
* **Phone Number** - Company office or Person contact contact phone number.
* **Contacts** - Collection of _**Contacts**_ related to the company who will be handle company correspondence.
* **Invoices** - Collection of _**Invoices**_ which can be either _buying_ or _selling_ _**Invoice**_.
* **Contracts** - Collection of _**Contracts**_ which can be _customer_ or _vendor_ _**Contract**_. Each _**Contract**_ has scanned signed copy.


### Customer

The **Customer** is created when is received **Query**. The **Customer** can be _organization_ or _person_. 

_**Customer** characteristics:_
* **Queries** - Collection of incoming _**Queries**_ from customer. If the _**Query**_ contains the necessary information it resulting in **_Offer_**. Otherwise a _**InfoRequest**_ is send back to the customer to provide more information.
* **Offers** - Collection of _**Offers**_ sent to the customer. Each approved _**Offer**_ resulting in _**Contract**_.
* **Storehouses** - Collection of _**Storehouses**_ where are stored all the bought materials and external services needed to complete the _**Contract**_. Each _**Storehouse**_ is connected to _**Contract**_.
* **Bills** - Collection of _**Bills**_ _sent_ or _waiting to be send_ to the customer. Once a _**Bill**_ is approved from the customer it resulting in _**Invoice**_.


### Vendor


***

[Return to Home](https://github.com/KostaVlev/Wilson/wiki)