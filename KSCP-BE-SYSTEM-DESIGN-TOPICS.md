# System Design Topics for KSCP-BE Project

## Overview

This document outlines the system design topics you need to study to effectively explain the KSCP-BE architecture in interviews. Topics are organized by relevance to this project.

---

## 1. Database Design (Critical - Used Extensively)

### Topics to Study

| Topic | Relevance to KSCP-BE | Study Resources |
|-------|---------------------|-----------------|
| **NoSQL vs SQL** | MongoDB chosen over RDBMS for flexible schema | Designing Data-Intensive Applications |
| **Document Modeling** | Device, License, User documents with nested objects | MongoDB Documentation |
| **Embedding vs Referencing** | Device contains LicenseInformation embedded | MongoDB Schema Design |
| **Indexing Strategies** | Compound indexes for device/license queries | MongoDB Indexes |
| **Data Partitioning** | Customer ID based partitioning | Sharding Patterns |
| **CSFLE (Client-Side Field Level Encryption)** | PII encryption for device country, license owner | MongoDB CSFLE Docs |

### Key Concepts to Master

```
Document Design Pattern in KSCP-BE:
┌─────────────────────────────────────────────────────────────┐
│ KcpDevice Document                                          │
├─────────────────────────────────────────────────────────────┤
│ {                                                           │
│   "_id": "device-123",                                      │
│   "deviceIdentifier": "IMEI123456",                         │
│   "state": "Active",                                        │
│   "customerInformation": {           ← Embedded document     │
│     "customerId": "cust-001",                               │
│     "customerName": "Acme Corp"                             │
│   },                                                        │
│   "licenseInformation": {           ← Embedded for fast read│
│     "licenseId": 123,                                        │
│     "licenseKey": "KEY-ABC",                                │
│     "coverage": "Premium"                                    │
│   },                                                        │
│   "deviceInformation": {...},                               │
│   "encryptedDeviceCountry": "encrypted..."  ← CSFLE field   │
│ }                                                           │
└─────────────────────────────────────────────────────────────┘
```

### Interview Questions

1. **Why MongoDB over PostgreSQL for this project?**
   - Flexible schema for device attributes (different SKUs have different fields)
   - Horizontal scaling for millions of devices
   - Nested documents reduce joins (device + license info in one read)
   - CSFLE support for encryption at rest

2. **How do you handle relationships in MongoDB?**
   - Embed for 1:1 and 1:few (device-license)
   - Reference for many:many (user-tenant)
   - Use `$lookup` for occasional joins

3. **What indexes did you create?**
   - Compound index: `{customerId: 1, state: 1}` for device list queries
   - Index: `{deviceIdentifier: 1}` for IMEI lookup
   - Index: `{licenseId: 1}` for license-device queries

---

## 2. Microservices Architecture (Critical - Core Pattern)

### Topics to Study

| Topic | Relevance to KSCP-BE | Study Resources |
|-------|---------------------|-----------------|
| **Service Decomposition** | Device, License, User as separate domains | Building Microservices - Sam Newman |
| **Service Communication** | REST for sync, Kafka for async | Martin Fowler's articles |
| **API Gateway Pattern** | Single entry point for all services | NGINX API Gateway docs |
| **Service Discovery** | Kubernetes service discovery | K8s Documentation |
| **Inter-Service Communication** | REST calls to AMS, KDMS, LMS | Spring Cloud OpenFeign |
| **Database per Service** | Each service has its own DB | Microservices Patterns |

### Key Concepts to Master

```
Microservices Communication in KSCP-BE:

┌─────────────────────────────────────────────────────────────────┐
│                    Synchronous Communication                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   KSCP-BE ──────REST──────▶ AMS (User Management)              │
│            ──────REST──────▶ KDMS (Device Management)           │
│            ──────REST──────▶ LMS (License Management)           │
│            ──────REST──────▶ Device Registry                    │
│                                                                 │
│   Considerations:                                               │
│   - Timeout configuration (5-30 seconds)                        │
│   - Retry with exponential backoff                              │
│   - Circuit breaker for failure handling                        │
│   - Request/response logging                                   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                   Asynchronous Communication                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   KSCP-BE ──────Kafka──────▶ User Events (register, update)    │
│            ◀──────Kafka────── Device Events (upload, delete)   │
│            ──────Kafka──────▶ Activity Logs                     │
│                                                                 │
│   Considerations:                                               │
│   - At-least-once delivery                                      │
│   - Idempotent consumers                                        │
│   - Dead letter queue for failures                             │
│   - Consumer group for scaling                                  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Interview Questions

1. **Why microservices over monolith?**
   - Independent scaling (device service needs more instances)
   - Team autonomy (different teams own different services)
   - Technology flexibility (different services can use different tech)
   - Fault isolation (one service failure doesn't bring down all)

2. **How do services discover each other?**
   - Kubernetes service discovery (DNS-based)
   - Service names resolve to cluster IPs
   - Load balancing handled by K8s

3. **How do you handle service failures?**
   - Circuit breaker (Resilience4j)
   - Retry with backoff
   - Fallback responses
   - Health checks and auto-restart

---

## 3. Event-Driven Architecture (Critical - Kafka Based)

### Topics to Study

| Topic | Relevance to KSCP-BE | Study Resources |
|-------|---------------------|-----------------|
| **Apache Kafka Fundamentals** | Topics, partitions, consumer groups | Kafka: The Definitive Guide |
| **Event Sourcing** | Activity logs as source of truth | Martin Fowler's Event Sourcing |
| **Pub/Sub Pattern** | Device events, user events | Enterprise Integration Patterns |
| **Message Ordering** | Partition key by customerId | Kafka Partitioning |
| **At-Least-Once Delivery** | Idempotent event handlers | Kafka Consumer Config |
| **Dead Letter Queue** | Failed message handling | Error Handling Patterns |

### Key Concepts to Master

```
Kafka Event Flow in KSCP-BE:

┌─────────────────────────────────────────────────────────────────┐
│                     Kafka Topics                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────┐    ┌─────────────────┐                   │
│  │ User Events     │    │ Device Events    │                   │
│  │ Topic           │    │ Topic            │                   │
│  └────────┬────────┘    └────────┬────────┘                   │
│           │                      │                             │
│           ▼                      ▼                             │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │              KSCP-BE Event Handlers                      │   │
│  │  ┌─────────────────┐  ┌─────────────────┐              │   │
│  │  │ registerUser    │  │ deviceSync      │              │   │
│  │  │ amsUpdateUser    │  │ processUpload   │              │   │
│  │  │ amsDeleteUser    │  │ deleteDevice    │              │   │
│  │  └─────────────────┘  └─────────────────┘              │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  Key Design Decisions:                                          │
│  - Partition key: customerId (ensures ordering per customer)   │
│  - Consumer group: kscp-consumers (parallel processing)        │
│  - Offset commit: manual (after successful processing)         │
│  - Retry: 3 attempts then DLQ                                  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Interview Questions

1. **Why Kafka over REST for some operations?**
   - Decoupling (services don't need to know about each other)
   - Reliability (messages persist even if consumer is down)
   - Scalability (add more consumers to handle load)
   - Async processing (don't block user on background tasks)

2. **How do you ensure message ordering?**
   - Partition key = customerId
   - All messages for a customer go to same partition
   - Single consumer per partition maintains order

3. **What happens if a message fails?**
   - Retry 3 times with backoff
   - Send to Dead Letter Queue (DLQ)
   - Alert team for manual investigation
   - Consumer continues processing other messages

---

## 4. Caching Strategies (Medium Priority)

### Topics to Study

| Topic | Relevance to KSCP-BE | Study Resources |
|-------|---------------------|-----------------|
| **Cache-Aside Pattern** | Secrets Manager caching | Redis Documentation |
| **TTL-based Expiration** | Secret rotation | Cache Invalidation |
| **Local vs Distributed Cache** | In-memory vs Redis | Cache Patterns |

### Key Concepts

```
Caching in KSCP-BE:

┌─────────────────────────────────────────────────────────────────┐
│ AWS Secrets Manager Caching                                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Application ──────▶ Cache (TTL: 1 hour) ──────▶ Hit ──▶ Return │
│                           │                                     │
│                           ▼ Miss                                │
│                     AWS Secrets Manager                         │
│                           │                                     │
│                           ▼                                     │
│                       Cache it                                  │
│                                                                 │
│  Why cache?                                                     │
│  - Reduce API calls to Secrets Manager                         │
│  - Reduce latency (local cache vs network call)                │
│  - Cost savings (fewer API calls)                               │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 5. Security Architecture (Critical - Enterprise Requirement)

### Topics to Study

| Topic | Relevance to KSCP-BE | Study Resources |
|-------|---------------------|-----------------|
| **JWT Authentication** | Token-based auth via AMS | JWT.io |
| **RBAC (Role-Based Access Control)** | Admin, Asset Manager roles | NIST RBAC Guide |
| **Multi-tenancy** | Customer data isolation | Multi-tenant Architecture |
| **Encryption at Rest** | MongoDB CSFLE | MongoDB Security |
| **Encryption in Transit** | TLS for all communication | TLS/SSL Basics |
| **Secrets Management** | AWS Secrets Manager | AWS Security Blog |

### Key Concepts

```
Security Layers in KSCP-BE:

┌─────────────────────────────────────────────────────────────────┐
│ Layer 1: Authentication (JWT)                                  │
├─────────────────────────────────────────────────────────────────┤
│  Request ──▶ API Gateway ──▶ Validate JWT ──▶ Extract User     │
│              │                                                  │
│              └──▶ Invalid JWT? Return 401 Unauthorized         │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│ Layer 2: Authorization (RBAC)                                   │
├─────────────────────────────────────────────────────────────────┤
│  User Role ──▶ Check Permission ──▶ Allow/Deny                 │
│                                                                 │
│  Roles:                                                         │
│  - SUPER_ADMIN: Full access                                    │
│  - ASSET_MANAGER: Device/License operations                    │
│  - VIEWER: Read-only access                                    │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│ Layer 3: Data Isolation (Multi-tenancy)                        │
├─────────────────────────────────────────────────────────────────┤
│  Every query includes: customerId = current_user.customerId    │
│                                                                 │
│  db.devices.find({                                             │
│    customerId: "cust-001",  ← Tenant filter                     │
│    state: "Active"                                             │
│  })                                                             │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│ Layer 4: Data Encryption (CSFLE)                               │
├─────────────────────────────────────────────────────────────────┤
│  Sensitive Fields:                                              │
│  - deviceCountry (PII)                                         │
│  - licenseOwner (PII)                                          │
│                                                                 │
│  Encryption:                                                    │
│  - Client-side encryption before sending to MongoDB            │
│  - AWS KMS for key management                                  │
│  - Automatic decryption on read                                │
└─────────────────────────────────────────────────────────────────┘
```

### Interview Questions

1. **How is multi-tenancy implemented?**
   - Customer ID in every document
   - Request context contains current user's customer ID
   - All queries filtered by customer ID
   - Indexes include customer ID for performance

2. **How do you handle PII data?**
   - MongoDB CSFLE for encryption at rest
   - Field-level encryption (only sensitive fields)
   - AWS KMS for key management
   - Transparent to application (auto encrypt/decrypt)

---

## 6. Scalability & High Availability (Medium Priority)

### Topics to Study

| Topic | Relevance to KSCP-BE | Study Resources |
|-------|---------------------|-----------------|
| **Horizontal Scaling** | Multiple KSCP-BE instances | Scalability Patterns |
| **Load Balancing** | Kubernetes Service load balancer | K8s Services |
| **Database Replication** | MongoDB replica sets | MongoDB Replication |
| **Read Replicas** | Secondary MongoDB for read queries | Read/Write Splitting |
| **Auto-scaling** | HPA in Kubernetes | K8s Autoscaling |

### Key Concepts

```
Scalability Architecture:

┌─────────────────────────────────────────────────────────────────┐
│                    Load Balancer (K8s Service)                 │
└───────────────────────────┬─────────────────────────────────────┘
                            │
            ┌───────────────┼───────────────┐
            ▼               ▼               ▼
     ┌──────────┐    ┌──────────┐    ┌──────────┐
     │ KSCP-BE  │    │ KSCP-BE  │    │ KSCP-BE  │
     │ Pod 1    │    │ Pod 2    │    │ Pod 3    │
     └────┬─────┘    └────┬─────┘    └────┬─────┘
          │               │               │
          └───────────────┼───────────────┘
                          │
              ┌───────────┴───────────┐
              ▼                       ▼
       ┌─────────────┐         ┌─────────────┐
       │  MongoDB    │         │  MongoDB    │
       │  Primary    │────────▶│  Secondary  │
       │  (Write)    │  Sync   │  (Read)     │
       └─────────────┘         └─────────────┘

Scaling Triggers:
- CPU > 70% → Add pod
- Memory > 80% → Add pod
- Request latency > 500ms → Add pod
```

---

## 7. Reliability & Resilience (Medium Priority)

### Topics to Study

| Topic | Relevance to KSCP-BE | Study Resources |
|-------|---------------------|-----------------|
| **Circuit Breaker** | External service calls | Resilience4j Docs |
| **Retry Pattern** | Transient failures | Retry Pattern |
| **Timeout Pattern** | Prevent hanging requests | Timeout Pattern |
| **Health Checks** | Liveness/Readiness probes | K8s Health Checks |
| **Graceful Degradation** | Fallback responses | Resilience Patterns |

### Key Concepts

```
Resilience Patterns:

┌─────────────────────────────────────────────────────────────────┐
│ Circuit Breaker Pattern                                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  States: CLOSED ──▶ OPEN ──▶ HALF_OPEN ──▶ CLOSED              │
│                                                                 │
│  ┌─────────┐    5 failures    ┌─────────┐                      │
│  │ CLOSED  │ ────────────────▶│  OPEN   │                      │
│  │ (Normal)│                   │ (Fail   │                      │
│  └─────────┘                   │  Fast)  │                      │
│       ▲                        └────┬────┘                      │
│       │                             │                           │
│       │ 1 success                   │ After 30s                 │
│       │                             ▼                           │
│  ┌────────────┐              ┌───────────┐                     │
│  │ HALF_OPEN  │◀─────────────│   Try 1    │                     │
│  │ (Testing)  │              │  request   │                     │
│  └────────────┘              └───────────┘                     │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│ Retry Pattern                                                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Attempt 1 ──▶ Fail ──▶ Wait 1s ──▶ Attempt 2                  │
│                                       │                         │
│                                       ▼                         │
│  Attempt 2 ──▶ Fail ──▶ Wait 2s ──▶ Attempt 3                  │
│                                       │                         │
│                                       ▼                         │
│  Attempt 3 ──▶ Fail ──▶ Give up ──▶ Fallback                   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 8. Batch Processing & Scheduling (Medium Priority)

### Topics to Study

| Topic | Relevance to KSCP-BE | Study Resources |
|-------|---------------------|-----------------|
| **Cron Expressions** | Scheduled jobs | Cron Documentation |
| **Distributed Locks** | Prevent duplicate job execution | Distributed Locking |
| **Job Idempotency** | Safe re-execution | Idempotency Patterns |
| **Error Handling** | Job failure recovery | Batch Processing Patterns |

### Key Concepts

```
Batch Job Design:

┌─────────────────────────────────────────────────────────────────┐
│ Scheduled Jobs in KSCP-BE                                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │ Job: License Expiry Check                                │   │
│  │ Schedule: 0 0 2 * * ? (Daily 2:00 AM UTC)                │   │
│  │ Logic:                                                    │   │
│  │   1. Find licenses where endDate < now                   │   │
│  │   2. Update status to EXPIRED                             │   │
│  │   3. Send notification to customer                        │   │
│  │   4. Log activity                                         │   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │ Job: Device Expiry Check                                 │   │
│  │ Schedule: 0 0 5 * * ? (Daily 5:00 AM UTC)                │   │
│  │ Logic:                                                    │   │
│  │   1. Find devices where endDate < now                    │   │
│  │   2. Update state to EXPIRED                              │   │
│  │   3. Deactivate from license (LMS call)                  │   │
│  │   4. Send notification                                    │   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                 │
│  Considerations:                                                │
│  - Only one instance runs at a time (distributed lock)         │
│  - Idempotent (safe to re-run)                                 │
│  - Logging for audit trail                                     │
│  - Alerting on failures                                        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 9. API Design (Medium Priority)

### Topics to Study

| Topic | Relevance to KSCP-BE | Study Resources |
|-------|---------------------|-----------------|
| **RESTful API Design** | All endpoints follow REST | REST API Tutorial |
| **API Versioning** | /v1/admin/devices | API Versioning |
| **Pagination** | Device list, license list | Pagination Patterns |
| **Filtering & Sorting** | Query parameters | API Design Patterns |
| **Error Handling** | Standard error responses | Problem Details (RFC 7807) |

### Key Concepts

```
API Design Patterns:

┌─────────────────────────────────────────────────────────────────┐
│ RESTful Endpoints                                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  GET    /v1/admin/devices/{id}     - Get device                │
│  POST   /v1/admin/devices          - List devices (with filter)│
│  DELETE /v1/admin/devices/{id}     - Delete device             │
│  POST   /v1/admin/devices/action/delete - Bulk delete         │
│                                                                 │
│  GET    /v1/admin/license/{key}    - Get license               │
│  POST   /v1/admin/license          - Register license          │
│  POST   /v1/admin/license/list     - List licenses            │
│  PUT    /v1/admin/license/transfer - Transfer license          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│ Pagination Pattern                                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Request:                                                       │
│  POST /v1/admin/devices                                         │
│  {                                                              │
│    "pageNum": 0,                                                │
│    "pageSize": 20,                                              │
│    "filters": {"state": "Active"},                             │
│    "sort": {"field": "createTime", "order": "DESC"}             │
│  }                                                              │
│                                                                 │
│  Response:                                                      │
│  {                                                              │
│    "data": [...],                                               │
│    "pagination": {                                              │
│      "pageNum": 0,                                              │
│      "pageSize": 20,                                            │
│      "totalElements": 150,                                      │
│      "totalPages": 8                                            │
│    }                                                            │
│  }                                                              │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 10. Monitoring & Observability (Low Priority)

### Topics to Study

| Topic | Relevance to KSCP-BE | Study Resources |
|-------|---------------------|-----------------|
| **Logging** | Structured logging, correlation IDs | Log Aggregation |
| **Metrics** | Prometheus, StatsD | Observability |
| **Tracing** | Distributed tracing | OpenTelemetry |
| **Alerting** | Alert rules, escalation | Alerting Best Practices |

---

## Study Priority Matrix

| Priority | Topic | Time to Spend |
|----------|-------|---------------|
| **P0 (Critical)** | Database Design (MongoDB) | 2-3 days |
| **P0 (Critical)** | Microservices Architecture | 2-3 days |
| **P0 (Critical)** | Event-Driven Architecture (Kafka) | 2-3 days |
| **P0 (Critical)** | Security Architecture | 1-2 days |
| **P1 (High)** | Scalability & HA | 1 day |
| **P1 (High)** | Reliability Patterns | 1 day |
| **P2 (Medium)** | Caching | 0.5 day |
| **P2 (Medium)** | Batch Processing | 0.5 day |
| **P2 (Medium)** | API Design | 0.5 day |
| **P3 (Low)** | Monitoring | 0.5 day |

---

## Recommended Books & Resources

### Books
1. **Designing Data-Intensive Applications** - Martin Kleppmann (Must read)
2. **Building Microservices** - Sam Newman
3. **Kafka: The Definitive Guide** - Neha Narkhede
4. **MongoDB: The Definitive Guide** - Shannon Bradshaw

### Online Resources
1. [System Design Primer](https://github.com/donnemartin/system-design-primer)
2. [MongoDB University](https://university.mongodb.com/)
3. [Confluent Kafka Tutorials](https://developer.confluent.io/)
4. [AWS Architecture Center](https://aws.amazon.com/architecture/)

### Practice
1. Draw system diagrams for KSCP-BE components
2. Explain trade-offs for design decisions
3. Practice whiteboarding the architecture
4. Prepare for "what if" scenarios (scale 10x, region failure, etc.)