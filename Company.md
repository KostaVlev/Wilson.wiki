## Company

The **Company** types are three. **Account**, **Customer** or **Vendor**. When creating **Company** the user can choose between **Customer** or **Vendor** or **_both_**.

_Main **Company** characteristics:_
* **Name** - Company name or Person name
* **Registry Number** - Company registration number or Person identification number
* **VAT Number**
* **Address** - Company/Person main address which is used for Invoicing.
* **Addresses** - Collection of addresses for correspondence or deliveries.
* **Email** - Company office or Person contact address.
* **Phone Number** - Company office or Person contact contact phone number.
* **Contacts** - Collection of _**Contacts**_ related to the company who will be handle company correspondence.
* **Invoices** - Collection of _**Invoices**_ which can be either _buying_ or _selling_ _**Invoice**_.
* **Contracts** - Collection of _**Contracts**_ which can be _customer_ or _vendor_ _**Contract**_. Each _**Contract**_ has scanned signed copy.
* **Inventories** - Collection of the organization _**Inventories**_.
* **Offers** - Collection of _**Offers**_ sent to or received from the company.


### Customer

The **Customer** is created when is received **Query**. The **Customer** can be _organization_ or _person_. 

_**Customer** characteristics:_
* **Queries** - Collection of _**Incoming Queries**_ from customer. If the _**Query**_ contains the necessary information it resulting in **_Offer_**. Otherwise a _**Info Request**_ is send back to the customer to provide more information.
* **Projects** - Collection of _**Projects**_ which are in progress or have been completed for the customer.
* **Bills** - Collection of _**Bills**_ _sent_ or _waiting to be send_ to the customer. Once a _**Bill**_ is approved from the customer it resulting in _**Invoice**_.
* **Info Requests** - Collection of _**Info Requests**_. Info request is send to the customer when the incoming **Query** do not contain enough information to create **Offer**.


### Vendor

The **Vendor** is created when incoming **Invoice** or _Offer_ is received. **Vendors** can deliver **_Services_** or _**Materials**_. **Vendors** will be rated by **Wilson** to complete _Order_ in the following order:

1. Marked as _Trusted_.
2. Offered price.
3. Highest _Turnover_.
4. Latest _Last Purchase date_.  

_**Vendor** characteristics:_
* **Turnover** - Represents the total sum of all _**Invoices**_ since the _**Vendor**_ is created.
* **Last Purchase date** - Represents that last date when materials or service is purchased from the **Vendor**.
* **Trusted** - If the _**Vendor**_ is marked as _Trusted_ is more likely to be chosen to make delivery.
* **Category** - _**Vendor**_ category can be _**Materials**_ or/and **_Services_**.
* **Queries** - Collection of _**Outgoing Queries**_. The query is created when the _**Vendor**_ is asked to offer price for **_Service_** or _**Material**_. If the returned price is approved then _**Order**_ can be placed.
* **Orders** - Collection of _**Orders**_. Order of **_Services_** or _**Materials**_ which will be delivered by the **Vendor**.


### Account
The **Account** company is the base organization.

_**Account** characteristics:_
* **Users** - The users who have access to the company.


## Contract

The **Contract** can be **Customer Contract** or **Purchase Contract**. **Customer Contract** is usually result of accepted **Offer**.

_**Contract** characteristics:_
* **Date**
* **End Date**
* **Amount**
* **Html Body** - Gives option of using contract templates.
* **Attachments** - Scanned copies of the _**Contracts**_.
* **Offer** - The _**Offer**_ which is accepted.
* **Project** - The _**Project**_ which is object of the _**Contract**_.
* **Account** - The Organization.

### Purchase Contracts

_**Purchase Contracts** may have not be related **Offer** or **Project**!_

_**Purchase Contract** characteristics:_
* **Vendor**

###Customer Contract

_**Customer Contract** characteristics:_
* **Customer**

## Query

**Query** can be **Incoming Query** or **Outgoing Query**. The  **Incoming Query** is created when **Customer** is asking for **Project** to be priced. If the information in the **Query** is not enough for making **Offer**, a **Info Request** have to be send back to the **Customer** to complete the information about his **Project**. The **Outgoing Query** is used to ask **Vendor** for deliveries or services.

_**Query** characteristics:_
* **Attachments** - Documents related to the _**Customer**_ _**Query**_, bill of quantities, drownings etc.
* **Description** - Description of the _**Query**_ and special requirements.
* **Account** - The organization.

### Incoming Query

_**Incoming Query** characteristics:_
* **Customer** - The _**Customer**_ who is sending the the _**Query**_.
* **Received At** - The date when the _**Query**_  is received.


### Outgoing Query

_**Outgoing Query** characteristics:_
* **Vendor** - The _**Vendor**_ to whom the _**Query**_ is sent.
* **Sent At** - The date when the _**Query**_  is sent.
* **Has Response** - Indicates if the query has response.
* **Response** - The returned response from the _**Vendor**_.

## Info Request

**Info Request** can be send to **Customer** or **Vendor** to clarify information required for **Incoming Query** or **Outgoing Query**.

_**Info Request** characteristics:_
* **Title**
* **Description**
* **Date** - The date when the _**Info request**_ is created.
* **Has Response** - Indicates if the **Info Request** has response.
* **Response** - The _**Response**_ from _**Customer**_ or _**Vendor**_.
* **Offer** - The _**Offer**_ related to the _**Info request**_.
* **Query** - The _**Query**_ related to the _**Info request**_.
* **Staff** - The _**Employee**_ who sent the _**Info request**_.
* **Attachments** - Documents related to the _**Info request**_.

## Response

**Response** can be response for **Info Request** or **Outgoing Query**. The **Response** contains information which clarifies the query and makes it possible an **Offer** to be send to the **Customer** or **Order** to be send to the **Vendor**. 

_**Response** characteristics:_
* **Title**
* **Message** - The **Response** message.
* **Attachments** - Related documents.

## Employee

The **Employee** can be **Staff** or **Contact** when related to external organizations. The **Staff** is splitted to **CEO**, **CEO Manager**, **Manager**, **Accouter**, **Accouter Assistant**, **Office Employee**, **Foreman**, _**Skilled Worker**_, **Worker**.


_**Employee** characteristics:_
* **Surname**
* **Name** - Contains all the names other then the surname.
* **Title** - Mr., Ms., Eng., etc.
* **Phone Number** - Main contact phone number.
* **Additional Phone Numbers** - Additional phone number.
* **Email**
* **Address** 

### Staff

_**Staff** characteristics:_
* **Emergency Phone Number** - Phone number which will be used in case of emergency.
* **Emergency Contact** - Name of the person that will be contacted in case of emergency.
* **Position** - Each _**Employee**_ can occupied one of the following positions _**CEO**_, _**CEO Manager**_, _**Manager**_, _**Accouter**_, _**Accouter Assistant**_, _**Office Employee**_, _**Foreman**_, _**Skilled Worker**_, _**Worker**_.
* **Department** - Each _**Employee**_ can belong to one of the following departments _**Administration**_, _**Accounting and HR**_, _**Operations**_
* **Projects** - Collection of assigned _**Projects**_.
* **Tasks** - Collection of small _**Tasks**_ which have to be completed usually within the day.
* **Queries** - Collection of _**Queries**_ which have been received by the _**Employee**_.

### Contact

_**Contact** characteristics:_
* **Vendor** - The company who the _**Employee**_ represent.

In the **Storehouse** are stored **Resources** which wait to be redirected to **Project** or they are returned from a **Project**. The **Project Storehouse** is a **Storehouse** where are all the **Resources** used for a **Project** to be completed. **Resource** can be material, service or any expense that is made for the **Project**. **Project Storehouse** also keep track of all the billed to the customer **Resources**.

## Storehouse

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