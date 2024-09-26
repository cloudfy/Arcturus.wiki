# About
This extension simplifies handling return of result objects, by encapsulating result as standard response models for both ASP.NET Core MVC (IActionResult) or minimal API (IResult) architectures.

See [ResultObject](https://github.com/cloudfy/Arcturus/wiki/ResultObjects) for initial introduction.

[![NuGet version (Arcturus.Extensions.ResultObjects.AspNetCore)](https://img.shields.io/nuget/v/Arcturus.Extensions.ResultObjects.AspNetCore.svg?style=flat-square)](Arcturus.Extensions.ResultObjects.AspNetCore/)

# Installation
```bash
dotnet add package Arcturus.Extensions.ResultObjects.AspNetCore 
```

The package is dependant on [ProblemDetailsFactory](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.mvc.infrastructure.problemdetailsfactory?view=aspnetcore-8.0) to function. 

Either 1) register this using `AddProblemDetails` in your startup
```csharp
// register ProblemDetailsFactory
builder.Services.AddProblemDetails();
```
or 2) register this using our API
```csharp
using Arcturus.Extensions.ResultObjects.AspNetCore;

...

// registers dependencies
builder.Services.UseResultObjects();
```

# Usage
The packages includes two methods. `ToActionResult` for ASP.NET MVC or `ToResult` to minimal API designs.

```csharp
using Arcturus.ResultObjects;

...

// sample returning a failed result using ASP.NET Core MVC
[HttpGet("")]
public IActionResult GetFail()
{
    return Result
        .Failure<SampleItem>(new Fault("", ""))
        .WithHttpStatusCode(System.Net.HttpStatusCode.BadRequest)
        .ToActionResult();
}
```

Both methods handle the result mappping, providing a [ProblemDetails](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.mvc.problemdetails?view=aspnetcore-8.0) response for anything not (Result.IsSuccess = true).

## Result mapping
Results must be handled with proper status code mapping.

- (Result.IsSuccess = true) will return HTTP 200 (OK). The `.Value` is passed as response body.
- (Result.IsSuccess = false) with a HTTP status code from `WithHttpStatusCode(...)` sets the status code as such.
- Any result other than this, is providing a HTTP 500 (internal server error).
