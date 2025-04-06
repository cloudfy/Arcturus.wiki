# About
Arcturus.AspNetCore.Endpoints enables a builder pattern for API endpoints, rather than conventional ASP.Net Core MVC. By leveraging the `EndpointsBuilder`, you construct the API endpoint using a builder pattern, with finally implements the abstract class for implementation.

Example:
```csharp
using Arcturus.AspNetCore.Endpoints;
using Microsoft.AspNetCore.Mvc;

namespace CodeSample.Endpoints.Weather;

public class GetWeatherEndpoint : EndpointsBuilder
    .WithRequest<GetWeatherEndpoint.GetWeatherRequest>
    .WithActionResultAsync
{
    [HttpGet("")]
    [Tags("Weather")]
    public override Task<IActionResult> HandleAsync(
        GetWeatherRequest request
        , CancellationToken cancellationToken = default)
    {
        throw new NotImplementedException();
    }

    public class GetWeatherRequest
    {
        [FromHeader]
        public required string MyHeader { get; init; }
        [FromQuery]
        public string? MyQuery { get; init; }

    }
}
```

# Installation

```csharp
dotnet add package Arcturus.AspNetCore.Endpoints
```

# Endpoint convention
If you use the default naming of endpoints as `Get(Nuon)Endpoint`, you can use the `Endpoint convention` as follows.

The `Endpoint convention` removed any *Endpoint* prefix and removes any of the following prefix's (Get|List|Create|Post|Delete|Update|Patch). This simplfies naming of the endpoint, specific when dealing with OpenAPI and Swaggger.

```csharp
using Arcturus.AspNetCore.Endpoints;

var builder = WebApplication.CreateBuilder(args);

// Add services to the container.
builder.Services.AddControllers(con => con.UseEndpointsConventions());

var app = builder.Build();

// Ensure the mapping exists
app.MapControllers();
```

# FAQ

## Use multiple binding parameters 
If you wish to use parameters from-query, from-header, from-body, please decorate the *request* class with the required bindings.

```csharp
// use binding on the request class
public class GetWeatherRequest
{
  [FromHeader]
  public required string MyHeader { get; init; }
  [FromQuery]
  public string? MyQuery { get; init; }
}
```