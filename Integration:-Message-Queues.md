<html><body>
<!--StartFragment--><html><head></head><body><h1>Message Queue Integration</h1>
<p>This document provides comprehensive information about Trignis's message queue integration capabilities, including architecture details, configuration examples, troubleshooting, and best practices.</p>
<h2>Table of Contents</h2>
<ul>
<li><a href="#overview">Overview</a></li>
<li><a href="#supported-platforms">Supported Platforms</a></li>
<li><a href="#architecture">Architecture</a></li>
<li><a href="#configuration">Configuration</a>
<ul>
<li><a href="#rabbitmq">RabbitMQ</a></li>
<li><a href="#azure-service-bus">Azure Service Bus</a></li>
<li><a href="#aws-sqs">AWS SQS</a></li>
</ul>
</li>
<li><a href="#message-format">Message Format</a></li>
<li><a href="#reliability-features">Reliability Features</a></li>
<li><a href="#performance-considerations">Performance Considerations</a></li>
<li><a href="#monitoring--health-checks">Monitoring &amp; Health Checks</a></li>
<li><a href="#troubleshooting">Troubleshooting</a></li>
<li><a href="#best-practices">Best Practices</a></li>
</ul>
<hr>
<h2>Overview</h2>
<p>Trignis supports exporting database changes to message queues for asynchronous processing, event-driven architectures, and decoupled microservices. Message queue integration enables:</p>
<ul>
<li><strong>Event-Driven Architecture</strong>: Decouple change producers from consumers</li>
<li><strong>Scalable Processing</strong>: Distribute change processing across multiple consumers</li>
<li><strong>Reliable Delivery</strong>: Built-in retry logic and dead letter queues</li>
<li><strong>Flexible Routing</strong>: Support for exchange patterns and topic-based routing</li>
<li><strong>Cross-Platform</strong>: Works with multiple message queue providers</li>
</ul>
<p>All message queue types include automatic compression for large payloads, circuit breaker protection, connection pooling, and rich metadata attributes for tracking and debugging.</p>
<hr>
<h2>Supported Platforms</h2>

Platform | Message Types | Max Message Size | Authentication
-- | -- | -- | --
RabbitMQ | Direct Queue, Exchange-based | 128 MB (configurable) | Username/Password
Azure Service Bus | Queue, Topic | 256 KB (Standard), 100 MB (Premium) | Connection String
AWS SQS | Standard, FIFO | 256 KB | IAM Role, Access Keys


<h3>Connection Pooling (RabbitMQ)</h3>
<p>Trignis maintains a pool of RabbitMQ connections to minimize overhead:</p>
<pre><code class="language-csharp">// Connection key: "host:port:virtualhost"
private readonly ConcurrentDictionary&lt;string, IConnection&gt; _rabbitConnections;
</code></pre>
<p><strong>Benefits:</strong></p>
<ul>
<li>Reduces connection establishment overhead</li>
<li>Improves throughput</li>
<li>Automatic cleanup on connection failure</li>
</ul>
<h3>Throughput Optimization</h3>
<p><strong>Recommendations:</strong></p>
<ol>
<li><strong>Adjust Polling Interval</strong>: Lower <code>PollingIntervalSeconds</code> for near-real-time updates</li>
<li><strong>Enable Batching</strong>: Use <code>EnablePayloadBatching</code> for high-volume scenarios</li>
<li><strong>Tune Batch Size</strong>: Adjust <code>MaxRecordsPerBatch</code> based on message size</li>
<li><strong>Monitor Circuit Breakers</strong>: Ensure endpoints remain healthy</li>
</ol>
<p><strong>Example Configuration:</strong></p>
<pre><code class="language-json">{
  "ChangeTracking": {
    "GlobalSettings": {
      "PollingIntervalSeconds": 10,
      "MaxRecordsPerBatch": 500,
      "EnablePayloadBatching": true
    }
  }
}
</code></pre>
<hr>
<h2>Monitoring &amp; Health Checks</h2>
<h3>Health Check Endpoints</h3>
<p>Trignis provides REST endpoints for monitoring message queue connections:</p>
<h4>Connection Health</h4>
<pre><code class="language-bash">GET http://localhost:2455/health/connections
</code></pre>
<p><strong>Response:</strong></p>
<pre><code class="language-json">{
  "checkTime": "2025-01-15T10:30:00Z",
  "totalEndpoints": 3,
  "healthyEndpoints": 2,
  "unhealthyEndpoints": 1,
  "details": {
    "rabbitmq_production": {
      "isHealthy": true,
      "consecutiveFailures": 0,
      "lastFailureTime": null,
      "downtimeDuration": "00:00:00"
    },
    "azure_queue": {
      "isHealthy": false,
      "consecutiveFailures": 5,
      "lastFailureTime": "2025-01-15T10:25:00Z",
      "downtimeDuration": "00:05:00"
    }
  }
}
</code></pre>
<h4>Dead Letter Statistics</h4>
<pre><code class="language-bash">GET http://localhost:2455/health/deadletters
</code></pre>
<p><strong>Response:</strong></p>
<pre><code class="language-json">{
  "timestamp": "2025-01-15T10:30:00Z",
  "totalDeadLetters": 42,
  "last24Hours": 8,
  "last7Days": 15,
  "oldestEntry": "2024-12-20T14:30:00Z",
  "newestEntry": "2025-01-15T09:45:00Z"
}
</code></pre>
<h3>Logging</h3>
<p>Trignis provides detailed logging for message queue operations:</p>
<p><strong>Successful Send:</strong></p>
<pre><code>[INFO] [production] └─ [MQ] Exported to RabbitMQ exchange 'data-changes' (customers)
</code></pre>
<p><strong>Circuit Breaker Events:</strong></p>
<pre><code>[WARN] Circuit breaker opened for 'rabbitmq_production' for 60s due to: Connection refused
[INFO] Circuit breaker reset for 'rabbitmq_production'
</code></pre>
<p><strong>Compression:</strong></p>
<pre><code>[DEBUG] Compressed message from 15234 to 3456 bytes (77.30% reduction)
</code></pre>
<p><strong>Dead Letter:</strong></p>
<pre><code>[WARN] Saved dead letter for Customers (PrimaryDB): Message size exceeds limit
</code></pre>
<hr>
<h2>Troubleshooting</h2>
<h3>Common Issues</h3>
<h4>Connection Refused (RabbitMQ)</h4>
<p><strong>Symptom:</strong></p>
<pre><code>Failed to send to RabbitMQ (Host: rabbitmq.example.com, CorrelationId: ...): Connection refused
</code></pre>
<p><strong>Solutions:</strong></p>
<ol>
<li>Verify RabbitMQ server is running: <code>rabbitmqctl status</code></li>
<li>Check hostname and port configuration</li>
<li>Verify firewall rules allow port 5672 (or 5671 for TLS)</li>
<li>Test connectivity: <code>telnet rabbitmq.example.com 5672</code></li>
</ol>
<h4>Authentication Failed (Azure Service Bus)</h4>
<p><strong>Symptom:</strong></p>
<pre><code>Failed to send to Azure Service Bus: Unauthorized access. 'Send' claim(s) are required
</code></pre>
<p><strong>Solutions:</strong></p>
<ol>
<li>Verify connection string includes <code>SharedAccessKey</code></li>
<li>Ensure policy has Send permissions</li>
<li>Check connection string format</li>
<li>Regenerate access key if compromised</li>
</ol>
<h4>Message Size Exceeded</h4>
<p><strong>Symptom:</strong></p>
<pre><code>Message size (450000 bytes) exceeds Azure Service Bus limit (256000 bytes) even after compression
</code></pre>
<p><strong>Solutions:</strong></p>
<ol>
<li>Enable batching to split large payloads</li>
<li>Reduce <code>MaxRecordsPerBatch</code> setting</li>
<li>Upgrade to Azure Service Bus Premium tier</li>
<li>Implement message splitting logic in stored procedure</li>
</ol>
<h4>Circuit Breaker Stuck Open</h4>
<p><strong>Symptom:</strong></p>
<pre><code>Circuit breaker open for endpoint 'aws_sqs_production'
</code></pre>
<p><strong>Solutions:</strong></p>
<ol>
<li>Check dead letter queue for error details</li>
<li>Verify endpoint credentials and permissions</li>
<li>Restart Trignis service to reset circuit breakers</li>
<li>Review health check endpoint for failure patterns</li>
</ol>
<h3>Debug Mode</h3>
<p>Enable verbose logging for troubleshooting:</p>
<p><strong>appsettings.json:</strong></p>
<pre><code class="language-json">{
  "Serilog": {
    "MinimumLevel": {
      "Default": "Debug",
      "Override": {
        "Trignis.MicrosoftSQL.Services.MessageQueueService": "Debug"
      }
    }
  }
}
</code></pre>
<hr>
<h2>Best Practices</h2>
<h3>Security</h3>
<ol>
<li><strong>Encrypt Sensitive Data</strong>: Use <code>PWENC:</code> prefix for passwords and connection strings</li>
<li><strong>Use IAM Roles</strong>: Prefer IAM roles over explicit credentials for AWS</li>
<li><strong>Least Privilege</strong>: Grant minimum required permissions to message queue accounts</li>
<li><strong>Rotate Credentials</strong>: Regularly rotate passwords and access keys</li>
<li><strong>Network Isolation</strong>: Use VNets, VPCs, or private endpoints where possible</li>
</ol>
<h3>Reliability</h3>
<ol>
<li><strong>Monitor Dead Letters</strong>: Regularly check dead letter queue statistics</li>
<li><strong>Set Alerts</strong>: Configure alerts for circuit breaker opens and dead letter thresholds</li>
<li><strong>Test Failover</strong>: Periodically test circuit breaker behavior</li>
<li><strong>Validate Messages</strong>: Ensure stored procedures return valid JSON structure</li>
<li><strong>Retention Policies</strong>: Configure appropriate message retention periods</li>
</ol>
<h3>Performance</h3>
<ol>
<li><strong>Tune Polling</strong>: Balance latency vs. load with <code>PollingIntervalSeconds</code></li>
<li><strong>Enable Batching</strong>: Use batching for high-volume scenarios</li>
<li><strong>Connection Pooling</strong>: Let Trignis handle connection pooling (RabbitMQ)</li>
<li><strong>Message Size</strong>: Keep messages small when possible</li>
<li><strong>Monitoring</strong>: Track message throughput and queue depths</li>
</ol>
<h3>Configuration Management</h3>
<ol>
<li><strong>Environment Separation</strong>: Use separate queues/topics for dev/staging/prod</li>
<li><strong>Naming Conventions</strong>: Use consistent naming for queues and exchanges</li>
<li><strong>Version Control</strong>: Store configurations in version control</li>
<li><strong>Documentation</strong>: Document routing keys and message contracts</li>
<li><strong>Testing</strong>: Test message queue configurations before production deployment</li>
</ol>
<h3>Example Production Configuration</h3>
<pre><code class="language-json">{
  "ChangeTracking": {
    "GlobalSettings": {
      "PollingIntervalSeconds": 30,
      "MaxRecordsPerBatch": 500,
      "EnablePayloadBatching": true,
      "RetryCount": 3,
      "RetryDelaySeconds": 5,
      "DeadLetterMonitorEnabled": true,
      "DeadLetterThreshold": 100,
      "HealthCheckEnabled": true
    },
    "ApiEndpoints": [
      {
        "Key": "rabbitmq_prod_customers",
        "MessageQueueType": "RabbitMQ",
        "MessageQueue": {
          "HostName": "rabbitmq.prod.example.com",
          "Port": 5672,
          "VirtualHost": "/production",
          "Username": "trignis_prod",
          "Password": "PWENC:AQAAANCMnd8BFdERjHoAwE/Cl+sBAAAA...",
          "Exchange": "db-changes",
          "RoutingKey": "sql.customers"
        }
      },
      {
        "Key": "azure_prod_orders",
        "MessageQueueType": "AzureServiceBus",
        "MessageQueue": {
          "ConnectionString": "PWENC:AQAAANCMnd8BFdERjHoAwE/Cl+sBAAAA...",
          "TopicName": "order-changes"
        }
      },
      {
        "Key": "aws_prod_inventory",
        "MessageQueueType": "AWSSQS",
        "MessageQueue": {
          "QueueUrl": "https://sqs.us-east-1.amazonaws.com/123456789012/inventory-changes-prod",
          "Region": "us-east-1"
        }
      }
    ]
  }
}
</code></pre>
<hr>
<h2>Additional Resources</h2>
<ul>
<li><a href="https://www.rabbitmq.com/documentation.html">RabbitMQ Documentation</a></li>
<li><a href="https://learn.microsoft.com/en-us/azure/service-bus-messaging/">Azure Service Bus Documentation</a></li>
<li><a href="https://docs.aws.amazon.com/sqs/">AWS SQS Documentation</a></li>
<li><a href="https://github.com/melosso/trignis">Trignis GitHub Repository</a></li>
<li><a href="https://github.com/App-vNext/Polly#circuit-breaker">Polly Circuit Breaker</a></li>
</ul></body></html><!--EndFragment-->
</body>
</html># Message Queue Integration

This document provides comprehensive information about Trignis's message queue integration capabilities, including architecture details, configuration examples, troubleshooting, and best practices.

## Table of Contents

- [[Overview](https://github.com/melosso/trignis/wiki/Start/_edit#overview)](#overview)
- [[Supported Platforms](https://github.com/melosso/trignis/wiki/Start/_edit#supported-platforms)](#supported-platforms)
- [[Architecture](https://github.com/melosso/trignis/wiki/Start/_edit#architecture)](#architecture)
- [[Configuration](https://github.com/melosso/trignis/wiki/Start/_edit#configuration)](#configuration)
  - [[RabbitMQ](https://github.com/melosso/trignis/wiki/Start/_edit#rabbitmq)](#rabbitmq)
  - [[Azure Service Bus](https://github.com/melosso/trignis/wiki/Start/_edit#azure-service-bus)](#azure-service-bus)
  - [[AWS SQS](https://github.com/melosso/trignis/wiki/Start/_edit#aws-sqs)](#aws-sqs)
- [[Message Format](https://github.com/melosso/trignis/wiki/Start/_edit#message-format)](#message-format)
- [[Reliability Features](https://github.com/melosso/trignis/wiki/Start/_edit#reliability-features)](#reliability-features)
- [[Performance Considerations](https://github.com/melosso/trignis/wiki/Start/_edit#performance-considerations)](#performance-considerations)
- [[Monitoring & Health Checks](https://github.com/melosso/trignis/wiki/Start/_edit#monitoring--health-checks)](#monitoring--health-checks)
- [[Troubleshooting](https://github.com/melosso/trignis/wiki/Start/_edit#troubleshooting)](#troubleshooting)
- [[Best Practices](https://github.com/melosso/trignis/wiki/Start/_edit#best-practices)](#best-practices)

---

## Overview

Trignis supports exporting database changes to message queues for asynchronous processing, event-driven architectures, and decoupled microservices. Message queue integration enables:

- **Event-Driven Architecture**: Decouple change producers from consumers
- **Scalable Processing**: Distribute change processing across multiple consumers
- **Reliable Delivery**: Built-in retry logic and dead letter queues
- **Flexible Routing**: Support for exchange patterns and topic-based routing
- **Cross-Platform**: Works with multiple message queue providers

All message queue types include automatic compression for large payloads, circuit breaker protection, connection pooling, and rich metadata attributes for tracking and debugging.

---

## Supported Platforms

| Platform | Message Types | Max Message Size | Authentication |
|----------|--------------|------------------|----------------|
| **RabbitMQ** | Direct Queue, Exchange-based | 128 MB (configurable) | Username/Password |
| **Azure Service Bus** | Queue, Topic | 256 KB (Standard), 100 MB (Premium) | Connection String |
| **AWS SQS** | Standard, FIFO | 256 KB | IAM Role, Access Keys |

---

## Architecture

### Message Flow

```
SQL Server Change Tracking
         ↓
    Trignis Service
         ↓
   [Circuit Breaker]
         ↓
   [Compression Layer] (if message > 1KB)
         ↓
   [Message Queue Service]
         ↓
    ┌────┴────┬────────┬─────────┐
    ↓         ↓        ↓         ↓
 RabbitMQ  Azure SB  AWS SQS  Dead Letter Queue
```

### Key Components

**Circuit Breaker Protection**
- Prevents cascading failures
- Opens after 3 consecutive failures
- Auto-recovers after 1 minute
- Failed messages route to dead letter queue

**Compression Layer**
- Automatic gzip compression for messages > 1KB
- Base64 encoding for transport
- Typically achieves 60-80% size reduction
- Content-Type header indicates compression status

**Connection Pooling** (RabbitMQ)
- Reuses connections across message sends
- Reduces connection overhead
- Automatic reconnection on failure

**Dead Letter Queue**
- SQLite-based persistence (`sinkhole.db`)
- Deduplication based on SHA256 hash
- Configurable retention period
- Monitoring and alerting

---

## Configuration

### RabbitMQ

RabbitMQ supports two messaging patterns: direct queue publishing for simple workflows or exchange-based routing for complex message distribution scenarios.

#### Direct Queue Example

Publish messages directly to a named queue with automatic queue creation:

```json
{
  "Key": "rabbitmq_orders",
  "MessageQueueType": "RabbitMQ",
  "MessageQueue": {
    "HostName": "rabbitmq.example.com",
    "Port": 5672,
    "VirtualHost": "/production",
    "Username": "trignis",
    "Password": "your-password",
    "QueueName": "database-changes-orders"
  }
}
```

#### Exchange-Based Routing Example

Route messages through exchanges with routing keys for pattern-based distribution:

```json
{
  "Key": "rabbitmq_exchange_customers",
  "MessageQueueType": "RabbitMQ",
  "MessageQueue": {
    "HostName": "rabbitmq.example.com",
    "Port": 5672,
    "VirtualHost": "/production",
    "Username": "trignis",
    "Password": "PWENC:AQAAANCMnd8BFdERjHoAwE/Cl+sBAAAA...",
    "Exchange": "database-changes",
    "RoutingKey": "sql.customers.updates"
  }
}
```

#### Exchange Patterns

**Direct Exchange**
```json
{
  "Exchange": "database-changes-direct",
  "RoutingKey": "customers.updates"
}
```
Messages route to queues with exact routing key match.

**Topic Exchange**
```json
{
  "Exchange": "database-changes-topic",
  "RoutingKey": "sql.*.updates"
}
```
Messages route based on pattern matching (e.g., `sql.customers.updates`, `sql.orders.updates`).

**Fanout Exchange**
```json
{
  "Exchange": "database-changes-broadcast"
}
```
Messages broadcast to all bound queues (no routing key needed).

#### Configuration Properties

| Property | Required | Default | Description |
|----------|----------|---------|-------------|
| `HostName` | Yes | - | RabbitMQ server hostname or IP address |
| `Port` | No | 5672 | RabbitMQ server port (5671 for TLS) |
| `VirtualHost` | No | "/" | Virtual host for logical isolation |
| `Username` | No | "guest" | Authentication username |
| `Password` | No | "guest" | Authentication password (supports `PWENC:` encryption) |
| `QueueName` | Conditional | - | Direct queue name (use QueueName OR Exchange) |
| `Exchange` | Conditional | - | Exchange name for routing (use Exchange OR QueueName) |
| `RoutingKey` | No | "" | Routing key when using Exchange (required for direct/topic exchanges) |

> **Note:** When both `QueueName` and `Exchange` are specified, `Exchange` takes precedence. Messages are published as durable by default with automatic reconnection on connection failures.

---

### Azure Service Bus

Azure Service Bus provides enterprise-grade messaging with support for queues (point-to-point) and topics (publish-subscribe).

#### Queue Example

```json
{
  "Key": "azure_orders_queue",
  "MessageQueueType": "AzureServiceBus",
  "MessageQueue": {
    "ConnectionString": "Endpoint=sb://your-namespace.servicebus.windows.net/;SharedAccessKeyName=SendPolicy;SharedAccessKey=your-key",
    "QueueName": "orders-changes"
  }
}
```

#### Topic Example

```json
{
  "Key": "azure_customers_topic",
  "MessageQueueType": "AzureServiceBus",
  "MessageQueue": {
    "ConnectionString": "PWENC:AQAAANCMnd8BFdERjHoAwE/Cl+sBAAAA...",
    "TopicName": "customer-changes"
  }
}
```

#### Configuration Properties

| Property | Required | Default | Description |
|----------|----------|---------|-------------|
| `ConnectionString` | Yes | - | Azure Service Bus connection string (supports `PWENC:` encryption) |
| `QueueName` | Conditional | - | Queue name for point-to-point messaging (use QueueName OR TopicName) |
| `TopicName` | Conditional | - | Topic name for pub-sub messaging (use TopicName OR QueueName) |

#### Connection String Format

```
Endpoint=sb://<namespace>.servicebus.windows.net/;SharedAccessKeyName=<policy-name>;SharedAccessKey=<key>
```

#### Tier Considerations

| Tier | Max Message Size | Features |
|------|-----------------|----------|
| **Standard** | 256 KB | Basic messaging, topics, queues |
| **Premium** | 100 MB | High throughput, VNet integration, geo-replication |

> **Note:** Messages exceeding 256KB on Standard tier are automatically compressed. When both `QueueName` and `TopicName` are specified, `QueueName` takes precedence.

---

### AWS SQS

AWS Simple Queue Service provides scalable message queuing with support for IAM-based authentication.

#### Standard Queue with IAM Role (Recommended)

```json
{
  "Key": "aws_orders_queue",
  "MessageQueueType": "AWSSQS",
  "MessageQueue": {
    "QueueUrl": "https://sqs.us-east-1.amazonaws.com/123456789012/orders-changes",
    "Region": "us-east-1"
  }
}
```

#### Standard Queue with Explicit Credentials

```json
{
  "Key": "aws_customers_queue",
  "MessageQueueType": "AWSSQS",
  "MessageQueue": {
    "QueueUrl": "https://sqs.us-east-1.amazonaws.com/123456789012/customer-changes",
    "Region": "us-east-1",
    "AccessKeyId": "AKIAIOSFODNN7EXAMPLE",
    "SecretAccessKey": "PWENC:AQAAANCMnd8BFdERjHoAwE/Cl+sBAAAA..."
  }
}
```

#### Configuration Properties

| Property | Required | Default | Description |
|----------|----------|---------|-------------|
| `QueueUrl` | Yes | - | Full SQS queue URL |
| `Region` | Recommended | AWS default | AWS region (e.g., "us-east-1", "eu-west-1", "ap-southeast-1") |
| `AccessKeyId` | No | - | AWS access key ID for explicit credentials |
| `SecretAccessKey` | No | - | AWS secret access key (supports `PWENC:` encryption) |

#### Authentication Methods

**IAM Role (Recommended for AWS Environments)**
- Omit `AccessKeyId` and `SecretAccessKey`
- Uses AWS credential chain: environment variables → EC2 instance profile → ECS task role → ~/.aws/credentials

**Explicit Credentials**
- Provide both `AccessKeyId` and `SecretAccessKey`
- Useful for on-premises or cross-account access

> **Note:** AWS SQS has a 256KB message size limit. Messages exceeding this are automatically compressed. Both credential properties must be provided together or not at all.

---

## Message Format

### Message Metadata

All messages include metadata attributes for tracking and debugging:

| Attribute | Type | Description | Example |
|-----------|------|-------------|---------|
| `CorrelationId` | String (GUID) | Unique message identifier | "a7d3f891-2c4e-4b3a-9f7e-8c2d1a3b4e5f" |
| `Source` | String | Message origin | "trignis-change-tracking" |
| `Timestamp` | Number (Unix) | Message creation timestamp | 1705334400 |
| `Compressed` | String/Boolean | Compression indicator | "True" or "False" |
| `ContentType` | String | MIME type | "application/json" or "application/json+gzip" |

### Message Body Structure

#### Full Sync Message

```json
{
  "Metadata": {
    "Sync": {
      "Version": 12345,
      "Type": "Full",
      "ReasonCode": 0
    }
  },
  "Data": [
    {
      "CustomerId": "CUST001",
      "Name": "Acme Corporation",
      "Email": "contact@acme.com",
      "Status": "Active"
    },
    {
      "CustomerId": "CUST002",
      "Name": "TechStart Inc",
      "Email": "info@techstart.com",
      "Status": "Active"
    }
  ]
}
```

#### Incremental Sync Message (Diff)

```json
{
  "Metadata": {
    "Sync": {
      "Version": 12346,
      "Type": "Diff"
    }
  },
  "Data": [
    {
      "$operation": "UPDATE",
      "$version": 12345,
      "CustomerId": "CUST001",
      "Name": "Acme Corporation Ltd",
      "Email": "contact@acme.com"
    },
    {
      "$operation": "INSERT",
      "$version": 12346,
      "CustomerId": "CUST003",
      "Name": "New Customer Inc",
      "Email": "hello@newcustomer.com"
    },
    {
      "$operation": "DELETE",
      "$version": 12347,
      "CustomerId": "CUST002"
    }
  ]
}
```

### Operation Types

| Operation | Description | Fields Included |
|-----------|-------------|-----------------|
| `INSERT` | New record created | All fields |
| `UPDATE` | Existing record modified | Changed fields (table tracking) or all fields (column tracking) |
| `DELETE` | Record removed | Primary key only |

---

## Reliability Features

### Circuit Breaker Pattern

Trignis implements the circuit breaker pattern to protect message queue endpoints from overload and prevent cascading failures.

**States:**
1. **Closed** (Normal): All messages are attempted
2. **Open** (Failed): Messages immediately rejected and sent to dead letter queue
3. **Half-Open** (Testing): Single message attempted to test recovery

**Configuration:**
- Failure Threshold: 3 consecutive failures
- Break Duration: 1 minute
- Auto-recovery on success

**Example Log Output:**
```
[WARN] Circuit breaker opened for 'rabbitmq_production' for 60s due to: Connection refused
[INFO] Circuit breaker reset for 'rabbitmq_production'
```

### Dead Letter Queue

Failed messages are persisted to a local SQLite database (`sinkhole.db`) for later analysis and retry.

**Features:**
- Deduplication using SHA256 hash
- Configurable retention period (default: 30 days)
- Monitoring and alerting
- Automatic cleanup of old entries

**Database Schema:**
```sql
CREATE TABLE DeadLetters (
    Id INTEGER PRIMARY KEY AUTOINCREMENT,
    SourceKey TEXT NOT NULL,
    TrackingObjectName TEXT NOT NULL,
    DatabaseName TEXT NOT NULL,
    DataHash TEXT NOT NULL,
    Data TEXT NOT NULL,
    ErrorMessage TEXT,
    Timestamp DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

**Configuration:**
```json
{
  "ChangeTracking": {
    "GlobalSettings": {
      "DeadLetterMonitorEnabled": true,
      "DeadLetterThreshold": 100,
      "DeadLetterCheckIntervalMinutes": 30,
      "DeadletterRetentionDays": 30
    }
  }
}
```

### Compression

Automatic gzip compression reduces bandwidth and enables larger payloads:

**Compression Behavior:**
- Triggered for messages > 1KB
- Uses `CompressionLevel.Optimal`
- Base64-encoded output
- Typically achieves 60-80% size reduction for JSON

**Example:**
```
Original:    15,234 bytes
Compressed:   3,456 bytes (77.3% reduction)
```

**Consumer Handling:**
```csharp
// Check ContentType header
if (contentType == "application/json+gzip")
{
    var compressedBytes = Convert.FromBase64String(message);
    using var inputStream = new MemoryStream(compressedBytes);
    using var gzipStream = new GZipStream(inputStream, CompressionMode.Decompress);
    using var reader = new StreamReader(gzipStream);
    var json = await reader.ReadToEndAsync();
}
```

---

## Performance Considerations

### Message Size Limits

| Platform | Limit | Compression Threshold | Behavior on Exceed |
|----------|-------|----------------------|-------------------|
| RabbitMQ | 128 MB | 1 KB | Error + Dead Letter |
| Azure Service Bus (Standard) | 256 KB | 1 KB | Auto-compress, then error |
| Azure Service Bus (Premium) | 100 MB | 1 KB | Auto-compress, then error |
| AWS SQS | 256 KB | 1 KB | Auto-compress, then error |

### Connection Pooling (RabbitMQ)

Trignis maintains a pool of RabbitMQ connections to minimize overhead:

```csharp
// Connection key: "host:port:virtualhost"
private readonly ConcurrentDictionary<string, IConnection> _rabbitConnections;
```

**Benefits:**
- Reduces connection establishment overhead
- Improves throughput
- Automatic cleanup on connection failure

### Throughput Optimization

**Recommendations:**
1. **Adjust Polling Interval**: Lower `PollingIntervalSeconds` for near-real-time updates
2. **Enable Batching**: Use `EnablePayloadBatching` for high-volume scenarios
3. **Tune Batch Size**: Adjust `MaxRecordsPerBatch` based on message size
4. **Monitor Circuit Breakers**: Ensure endpoints remain healthy

**Example Configuration:**
```json
{
  "ChangeTracking": {
    "GlobalSettings": {
      "PollingIntervalSeconds": 10,
      "MaxRecordsPerBatch": 500,
      "EnablePayloadBatching": true
    }
  }
}
```

---

## Monitoring & Health Checks

### Health Check Endpoints

Trignis provides REST endpoints for monitoring message queue connections:

#### Connection Health
```bash
GET http://localhost:2455/health/connections
```

**Response:**
```json
{
  "checkTime": "2025-01-15T10:30:00Z",
  "totalEndpoints": 3,
  "healthyEndpoints": 2,
  "unhealthyEndpoints": 1,
  "details": {
    "rabbitmq_production": {
      "isHealthy": true,
      "consecutiveFailures": 0,
      "lastFailureTime": null,
      "downtimeDuration": "00:00:00"
    },
    "azure_queue": {
      "isHealthy": false,
      "consecutiveFailures": 5,
      "lastFailureTime": "2025-01-15T10:25:00Z",
      "downtimeDuration": "00:05:00"
    }
  }
}
```

#### Dead Letter Statistics
```bash
GET http://localhost:2455/health/deadletters
```

**Response:**
```json
{
  "timestamp": "2025-01-15T10:30:00Z",
  "totalDeadLetters": 42,
  "last24Hours": 8,
  "last7Days": 15,
  "oldestEntry": "2024-12-20T14:30:00Z",
  "newestEntry": "2025-01-15T09:45:00Z"
}
```

### Logging

Trignis provides detailed logging for message queue operations:

**Successful Send:**
```
[INFO] [production] └─ [MQ] Exported to RabbitMQ exchange 'data-changes' (customers)
```

**Circuit Breaker Events:**
```
[WARN] Circuit breaker opened for 'rabbitmq_production' for 60s due to: Connection refused
[INFO] Circuit breaker reset for 'rabbitmq_production'
```

**Compression:**
```
[DEBUG] Compressed message from 15234 to 3456 bytes (77.30% reduction)
```

**Dead Letter:**
```
[WARN] Saved dead letter for Customers (PrimaryDB): Message size exceeds limit
```

---

## Troubleshooting

### Common Issues

#### Connection Refused (RabbitMQ)

**Symptom:**
```
Failed to send to RabbitMQ (Host: rabbitmq.example.com, CorrelationId: ...): Connection refused
```

**Solutions:**
1. Verify RabbitMQ server is running: `rabbitmqctl status`
2. Check hostname and port configuration
3. Verify firewall rules allow port 5672 (or 5671 for TLS)
4. Test connectivity: `telnet rabbitmq.example.com 5672`

#### Authentication Failed (Azure Service Bus)

**Symptom:**
```
Failed to send to Azure Service Bus: Unauthorized access. 'Send' claim(s) are required
```

**Solutions:**
1. Verify connection string includes `SharedAccessKey`
2. Ensure policy has Send permissions
3. Check connection string format
4. Regenerate access key if compromised

#### Message Size Exceeded

**Symptom:**
```
Message size (450000 bytes) exceeds Azure Service Bus limit (256000 bytes) even after compression
```

**Solutions:**
1. Enable batching to split large payloads
2. Reduce `MaxRecordsPerBatch` setting
3. Upgrade to Azure Service Bus Premium tier
4. Implement message splitting logic in stored procedure

#### Circuit Breaker Stuck Open

**Symptom:**
```
Circuit breaker open for endpoint 'aws_sqs_production'
```

**Solutions:**
1. Check dead letter queue for error details
2. Verify endpoint credentials and permissions
3. Restart Trignis service to reset circuit breakers
4. Review health check endpoint for failure patterns

### Debug Mode

Enable verbose logging for troubleshooting:

**appsettings.json:**
```json
{
  "Serilog": {
    "MinimumLevel": {
      "Default": "Debug",
      "Override": {
        "Trignis.MicrosoftSQL.Services.MessageQueueService": "Debug"
      }
    }
  }
}
```

---

## Best Practices

### Security

1. **Encrypt Sensitive Data**: Use `PWENC:` prefix for passwords and connection strings
2. **Use IAM Roles**: Prefer IAM roles over explicit credentials for AWS
3. **Least Privilege**: Grant minimum required permissions to message queue accounts
4. **Rotate Credentials**: Regularly rotate passwords and access keys
5. **Network Isolation**: Use VNets, VPCs, or private endpoints where possible

### Reliability

1. **Monitor Dead Letters**: Regularly check dead letter queue statistics
2. **Set Alerts**: Configure alerts for circuit breaker opens and dead letter thresholds
3. **Test Failover**: Periodically test circuit breaker behavior
4. **Validate Messages**: Ensure stored procedures return valid JSON structure
5. **Retention Policies**: Configure appropriate message retention periods

### Performance

1. **Tune Polling**: Balance latency vs. load with `PollingIntervalSeconds`
2. **Enable Batching**: Use batching for high-volume scenarios
3. **Connection Pooling**: Let Trignis handle connection pooling (RabbitMQ)
4. **Message Size**: Keep messages small when possible
5. **Monitoring**: Track message throughput and queue depths

### Configuration Management

1. **Environment Separation**: Use separate queues/topics for dev/staging/prod
2. **Naming Conventions**: Use consistent naming for queues and exchanges
3. **Version Control**: Store configurations in version control
4. **Documentation**: Document routing keys and message contracts
5. **Testing**: Test message queue configurations before production deployment

### Example Production Configuration

```json
{
  "ChangeTracking": {
    "GlobalSettings": {
      "PollingIntervalSeconds": 30,
      "MaxRecordsPerBatch": 500,
      "EnablePayloadBatching": true,
      "RetryCount": 3,
      "RetryDelaySeconds": 5,
      "DeadLetterMonitorEnabled": true,
      "DeadLetterThreshold": 100,
      "HealthCheckEnabled": true
    },
    "ApiEndpoints": [
      {
        "Key": "rabbitmq_prod_customers",
        "MessageQueueType": "RabbitMQ",
        "MessageQueue": {
          "HostName": "rabbitmq.prod.example.com",
          "Port": 5672,
          "VirtualHost": "/production",
          "Username": "trignis_prod",
          "Password": "PWENC:AQAAANCMnd8BFdERjHoAwE/Cl+sBAAAA...",
          "Exchange": "db-changes",
          "RoutingKey": "sql.customers"
        }
      },
      {
        "Key": "azure_prod_orders",
        "MessageQueueType": "AzureServiceBus",
        "MessageQueue": {
          "ConnectionString": "PWENC:AQAAANCMnd8BFdERjHoAwE/Cl+sBAAAA...",
          "TopicName": "order-changes"
        }
      },
      {
        "Key": "aws_prod_inventory",
        "MessageQueueType": "AWSSQS",
        "MessageQueue": {
          "QueueUrl": "https://sqs.us-east-1.amazonaws.com/123456789012/inventory-changes-prod",
          "Region": "us-east-1"
        }
      }
    ]
  }
}
```

---

## Additional Resources

- [[RabbitMQ Documentation](https://www.rabbitmq.com/documentation.html)](https://www.rabbitmq.com/documentation.html)
- [[Azure Service Bus Documentation](https://learn.microsoft.com/en-us/azure/service-bus-messaging/)](https://learn.microsoft.com/en-us/azure/service-bus-messaging/)
- [[AWS SQS Documentation](https://docs.aws.amazon.com/sqs/)](https://docs.aws.amazon.com/sqs/)
- [[Trignis GitHub Repository](https://github.com/melosso/trignis)](https://github.com/melosso/trignis)
- [[Polly Circuit Breaker](https://github.com/App-vNext/Polly#circuit-breaker)](https://github.com/App-vNext/Polly#circuit-breaker)