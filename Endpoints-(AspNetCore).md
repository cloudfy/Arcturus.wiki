# About
Arcturus.AspNetCore.Endpoints enables a builder pattern for API endpoints, rather than conventional ASP.Net Core MVC.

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
```