## Database Column lengths

_The first number represents the **minimum** and the second **maximum** column length_

* **Names** - 2, 70
* **First, Middle, Last Name** - 2, 50
* **Phone Number** - 3, 15
* **Tilte** - 3, 70
* **Descriptions** - 70, 900
* **Texts** - 70, 900
* **Project Name** - 2, 900

## Coding style

For general information look at the [C# Coding Conventions](https://msdn.microsoft.com/en-us/library/ff926074.aspx)

The followings are examples of accepted code style.

_**Example 1**_

````
using System.Collections.Generic;
using Wilson.Accounting.Core.Enumerations;

namespace Wilson.Accounting.Core.Entities
{
    public class Item : Entity
    {
        public string Name { get; set; }

        public int Quantity { get; set; }

        public Мeasure Мeasure { get; set; }
        
        public virtual ICollection<InvoiceItem> Invoices { get; set; } = new HashSet<InvoiceItem>();

        public virtual ICollection<Price> Prices { get; set; } = new HashSet<Price>();

        public virtual ICollection<StorehouseItem> Storehouses { get; set; } = new HashSet<StorehouseItem>();
    }
}
````

_**Example 2**_
````
public class AccountingWorkData : IAccountingWorkData
{
    private readonly DbContext dbContext;

    private readonly IDictionary<Type, object> repositories;

    public AccountingWorkData(DbContextOptions<AccountingDbContext> options)
        : this(new AccountingDbContext(options))
    {
    }

    public AccountingWorkData(DbContext dbContext)
    {
        this.dbContext = dbContext;
        this.repositories = new Dictionary<Type, object>();
    }

    public IRepository<InvoiceAggregate> Invoices => this.GetRepository<InvoiceAggregate>();

    public int Complete()
    {
        // This is correct inline comment.
        return this.dbContext.SaveChanges();
    }
}
````

## Code documenting

For code documentation use [XML Documentation comments](https://msdn.microsoft.com/en-us/library/b2s063f7.aspx)

_**Example**_

````
/// <summary>
/// Adds item in the Invoice. If the item is already in the Invoice then
/// the item quantity is increase.
/// </summary>
/// <param name="item">The item that will be added.</param>
/// <param name="price">The price for the item.</param>
public void AddItem(Item item, Price price)
{
    ....
}
````

***

_See also:_

[Technical requirements](https://github.com/KostaVlev/Wilson/wiki/Technical-requirements-for-development-and-Project-organization)


***

[Return to Home](https://github.com/KostaVlev/Wilson/wiki)