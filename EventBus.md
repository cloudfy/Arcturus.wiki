# About
Arcturus EventBus is a standardized eventbus implementation, used for common distributed systems.

# Installation
# FAQ
# Implementations

## RabbitMQ

```csharp
using Arcturus.EventBus.RabbitMQ;

...

var builder = Host.CreateApplicationBuilder();
builder.Services.AddRabbitMQEventBus(o => {
    o.ApplicationId = "sampleApplication";
    o.ClientName = Guid.NewGuid().ToString()[..10];
    o.HostName = "localhost";
}); 
builder.Services.AddLogging(o => {
    o.AddDebug();
    o.AddConsole();
});
builder.Services.AddSingleton<SampleProcessor>();
var host = builder.Build();

...
```