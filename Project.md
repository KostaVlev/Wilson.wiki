**Project** starts when the company get new **Contract**. Each **Project** has assigned **Employees**, **Storehouse** and **Contract**.

_**Project** characteristics:_
* **Name**
* **Address** 
* **Contract** - The main _**Contract**_.
* **Contracts** - Collection of _**Contracts**_ which are additional for the _**Project**_.
* **Start Date** - Start date for the _**Project**_.
* **Expected End Date** - The expected end date for the _**Project**_.
* **End Date** - The End date for the _**Project**_.
* **Project Tasks** - Collection of current _**Project Tasks**_ that have to be completed.
* **Stages** - Collection of _**Stages**_. The _**Project**_ is divided in smaller parts _**Stage**_.
* **Progress** - Completing a _**Stage**_ increase the project _**Progress**_. All the _**Stages**_ are forming 100% of the project progress.
* **Storehouse** - All the materials and external services used to complete the _**Project**_.
* **Inventories** - The company machines, instruments, cars and etc which are currently used in the _**Project**_.
* **Project Staff** - The _**Employees**_ who work on the current _**Project**_. 
* **Reports** - Reports from the assigned _**Employees**_.


### Contract
The **Contract** can be **Customer Contract** or **Purchase Contract**. **Customer Contract** is usually result of accepted **Offer**.

_**Contract** characteristics:_
* **Date**
* **End Date**
* **Amount**
* **Html Body** - Gives option of using contract templates.
* **Scanned Body** - Scanned copy of the _**Contract**_.
* **Offer** - The _**Offer**_ which is accepted.
* **Project** - The _**Project**_ which is object of the _**Contract**_.
* **Account** - The Organization.

_**Purchase Contracts** may have not be related **Offer** or **Project**!_

_**Purchase Contract** characteristics:_
* **Vendor**

_**Customer Contract** characteristics:_
* **Customer**


### Project Task
The **Project Tasks** are small task that have to be completed the same day or in short term in order to help the **Project** work to be finished in time.

_**Project Task** characteristics:_
* **Title**
* **Date** - Creation date.
* **End Date** - Completion date.
* **Actual End Date** - The Actual completion date.
* **Is Complete** - Indicates if the task is complete.
* **Is Active** - Indicates if the task is active or is temporary stopped.
* **Description** - The _**Project Task**_ description.
* **Attachments** - Documents related to the **Project Task**.
* **Project** - The _**Project**_ which is object of the _**Contract**_.
* **Creator** - The _**Employee**_ who creates the _**Project Task**_.
* **Employees** - The _**Employees**_ who are responsible for the the current _**Project Task**_.
* **Reports** - Reports from the assigned _**Employees**_.

### Report
The **Reports** are created by the ***Employees*** report the work progress.

_**Report** characteristics:_
* **Title**
* **Text** - The text of the _***Report***_.
* **Date** - Creation date.
* **Edit Date** - Date when the _***Report***_ was edited.
* **Creator** - The _**Employee**_ who creates the _**Report**_.

### Stage - TO DO
The **Stage** are created by the ***Employees*** report the work progress.

_**Stage** characteristics:_
* **Project** - The text of the _***Report***_.


***


_See also:_

[Company](https://github.com/KostaVlev/Wilson/wiki/Company)
[Helper modules](https://github.com/KostaVlev/Wilson/wiki/Helper-modules)


***

[Return to Home](https://github.com/KostaVlev/Wilson/wiki)