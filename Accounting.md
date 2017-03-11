## Accounting

**Accounting** module will provide basic accounting services like Invoicing and keeping track of payments.


### Invoice

The ***Invoice*** can be sales or purchase invoice. The ***Invoice*** is connected to ***Storehouse***.

_***Invoice*** characteristics:_ 
* **Invoice Type** - Determines the _**Invoice**_ type - Invoice, Proforma Invoice, Credit Note etc. 
* **Issue date**
* **Date of Payment** - The date when the _**Invoice**_ is completely payed.
* **VAT** - VAT percentage.
* **Sub Total** - Sum before including the VAT.
* **Total** - Total _**Invoice**_ amount.
* **Payed Amount** - Sum of made payments.
* **Is Payed** - Indicates if the _**Invoice**_ is completely payed.
* **Payments** - Collection of _**Payments**_.
* **Storehouse**

### Sales Invoice

_***Sales Invoice*** characteristics:_ 
* **Bill** - The _**Bill**_ for which the _**Invoice**_ is issued.
* **Account** - The _**Company**_ who is issuing the _**Invoice**_.
* **Customer** - The _**Company**_ who is receiving the _**Invoice**_.

### Purchase Invoice

_***Purchase Invoice*** characteristics:_ 
* **Vendor** - The _**Company**_ who is issuing the _**Invoice**_.
* **Account** - The _**Company**_ who is receiving the _**Invoice**_.

### Payment

The **Payment** provides way to keep track of payment made on an **Invoice**.

_***Payment*** characteristics:_

* **Date** - Date of the _**Payment**_.
* **Amount** - Payed amount.
* **Invoice** - The _**Invoice**_ which is payed.

### Order

***Order*** is created when when there is a need of buying materials or services for a ***Project***.

_***Order*** characteristics:_

* **Date** - Creation date.
* **Expected Delivery Date**
* **Delivery Date** - Actual delivery date.
* **Reference** - _**Vendor's**_ reference that helps the _**Vendors**_ to Invoice/Deliver the right materials at the right price.
* **Attachments** - The incoming _**Vendor's**_ offers and other related documets.
* **Status** - The _**Status**_ of the current _**Order**_.
* **Vendor** - The _**Vendor**_ who will fulfill the _**Order**_.
* **Project**
* **User** - The _**User**_ who created the _**Order**_.

***

_See also:_

[Helper modules](https://github.com/KostaVlev/Wilson/wiki/Helper-modules)


***

[Return to Home](https://github.com/KostaVlev/Wilson/wiki)