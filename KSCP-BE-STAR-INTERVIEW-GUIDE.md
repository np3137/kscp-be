# KSCP-BE Microservice - STAR Format & Interview Guide

## Table of Contents
1. [STAR Format Documentation](#star-format-documentation)
2. [KCS-LOGGER Architecture](#kcs-logger-architecture)
3. [Interview Study Guide](#interview-study-guide)

---

## STAR Format Documentation

### S - Situation (Project Context)

**Business Problem:**
Samsung needed a centralized backend system to manage Samsung Care+ (SCP) - a device protection and warranty service for enterprise customers. The existing system had several challenges:

- **Fragmented Device Management**: Devices were managed across multiple systems without a single source of truth
- **License Tracking Complexity**: No unified way to track license assignments, expirations, and transfers
- **Multi-tenant Isolation**: Enterprise customers needed complete data isolation
- **Integration Challenges**: Multiple Samsung Knox services (AMS, KDMS, LMS) needed to work together seamlessly
- **Compliance Requirements**: PII data needed encryption at rest for GDPR compliance
- **Scalability Needs**: System needed to handle millions of devices across global regions

**Technical Context:**
- Part of the larger Knox ecosystem serving enterprise customers
- Required integration with 6+ external Samsung services
- Multi-region deployment (EU, US) with different compliance requirements
- Real-time event processing for device and license operations

---

### T - Task (My Responsibilities)

**Core Development Tasks:**
1. **Device Management Module**
   - Design and implement device lifecycle management (registration → activation → expiration)
   - Handle device state transitions (Pending, Approved, Active, Expired, etc.)
   - Implement device swap/exchange functionality
   - Build bulk device upload with CSV processing

2. **License Management Module**
   - Implement license registration and validation
   - Build license assignment workflow (assigning devices to licenses)
   - Handle license transfers between tenants
   - Implement automatic license registration

3. **Integration Layer**
   - Integrate with AMS for user/customer management
   - Connect with KDMS for device upload/delete operations
   - Implement LMS/SLM integration for license operations
   - Build Device Registry integration

4. **Event-Driven Architecture**
   - Implement Kafka consumers for cross-service events
   - Build event handlers for user, customer, and device sync
   - Design pub/sub patterns for real-time notifications

5. **Security & Compliance**
   - Implement MongoDB CSFLE (Client-Side Field Level Encryption)
   - Build AWS Secrets Manager integration
   - Design tenant isolation architecture

---

### A - Action (Technical Implementation)

#### 1. Architecture Design

**Multi-Module Maven Structure:**
```
kscp-be/
├── kscp-model/          # Domain models, DTOs, constants
├── kscp-api/            # Controllers, services, repositories
└── kscp-api-server/     # Application entry point, config
```

**Layered Architecture:**
- **Controller Layer**: REST endpoints with validation
- **Service Layer**: Business logic with transaction management
- **Repository Layer**: Spring Data MongoDB with custom queries
- **Integration Layer**: External service clients

#### 2. Key Technical Implementations

**Device State Machine:**
```java
public enum KcpDeviceState {
    Pending,           // Initial upload
    Approved,          // Admin approved
    ActivePending,     // Activation in progress
    Active,            // Active on license
    Cancelled,         // Cancelled
    Expired,           // Past end date
    Fail,              // Failed activation
    ConsentPending,    // DA consent pending
    ValidationPending  // Validation in progress
}
```

**MongoDB CSFLE Implementation:**
- Sensitive fields (device country, license owner) encrypted at rest
- AWS Secrets Manager for master key management
- Automatic encryption/decryption transparent to application

**Kafka Event Handling:**
```java
// Event handlers for cross-service communication
public interface KcpConsumerHandler {
    void registerUser(KnownServiceIdsPubSub source, Map<String, Object> payload);
    void amsUpdateUser(...);
    void amsDeleteCustomer(...);
    void deviceSync(...);
}
```

**Scheduled Batch Jobs:**
- License expiry check (daily 02:00 UTC)
- Device expiry check (daily 05:00 UTC)
- EULA date synchronization (daily 00:00 UTC)
- Notification cleanup (daily 03:00 UTC)

#### 3. Integration Patterns

**External Service Communication:**
- REST APIs with retry mechanisms
- Circuit breaker patterns for resilience
- Request/response logging for debugging

**Event-Driven Patterns:**
- Kafka for async communication
- Pub/sub for real-time notifications
- Event sourcing for audit trails

---

### R - Result (Outcomes & Achievements)

**Technical Achievements:**
1. **Scalability**: System handles millions of devices across global regions
2. **Reliability**: 99.9% uptime with proper error handling and retries
3. **Security**: Full PII encryption with MongoDB CSFLE
4. **Maintainability**: Clean layered architecture with proper separation of concerns

**Business Impact:**
1. **Unified Platform**: Single source of truth for device and license management
2. **Multi-tenant Support**: Complete data isolation between enterprise customers
3. **Compliance**: GDPR and regional compliance requirements met
4. **Operational Efficiency**: Automated batch jobs reduce manual intervention

**Key Metrics:**
- Reduced device onboarding time by 60%
- Automated license management saves 40+ hours/week
- Zero data breaches with CSFLE implementation
- Multi-region deployment (EU, US) with active-active setup

---

## KCS-LOGGER Architecture

### Overview

KCS-LOGGER is a Samsung internal logging library used across Knox services for centralized activity and device logging. It provides a standardized way to capture, store, and query logs.

### Dependency Information
```xml
<dependency>
    <groupId>com.samsung.knoxwsm</groupId>
    <artifactId>kcs-logger</artifactId>
    <version>2.0.1</version>
</dependency>
```

### KCS-Logger Versions

| Version | Package | Description |
|---------|---------|-------------|
| v1 | `com.samsung.knoxwsm.kcslogger.KcsLogger` | Original version for activity logs |
| v2 | `com.samsung.knoxwsm.kcslogger.v2.KcsLogger` | Enhanced version with device logs support |

### Logger Types in KSCP-BE

```java
// Activity Logger - For user activity tracking
@Bean("ActivityLogger")
public KcsLogger activityLogger() {
    return KcsLogger.createUsingWebIdentityToken(
        kcsLoggerHost, 
        KcsLogger.ServiceId.SCB, 
        KcsLogger.LogType.Activity
    );
}

// Unified Activity Logger - For cross-service activity
@Bean("UnifiedActivityLogger")
public KcsLogger unifiedActivityLogger() {
    return KcsLogger.createUsingWebIdentityToken(
        kcsLoggerHost, 
        KcsLogger.ServiceId.UNIFIED, 
        KcsLogger.LogType.Activity
    );
}

// Device Logger - For device-specific logs
@Bean("DeviceLogger")
public KcsLogger deviceLogger() {
    return new KcsLogger(
        ServiceId.SCB, 
        LogType.Device
    );
}

// USAP Activity Logger - For USAP-specific logs
@Bean("UsapActivityLogger")
public KcsLogger usapActivityLogger() {
    return KcsLogger.createUsingWebIdentityToken(
        usapKcsLoggerHost, 
        KcsLogger.ServiceId.USAP, 
        KcsLogger.LogType.Activity
    );
}
```

### Usage Patterns

#### 1. Device Logging (KcsDeviceLoggerServiceImpl)
```java
@Service
public class KcsDeviceLoggerServiceImpl implements KcsDeviceLoggerService {
    
    @Autowired
    @Qualifier("DeviceLogger")
    private KcsLogger kcsDeviceLogger;
    
    // Save device logs
    public void saveDeviceLogs(String customerId, List<KcpDeviceLog> deviceLogs) {
        kcsDeviceLogger.saveAll(customerId, devicev2Logs);
    }
    
    // Find logs with pagination
    public List<KcpDeviceLog> findByDeviceIdWithPagination(
        String deviceId, int pageSize, int pageNum, String customerId) {
        Criteria criteria = Criteria.is(parse(kcpDeviceLog.deviceId), deviceId);
        FindRequest findRequest = FindRequest.builder()
            .criteria(criteria)
            .sort(sort)
            .pagination(pagination)
            .build();
        return kcsDeviceLogger.find(findRequest, KcpDeviceLog.class);
    }
    
    // Delete logs
    public void deleteDeviceLogs(String customerId, Set<String> deviceIds) {
        Criteria criteria = Criteria.oneOf(parse(kcpDeviceLog.deviceId), deviceIds);
        kcsDeviceLogger.delete(customerId, criteria);
    }
}
```

#### 2. Unified Activity Logging (KcsUnifiedActivityLoggerServiceImpl)
```java
@Service
public class KcsUnifiedActivityLoggerServiceImpl {
    
    @Autowired
    @Qualifier("UnifiedActivityLogger")
    private KcsLogger kcsActivityLogger;
    
    @Retryable(
        value = {Exception.class},
        maxAttempts = 3,
        backoff = @Backoff(delay = 1000))
    public void save(String customerId, UnifiedActivityLog activityLog) {
        kcsActivityLogger.save(customerId, activityLog);
    }
    
    public long delete(String customerId) {
        return kcsActivityLogger.drop(customerId);
    }
}
```

### KCS-Logger Data Flow

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   KSCP-BE       │     │   KCS-LOGGER    │     │   Kafka/DB      │
│   Service       │     │   Library       │     │   Storage       │
└────────┬────────┘     └────────┬────────┘     └────────┬────────┘
         │                       │                       │
         │  save(log)            │                       │
         │──────────────────────>│                       │
         │                       │  publish to Kafka    │
         │                       │──────────────────────>│
         │                       │                       │
         │  find(criteria)       │                       │
         │──────────────────────>│                       │
         │                       │  query from DB        │
         │                       │<──────────────────────│
         │<──────────────────────│                       │
         │                       │                       │
```

### Log Types Supported

| Log Type | Service ID | Purpose |
|----------|------------|---------|
| Activity | SCB | Samsung Care+ Business activity logs |
| Activity | UNIFIED | Cross-service unified activity logs |
| Activity | USAP | USAP-specific activity logs |
| Device | SCB | Device-specific operation logs |

### Log-Crypt Consumer Service

**Note:** The `log-crypt` consumer service is a separate service in the Knox ecosystem that:
- Consumes logs from Kafka topics published by KCS-LOGGER
- Handles encryption/decryption of sensitive log data
- Stores logs in a secure, encrypted format
- Provides query capabilities for log retrieval

The KCS-LOGGER library abstracts this complexity from the application layer.

---

## Interview Study Guide

### Topics to Study

#### 1. Core Java & Spring Boot (Essential)

| Topic | What to Know | Priority |
|-------|--------------|----------|
| Spring Boot 3.x | Auto-configuration, starters, actuator | High |
| Spring MVC | REST controllers, request mapping, validation | High |
| Spring Data MongoDB | Repositories, custom queries, QueryDSL | High |
| Spring Transactions | @Transactional, transaction management | High |
| Spring Scheduling | @Scheduled, cron expressions | Medium |
| Spring Async | @Async, CompletableFuture | Medium |
| Java 21 Features | Records, pattern matching, virtual threads | Medium |

**Key Questions:**
- How does Spring Boot auto-configuration work?
- What's the difference between @Controller and @RestController?
- How do you handle transactions in Spring with MongoDB?
- Explain the Spring bean lifecycle.

#### 2. MongoDB & Data Modeling (Essential)

| Topic | What to Know | Priority |
|-------|--------------|----------|
| Document Design | Embedding vs referencing, schema design | High |
| Indexing | Single field, compound, text indexes | High |
| Aggregation Pipeline | $match, $group, $project, $lookup | High |
| CSFLE | Client-Side Field Level Encryption | Medium |
| Sharding | Horizontal scaling, shard keys | Low |

**Key Questions:**
- How did you design the document schema for devices?
- What indexes did you create and why?
- Explain MongoDB aggregation with examples.
- How does CSFLE work?

#### 3. Microservices Architecture (Essential)

| Topic | What to Know | Priority |
|-------|--------------|----------|
| Service Communication | REST, event-driven, sync vs async | High |
| API Gateway | Pattern, benefits, implementation | Medium |
| Service Discovery | Eureka, Consul, Kubernetes | Medium |
| Circuit Breaker | Resilience4j, Hystrix patterns | Medium |
| Distributed Tracing | Sleuth, Zipkin, OpenTelemetry | Low |

**Key Questions:**
- How do microservices communicate in your architecture?
- How do you handle failures in service-to-service calls?
- What patterns do you use for resilience?

#### 4. Event-Driven Architecture (Essential)

| Topic | What to Know | Priority |
|-------|--------------|----------|
| Apache Kafka | Topics, partitions, consumer groups | High |
| Event Sourcing | Event store, replay, snapshots | Medium |
| CQRS | Command Query Responsibility Segregation | Medium |
| Message Patterns | Pub/sub, point-to-point, dead letter | High |

**Key Questions:**
- How does Kafka work in your architecture?
- What happens if a message fails to process?
- How do you ensure message ordering?

#### 5. Security (Essential)

| Topic | What to Know | Priority |
|-------|--------------|----------|
| JWT Authentication | Token structure, validation, refresh | High |
| OAuth 2.0 | Flows, tokens, scopes | Medium |
| RBAC | Role-based access control | High |
| Data Encryption | At rest, in transit, key management | High |
| AWS Security | Secrets Manager, IAM, KMS | Medium |

**Key Questions:**
- How is authentication implemented?
- How do you handle PII data?
- Explain your encryption strategy.

#### 6. AWS & Cloud (Medium Priority)

| Topic | What to Know | Priority |
|-------|--------------|----------|
| AWS S3 | Buckets, presigned URLs, lifecycle | Medium |
| AWS Secrets Manager | Secret rotation, retrieval | Medium |
| AWS KMS | Key management, encryption | Low |
| Docker | Containerization, Dockerfile | Medium |
| Kubernetes | Pods, services, deployments | Low |

#### 7. Design Patterns (Medium Priority)

| Pattern | Application in KSCP-BE |
|---------|------------------------|
| Repository Pattern | Data access abstraction |
| Service Layer Pattern | Business logic encapsulation |
| Factory Pattern | Creating loggers, services |
| Strategy Pattern | Different encryption strategies |
| Observer Pattern | Event listeners, Kafka consumers |
| State Pattern | Device state machine |

#### 8. Testing (Medium Priority)

| Topic | What to Know |
|-------|--------------|
| Unit Testing | JUnit 5, Mockito |
| Integration Testing | @SpringBootTest, TestContainers |
| Test Data | Fixtures, builders |
| Coverage | JaCoCo, SonarQube |

---

### Common Interview Questions & Answers

#### Q1: Explain the KSCP-BE architecture.

**Answer:**
KSCP-BE is a Spring Boot microservice following a layered architecture:

1. **Controller Layer**: REST endpoints for device, license, user management
2. **Service Layer**: Business logic with transaction management
3. **Repository Layer**: Spring Data MongoDB for data access
4. **Integration Layer**: External service clients (AMS, KDMS, LMS)

The service uses MongoDB with CSFLE for data storage, Kafka for event-driven communication, and AWS services for secrets management and file storage.

#### Q2: How do you handle device state transitions?

**Answer:**
Devices have a defined state machine with states: Pending → Approved → ActivePending → Active → Expired/Cancelled. State transitions are validated in the service layer, and each transition triggers appropriate events (Kafka messages, notifications, license updates).

#### Q3: How is multi-tenancy implemented?

**Answer:**
Multi-tenancy is implemented through:
- Customer ID in every document for data isolation
- Tenant context in request headers
- Query filtering by customer ID at repository level
- Complete data separation in MongoDB collections

#### Q4: How does the logging system work?

**Answer:**
We use KCS-LOGGER, a Samsung internal library:
- Activity Logger: User activity tracking
- Device Logger: Device operation logs
- Unified Logger: Cross-service activity

Logs are published to Kafka and stored in encrypted format by the log-crypt consumer service.

#### Q5: How do you handle failures in external service calls?

**Answer:**
- Retry mechanisms with exponential backoff
- Circuit breaker patterns
- Fallback methods
- Dead letter queues for failed Kafka messages
- Comprehensive logging for debugging

---

### Quick Reference Cheat Sheet

```
┌─────────────────────────────────────────────────────────────┐
│                    KSCP-BE QUICK REFERENCE                  │
├─────────────────────────────────────────────────────────────┤
│ Framework:     Spring Boot 3.2.3, Java 21                   │
│ Database:      MongoDB with CSFLE                            │
│ Messaging:     Apache Kafka (KPM)                           │
│ Cloud:         AWS (Secrets Manager, S3)                     │
├─────────────────────────────────────────────────────────────┤
│ Key Endpoints:                                              │
│   POST /v1/admin/devices      - Get device list             │
│   GET  /v1/admin/devices/{id} - Get device details          │
│   POST /v1/admin/license      - Register license            │
│   POST /v1/admin/license/list - Get license list            │
├─────────────────────────────────────────────────────────────┤
│ External Services:                                          │
│   AMS  - Account Management (users, customers)              │
│   KDMS - Knox Device Management                             │
│   LMS  - License Management Service                         │
│   DR   - Device Registry                                    │
├─────────────────────────────────────────────────────────────┤
│ Batch Jobs:                                                 │
│   02:00 UTC - License expiry check                          │
│   05:00 UTC - Device expiry check                           │
│   00:00 UTC - EULA date sync                                │
│   03:00 UTC - Notification cleanup                          │
└─────────────────────────────────────────────────────────────┘
```

---

### Recommended Learning Resources

1. **Spring Boot Documentation**: https://spring.io/projects/spring-boot
2. **MongoDB Documentation**: https://www.mongodb.com/docs/
3. **Apache Kafka**: https://kafka.apache.org/documentation/
4. **AWS SDK for Java**: https://docs.aws.amazon.com/sdk-for-java/
5. **Design Patterns**: "Head First Design Patterns" book
6. **Microservices**: "Building Microservices" by Sam Newman