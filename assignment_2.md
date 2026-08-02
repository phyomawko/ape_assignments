# High-Level Design for the Score Entry System on AWS

**Status:** Proposed

---

# Context

Operation Chaos is a real-time SRE challenge game. This assessment focuses on the **Score Entry System**, which consists of two services:

- **Service A – Score Ingest API**
  - TypeScript WebSocket application.
  - Accepts WebSocket connections from clients.
  - Receives score events.
  - Publishes events to Redis Streams.
  - Broadcasts score updates back to connected clients.

- **Service B – Redis**
  - Self-managed Redis running on Amazon EC2.
  - Acts as the communication layer between score ingestion and broadcasting.

## Constraints

| Requirement | Value |
|-------------|-------|
| Baseline load | ~4,000 concurrent connections |
| Peak load | 50,000+ concurrent connections |
| Availability | 99.5% during match windows |
| Platform | Self-managed EC2 |
| Region | Single AWS Region |
| Availability Zones | Minimum 2 |
| Managed Databases | Not allowed |

## Assumptions

- Service A is stateless.
- Clients automatically reconnect if a WebSocket connection is lost.
- Score events are relatively small.
- Redis Streams can handle the expected event throughput.
- Redis data is stored in memory.
- Service A is the primary scaling bottleneck due to thousands of concurrent WebSocket connections.
- Redis can be vertically scaled when additional CPU or memory is required.

---

# Decision

## Service A

**Scaling Strategy:** Horizontal Scaling

Service A will run on multiple EC2 instances behind an Application Load Balancer (ALB). The instances are managed by an Auto Scaling Group and distributed across two Availability Zones.

### EC2 Selection

- **Instance Family:** Compute Optimized
- **Instance Type:** `c7i-flex.large`

### Why c7i-flex.large?

The workload mainly performs:

- Managing thousands of WebSocket connections
- Processing score events
- JSON serialization/deserialization
- Publishing events to Redis
- Network I/O

The application requires more CPU performance than memory, making the Compute Optimized family a good fit. The smaller instance size also reduces infrastructure cost while allowing horizontal scaling through Auto Scaling.

---

## Service B

**Scaling Strategy:** Vertical Scaling

Redis will run on a single EC2 instance located in a private subnet.

### EC2 Selection

- **Instance Family:** Memory Optimized
- **Instance Type:** `r7i.xlarge`

### Why r7i.xlarge?

Redis stores all active data in memory.

The Memory Optimized family provides:

- More memory for Redis Streams
- Better performance for in-memory workloads
- Lower cost than larger R-series instances while leaving room for future vertical scaling.

When Redis requires additional capacity, the EC2 instance can be replaced with a larger R7i instance.

---

## Load Balancer Decision

### Selected

**Application Load Balancer (ALB)**

### Why ALB?

- Supports HTTP/HTTPS and WebSocket connections.
- Performs Layer 7 routing.
- Supports health checks.
- Integrates directly with Auto Scaling Groups.
- Can easily support additional HTTP services in the future.

### Rejected Alternative

**Network Load Balancer (NLB)**

NLB supports TCP and WebSocket traffic and offers lower latency and static IP addresses.

However, it operates at Layer 4 and does not provide application-layer routing features.

Since Service A is an HTTP/WebSocket application, ALB is the better fit.

---

# Options Considered

## Service A

### Option 1 – Horizontal Scaling (Selected)

**Advantages**

- Handles increasing WebSocket connections.
- Supports Auto Scaling.
- Reduces the impact of a single EC2 failure.
- Supports deployment across multiple Availability Zones.

**Disadvantages**

- More EC2 instances to manage.
- Existing WebSocket connections are lost if an instance fails and clients must reconnect.

---

### Option 2 – Vertical Scaling (Rejected)

Run Service A on one large EC2 instance.

**Advantages**

- Simpler deployment.
- Fewer servers to manage.

**Disadvantages**

- Single point of failure.
- Difficult to support 50,000+ concurrent connections.
- Scaling requires resizing the instance.
- Larger failure impact.

---

## Service B

### Option 1 – Vertical Scaling (Selected)

Run Redis on one memory-optimized EC2 instance.

**Advantages**

- Simple architecture.
- Easy Redis Stream management.
- No data partitioning.
- Lower operational complexity.

**Disadvantages**

- Single point of failure.
- Vertical scaling requires replacing the EC2 instance.
- Maximum capacity is limited by the largest EC2 instance.

---

### Option 2 – Horizontal Scaling (Rejected)

Deploy Redis Cluster with multiple shards.

**Advantages**

- Higher total CPU and memory.
- Better scalability.
- Higher throughput.
- Auto scaling without human intervention

**Disadvantages**

- More complex architecture.
- Requires data sharding.
- More difficult Redis Stream management.
- Increased operational overhead.
- Redis is stateful service.

---

# Consequences

## Benefits

- Service A scales automatically according to client demand.
- Compute-optimized instances improve cost efficiency.
- Redis remains simple to operate.
- Architecture is easy to understand and maintain.
- ALB distributes traffic across healthy Service A instances.

## Costs

- Redis is a single point of failure.
- Redis cannot scale horizontally without redesign.
- Vertical scaling Redis requires replacing the EC2 instance.
- Clients must reconnect if a Service A instance fails.
- Multiple Service A instances increase monitoring and operational effort.

---

# 5. AWS Architecture Diagram

The architecture consists of:

- Clients connect through an Application Load Balancer.
- The ALB distributes WebSocket traffic to Service A EC2 instances.
- Service A runs in an Auto Scaling Group across two Availability Zones.
- Redis runs on a single memory-optimized EC2 instance inside a private subnet.
- Service A publishes score events to Redis Streams.

![AWS Architecture]
![alt text](<architecture diagram for websocket.drawio.png>)

**Components**

- Amazon VPC
- Application Load Balancer
- Auto Scaling Group
- Two Availability Zones
- Public Subnets
- Service A EC2 instances (`c7i-flex.large`)
- Private Subnet
- Redis EC2 instance (`r7i.xlarge`)