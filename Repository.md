# About
Arcturus.Repository is a .NET library that provides a set of abstractions for implementing robust, flexible, and testable data access layers using the repository and specification patterns. It enables developers to define generic, asynchronous, and strongly-typed repositories for any entity type, supporting advanced querying, projection, and entity management scenarios. The package is designed for use in modern .NET applications targeting .NET 8 and .NET 9.

# FAQ
# Usage
## Installation
```bash
dotnet add package Arcturus.Repository.Abstracts
```

Or, using the Package Manager Console:

```powershell
Install-Package Arcturus.Data.Repository.Abstracts
```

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

Once defined, the entity can be used through the implementation packaged (see implementations). Once an implementation package is selected, model entities can be used via the repository patterns as follows:

```csharp
// EF SQL Server repository example
IRepository<CustomerEntity, Guid> repository = new Repository<CustomerEntity, Guid>(_entityFrameworkContext);
var customer = await repository.FindOne<CustomerEntity>(_ => _.Id = ..., false, cancellationToken);
```

It is recommended to implement a repository factory pattern, however Arcturus does not provide this for you.

## Specification pattern
Arcturus.Repository.Specification include a specification pattern implementation which allows complex query patterns.

# Implementations

## EntityFrameworkCore (SqlServer)
Arcturus.Repository.EntityFrameworkCore.SqlServer implements Entity Framework Core using SQL Server as repository.

# Extensions 

## Pagination
Arcturus.Extensions.Repository.Pagination provide cursor based query for pagination. It is meant to be implemented in the application layer, and is extending the `IRepository` interface with methods to extract and pull data in a paged result.

1) Mark your method to return a `PagingResultsList<>` as follows:

```csharp
// example from CQRS handler
..
public record Request(QueryParameters Query, Guid PriceListId) : Result<PagingResultsList<PriceEntry>>;

public class Handler(IRepositoryFactory repositoryFactory) 
    : IRequestHandler<Request, Result<PagingResultsList<PriceEntry>>>
{
..
```

2) Use `KeySetResult<Data, Key, Dto>` method to provide result
```csharp
var priceListEntryPagedResult = await priceEntryRepository.KeySetResult<PriceEntryData, Guid, PriceEntry>(
    _ => _.PriceListId == request.PriceListId,
    Queries._priceEntryProjection,
    keySelector: _ => _.Id,
    limit: request.Query.Limit ?? 20,
    orderBy: request.Query.OrderBy?.FirstOrDefault(),
    after: request.Query.After,
    cancellationToken: cancellationToken); 

return priceListEntryPagedResult;
```