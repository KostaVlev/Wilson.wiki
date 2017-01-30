## Accounting

**Accounting** module will provide basic accounting services like Invoicing and keeping track of payments.


### Invoice

The ***Invoice*** can be sales or purchase invoice. The ***Invoice*** is connected to ***Storehouse***.

_***Invoice*** characteristics:_ 
* **Issue date**
* **Date of Payment** - The date when the _**Invoice**_ is completely payed.
* **VAT** - VAT percentage.
* **Sub Total** - Sum before including the VAT.
* **Total** - Total _**Invoice**_ amount.
* **Payed Amount** - Sum of made payments.
* **Is Payed** - Indicates if the _**Invoice**_ is completely payed.
* **Payments** - Collection of _**Payments**_.
* **Storehouse**


_***Sales Invoice*** characteristics:_ 
* **Account** - The _**Company**_ who is issuing the _**Invoice**_.
* **Customer** - The _**Company**_ who is receiving the _**Invoice**_.

_***Purchase Invoice*** characteristics:_ 
* **Vendor** - The _**Company**_ who is issuing the _**Invoice**_.
* **Account** - The _**Company**_ who is receiving the _**Invoice**_.

### Payment

The **Payment** provides way to keep track of payment made on an **Invoice**.

_***Payment*** characteristics:_

* **Date** - Date of the _**Payment**_.
* **Amount** - Payed amount.
* **Invoice** - The _**Invoice**_ which is payed.


## Users

The users can have as a type one of the [**Employee positions**](https://github.com/KostaVlev/Wilson/wiki/Employee) plus one special type **Admin** assigned as _Roles_ which will define the level of access to the system. The **Employee** is **not** necessarily **User**. _Only **Admin** can create new **User**._

For identity management is used Microsoft Identity Framework.  

_Additional ***User*** characteristics:_
* **First Name**
* **Last Name**
* **Accounts** - Collection of _**Accounts**_. Base companies to which the _**User**_ has access. 


***

[Return to Home](https://github.com/KostaVlev/Wilson/wiki)