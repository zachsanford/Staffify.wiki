### 🔍 Overview

The database is an in-memory database. The reason I did this is because I wanted a simple connection for demonstration purposes. It makes the process easier for the person viewing the project. I did use Entity Framework Core 6 to connect to it, which can be easily detached and attached to a live database.

### 🚧 Setting Up

| File |
| --- |
| [~\Staffify\Database\DatabaseContext.cs](https://github.com/zachsanford/WRM-Software-Assessment/blob/main/Staffify/Database/DatabaseContext.cs) |

To setup the database, I created a Database Context based off of EFCore's DbContext. For the options, I configured the database name. From there I made the only "table" needed, Employees. This table is based off of the [Employee Model](https://github.com/zachsanford/WRM-Software-Assessment/wiki/Models#-employee).

```c#
// Build DB - Options
protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
{
    // Set DB name
    optionsBuilder.UseInMemoryDatabase(databaseName: "StaffifyDB");
}

// Tables
public DbSet<Employee>? Employees { get; set; }
```