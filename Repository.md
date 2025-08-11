# About
Arcturus.Repository is a .NET library that provides a set of abstractions for implementing robust, flexible, and testable data access layers using the repository and specification patterns. It enables developers to define generic, asynchronous, and strongly-typed repositories for any entity type, supporting advanced querying, projection, and entity management scenarios. The package is designed for use in modern .NET applications targeting .NET 8 and .NET 9.

# FAQ
# Usage

## Defining your model entities
Arcturus.Repository.Abstracts holds the required interfaces to define a model entity. A model entity is assigned a type of key which you can control to be a integer, guid or similar.

Arcturus.Repository.Abstracts is intended to be incorporated as an abstraction without implementation. This means this is perfectly ready for adoption in a data- or core layer.

Here is an example:
```csharp
public class CustomerEntity : IEntity<Guid>
{
    public CustomerEntity()
    {
        Id = Guid.CreateVersion7();
        CreatedAt = DateTime.UtcNow;
    }

    [Key]
    [DatabaseGenerated(DatabaseGeneratedOption.Identity)]
    public virtual Guid Id { get; internal set; }
    public DateTime CreatedAt { get; private set; }
    public DateTime? UpdatedAt { get; internal set; }
}
```

Once defined, the entity can be used through the implementation packaged.

# Dependency injection
```bash
dotnet add package Arcturus.Repository.Abstracts
```

Or, using the Package Manager Console:

```powershell
Install-Package Arcturus.Data.Repository.Abstracts
```

# Implementations

## Arcturus.Repository.EntityFrameworkCore.SqlServer

# Extensions 

## Arcturus.Extensions.Repository.Pagination