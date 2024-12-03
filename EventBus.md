# About
Arcturus EventBus is a standardized eventbus implementation, used for common distributed systems.

# Installation
# FAQ
# Implementations

## RabbitMQ

```csharp
using Arcturus.EventBus.RabbitMQ;

...
// console sample
var builder = Host.CreateApplicationBuilder();
builder.Services.AddRabbitMQEventBus(o => {
    o.ApplicationId = "sampleApplication";
    o.ClientName = Guid.NewGuid().ToString()[..10];
    o.HostName = "localhost";
}); 
var host = builder.Build();

...
```