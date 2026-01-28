Arcturus DevHost

```csharp
using Projects;
using Arcturus.DevHost.Hosting;

var builder = OrchestratorHostBuilder.Create();

builder
    .AddExecutable("program.exe")
    .AddProject<SampleApi>(
        c => c.WithUrls(["http://localhost:5990"]).WithEnvironmentVariable("ASPNETCORE_ENVIRONMENT", "Development"));

await builder.Build().RunAsync();
```