# KSCP-BE (Samsung Care Plus Backend) Architecture

## Overview

KSCP-BE is a Spring Boot-based microservice that powers the Samsung Care Plus (SCP) business platform. It provides device management, license management, and customer association capabilities for Samsung's warranty and protection services.

## Technology Stack

| Component | Technology |
|-----------|------------|
| **Framework** | Spring Boot 3.2.3 |
| **Java Version** | Java 21 |
| **Database** | MongoDB (with Client-Side Field Level Encryption) |
| **Messaging** | Apache Kafka (via KPM - Knox Platform Messaging) |
| **Cloud Platform** | AWS (Secrets Manager, S3) |
| **API Documentation** | OpenAPI/Swagger |
| **Build Tool** | Maven |
| **Containerization** | Docker |

## Module Structure

The project follows a multi-module Maven structure:

```
kscp-be/
├── kscp-model/          # Domain models, documents, DTOs, constants
├── kscp-api/            # Controllers, services, repositories, business logic
├── kscp-api-server/     # Application entry point, configuration
└── doc/                 # Documentation and migration scripts
```

### Module Descriptions

#### 1. kscp-model
- **Document Classes**: MongoDB document definitions (`KcpDevice`, `KcpLicense`, `KcpUser`, `KcpTenant`, etc.)
- **DTOs**: Request/Response models for API contracts
- **Constants**: Application-wide constants and enums
- **Common Utilities**: Shared utility classes

#### 2. kscp-api
- **Controllers**: REST API endpoints
- **Services**: Business logic layer
- **Repositories**: Data access layer (Spring Data MongoDB)
- **Integration Clients**: External service integrations

#### 3. kscp-api-server
- **Application Entry Point**: `KnoxSamsungCareApplication.java`
- **Configuration**: MongoDB, Kafka, Feature Flags
- **Properties**: Environment-specific configurations

## Architecture Layers

### 1. REST API Layer (Controllers)

| Controller | Base Path | Description |
|------------|-----------|-------------|
| `KcpDeviceController` | `/v1/admin/devices` | Device management operations |
| `KcpLicenseController` | `/v1/admin/license` | License management operations |
| `KcpUserController` | `/v1/admin/users` | User management |
| `KcpTenantController` | `/v1/admin/tenants` | Tenant management |
| `KcpAssociationController` | `/v1/admin/associations` | Reseller associations |
| `KcpDashboardController` | `/v1/admin/dashboard` | Dashboard statistics |
| `KcpNotificationController` | `/v1/admin/notifications` | User notifications |
| `KcpDirectAdminController` | `/v1/admin/directadmin` | Direct Admin operations |
| `KcpUploadController` | `/v1/admin/uploads` | Bulk upload operations |
| `KcpBatchController` | `/v1/admin/batch` | Batch job management |

### 2. Service Layer

#### Core Services
- **KcpDeviceService**: Device CRUD, state management, expiry handling
- **KcpLicenseService**: License registration, assignment, transfer
- **KcpUserService**: User management and authentication
- **KcpTenantService**: Tenant (customer) management

#### Integration Services
- **AmsService**: Account Management Service integration
- **KdiService**: Knox Device Integration (device verification)
- **KdmsService**: Knox Device Management Service
- **SlmLicenseService**: Samsung License Management
- **LmsService**: License Management Service V3
- **MspService**: Managed Service Provider integration

#### Supporting Services
- **KcpNotificationService**: User notification management
- **KcpEmailService**: Email notifications
- **KcpFileService**: File operations (CSV export/import)
- **KcpBatchService**: Batch job status management
- **KcpClaimService**: Claim data synchronization
- **KcpDashboardService**: Dashboard statistics aggregation
- **KcpDirectAdminService**: Direct Admin consent workflow

### 3. Repository Layer

Uses Spring Data MongoDB with custom query implementations:

- `KcpDeviceRepository` - Device documents
- `KcpLicenseRepository` - License documents
- `KcpUserRepository` - User documents
- `KcpTenantRepository` - Tenant documents
- `KcpNotificationRepository` - Notification documents
- `KcpAssociationRepository` - Association documents
- `KcpUploadRepository` - Upload batch documents
- `KcpBatchStatusRepository` - Batch job status
- `KcpClaimRepository` - Claim data

### 4. Data Layer

#### MongoDB Collections

| Collection | Description |
|------------|-------------|
| `kcp_device` | Device information (IMEI, serial, state, license) |
| `kcp_license` | License information (key, count, expiry) |
| `kcp_user` | User profiles and permissions |
| `kcp_tenant` | Customer/tenant information |
| `kcp_notification` | User notifications |
| `kcp_association` | Reseller associations |
| `kcp_upload` | Bulk upload tracking |
| `kcp_batch_status` | Batch job status |
| `kcp_claim` | Claim data |
| `kcp_invitation` | User invitations |
| `kcp_transfer` | License transfer records |

#### Client-Side Field Level Encryption (CSFLE)

Sensitive fields are encrypted at rest using MongoDB CSFLE:
- Device country information
- License owner information
- PII fields

## External Service Integrations

### 1. AMS (Account Management Service)
- User authentication and authorization
- Customer management
- Role-based access control

### 2. KDMS (Knox Device Management Service)
- Device upload notifications
- Device deletion events
- Device approval workflow

### 3. LMS/SLM (License Management)
- License validation
- License registration
- Device activation/deactivation
- License transfer

### 4. Device Registry
- Device registration
- Device information lookup

### 5. KDI (Knox Device Integration)
- Device verification
- Device information validation

## Event-Driven Architecture

### Kafka Integration (KPM - Knox Platform Messaging)

#### Published Events
- Device upload notifications
- Device deletion events
- License events
- Activity logs

#### Consumed Events
- User registration events
- User update/delete events
- Customer events
- Role changes
- Device sync events

### Event Handlers (KcpConsumerHandler)
- `registerUser` - New user registration
- `amsUpdateUser` - User profile updates
- `amsDeleteUser` - User deletion
- `amsUpdateUserRole` - Role changes
- `amsDeleteCustomer` - Customer deletion
- `deviceSync` - Device synchronization

## Scheduled Batch Jobs

| Job | Schedule | Description |
|-----|----------|-------------|
| License Expiry Check | Daily 02:00 UTC | Check and update expired licenses |
| Device Expiry Check | Daily 05:00 UTC | Check and update expired devices |
| EULA Date Sync | Daily 00:00 UTC | Synchronize EULA dates |
| Notification Cleanup | Daily 03:00 UTC | Remove read notifications |
| Claim Data Sync | Daily 01:00 UTC | Synchronize claim data |
| DA Consent Email | Daily 03:00 UTC | Send consent reminder emails |
| Device Monitor | Daily 00:00 UTC | Monitor devices requiring management |
| License Assignment Rate | Monthly | Check license assignment rate |

## Security

### Authentication & Authorization
- JWT-based authentication via AMS
- Role-based access control (RBAC)
- Tenant isolation

### Data Protection
- MongoDB CSFLE for sensitive fields
- AWS Secrets Manager for credentials
- Encrypted connections (TLS)

### API Security
- Request interceptors for authentication
- Input validation
- Rate limiting

## Deployment

### Docker
```bash
docker-compose -f config/docker-compose.yml up -d
```

### Health Checks
- Actuator endpoints: `/actuator/health`, `/actuator/prometheus`
- Liveness probe: `/actuator/health/liveness`
- Readiness probe: `/actuator/health/readiness`

### Monitoring
- Prometheus metrics
- StatsD integration
- Activity logging via KCS Logger

## API Endpoints Summary

### Device Management
- `POST /v1/admin/devices` - Get device list
- `GET /v1/admin/devices/{deviceId}` - Get device details
- `POST /v1/admin/devices/action/delete` - Delete devices
- `GET /v1/admin/devices/{deviceId}/log` - Get device logs

### License Management
- `GET /v1/admin/license/{licenseKey}` - Get license info
- `POST /v1/admin/license` - Register license
- `POST /v1/admin/license/list` - Get license list
- `DELETE /v1/admin/license/{licenseId}` - Delete license
- `PUT /v1/admin/license/transfer` - Process license transfer

### User Management
- User CRUD operations
- Role management
- Permission checks

### Dashboard
- Device statistics
- License statistics
- Coverage overview
- Claim status

## Diagrams

- [Detailed Architecture Diagram](./kscp-be-architecture.puml)
- [High-Level Architecture Diagram](./kscp-be-high-level-architecture.puml)

## Related Documentation

- [Assign License Flow](./assignlicenseflow.puml)
- [Device Swap Flow](./deviceSwap_option1.puml)