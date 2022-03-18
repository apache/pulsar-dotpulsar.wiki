# Metrics

DotPulsar support metrics from version 2.3.0 following the [guidelines](https://github.com/open-telemetry/opentelemetry-specification/tree/main/specification/metrics/semantic_conventions) from the [OpenTelemetry](https://opentelemetry.io/) project.

## Enabling metrics

All that's needed for metrics to work is to add the 'DotPulsar' meter to OpenTelemetry's MeterProviderBuilder.

```csharp
.ConfigureServices(services =>
{
    services.AddOpenTelemetryMetrics(builder =>
	{
	    builder.AddMeter("DotPulsar");
	});
})
```

For more in-depth information about OpenTelemetry for .NET you can read the [getting started](https://opentelemetry.io/docs/net/getting-started/) section and browse the git [repository](https://github.com/open-telemetry/opentelemetry-dotnet).

## The metrics for the 'DotPulsar' meter

Here are the names, descriptions, types, and tags (if any) for the metrics currently implemented.

- dotpulsar.client.count - number of active clients (gauge)
- dotpulsar.connection.count - number of active connections (gauge)
- dotpulsar.reader.count - number of active readers (gauge with 'topic' tag)
- dotpulsar.consumer.count - number of active consumers (gauge with 'topic' tag)
- dotpulsar.producer.count - number of active producers (gauge with 'topic' tag)
- dotpulsar.producer.send.duration - Measures the duration for sending a message (histogram with 'topic' tag)
- dotpulsar.consumer.process.duration - Measures the duration for processing a message (histogram with 'topic' and 'subscription' tags)
