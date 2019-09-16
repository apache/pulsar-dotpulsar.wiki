# Client

The first thing we need is a client and from the client, we can create [consumers](Consumer), [producers](Producer) and [readers](Reader). 
Every client has its own connection pool, so consumers, producers and readers will share connections to Pulsar brokers.
If, for performance reasons, you need a dedicated connection for a consumer/producer/reader to a broker, just create a client only for that consumer/producer/reader.

## Creating a client

When creating a client, there are actually no required options:

```csharp
var client = PulsarClient.Builder().Build();
```

The code above will create a client connection to "pulsar://localhost:6650" and will assume that "localhost" is a standalone cluster.

Using the builder, you can specify these two options:

* ServiceUrl - The service URL for the Pulsar cluster. Default is "pulsar://localhost:6650)".
* RetryInterval - The time to wait before retrying an operation or a reconnect. Default is 3 seconds.

The client supports service discovery, so any broker can be the entry point.

## Disposing the client

Just call client.Dispose(), but beware that all its consumers, producers and readers will also be disposed.
