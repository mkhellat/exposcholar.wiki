# Architecture

This page describes the architecture of ExpoScholar, including system design, component structure, and data flow.

## System Architecture Overview

ExpoScholar follows a client-server architecture with offline-first mobile capabilities:

```
┌─────────────────┐         ┌─────────────────┐
│  Mobile Client  │◄────────┤  Django Server  │
│   (Flutter)     │  HTTP   │   (REST API)    │
└─────────────────┘         └─────────────────┘
       │                            │
       │                            │
   SQLite                      PostgreSQL
  (Local)                      (Production)
```

## Server Architecture

### Technology Stack

- **Framework:** Django 5.2
- **API:** Django REST Framework
- **Authentication:** JWT (JSON Web Tokens) via `rest_framework_simplejwt`
- **Database:** SQLite (development), PostgreSQL (production)
- **Cache:** Redis (production)
- **Payment Processors:** Stripe, PayPal

### Directory Structure

```
server/
├── apps/
│   ├── accounts/          # User authentication and management
│   ├── exposcholar/       # Core business logic (booths, items, orders)
│   ├── payments/          # Payment processing integration
│   └── website/           # Public-facing website
├── config/
│   └── settings/          # Environment-specific configuration
├── templates/             # HTML templates
└── static/                # Static files (CSS, images)
```

### Core Applications

**accounts:**
- User authentication and authorization
- Subscription management
- Payment integration
- Audit logging

**exposcholar:**
- Booth management
- Item management
- Order processing
- Category organization
- Marketplace functionality

**payments:**
- Stripe integration
- PayPal integration
- Webhook handling
- Payment processing

**website:**
- Public-facing pages
- Static asset serving
- Marketing content

## Mobile Architecture

### Technology Stack

- **Framework:** Flutter 3.38.3+
- **State Management:** Provider pattern
- **Local Storage:** SQLite via `sqflite`
- **Network:** HTTP client with connectivity monitoring
- **Media:** Camera and image picker plugins
- **Synchronization:** Custom sync engine with conflict resolution

### Directory Structure

```
mobile/
├── lib/
│   ├── models/            # Data models
│   ├── providers/         # State management (Provider pattern)
│   ├── screens/           # UI screens
│   ├── widgets/           # Reusable UI components
│   ├── utils/             # Utility functions
│   └── constants/         # Application constants
├── test/                  # Test suites
└── tools/                 # Development and analysis tools
```

### Architecture Layers

1. **Presentation Layer:** Screens and widgets
2. **State Management Layer:** Providers for business logic
3. **Data Layer:** Models and local storage
4. **Network Layer:** API communication and synchronization

## Data Flow

### Offline Operation

1. User interacts with mobile app
2. Data stored locally in SQLite
3. Changes queued for synchronization
4. App remains fully functional offline

### Synchronization

1. App detects network connectivity
2. Queued changes sent to server
3. Server processes and validates data
4. Server responds with updates
5. Local database updated
6. UI refreshed with latest data

### Conflict Resolution

- Server-side timestamps determine precedence
- Last-write-wins strategy
- Manual conflict resolution for critical data
- Audit trail maintained for all changes

### Media Upload

1. Data synchronized first
2. Media files uploaded separately
3. Progress tracking for large files
4. Retry mechanism for failed uploads

## Infrastructure Architecture

### Containerization

- **Docker:** Server and mobile web containers
- **Docker Compose:** Development stack orchestration
- **Multi-stage builds:** Optimized production images

### Orchestration

- **Kubernetes:** Production deployment
- **Namespaces:** Environment isolation
- **Services:** Internal and external access
- **Ingress:** HTTP/HTTPS routing

### Monitoring

- **Prometheus:** Metrics collection
- **Alertmanager:** Alert routing
- **Grafana:** Visualization and dashboards
- **Custom metrics:** Business logic monitoring

### Security

- **Network Policies:** Pod isolation
- **RBAC:** Role-based access control
- **Pod Security Standards:** Container security
- **Secrets Management:** Secure credential storage

## API Design

### RESTful Endpoints

- **Authentication:** `/api/auth/`
- **Booths:** `/api/booths/`
- **Items:** `/api/items/`
- **Orders:** `/api/orders/`
- **Users:** `/api/users/`

### Authentication

- JWT tokens for API access
- Token refresh mechanism
- Session-based auth for web interface

### Response Format

```json
{
  "count": 10,
  "next": null,
  "previous": null,
  "results": [...]
}
```

## Database Schema

### Key Models

- **User:** Authentication and profile
- **Booth:** Exhibition spaces
- **Item:** Products or exhibits
- **Order:** Purchase orders
- **Category:** Organization structure
- **Subscription:** User subscriptions

### Relationships

- Users have many Booths
- Booths have many Items
- Items belong to Categories
- Orders contain multiple Items
- Users have Subscriptions

## Security Architecture

### Authentication Flow

1. User provides credentials
2. Server validates and generates JWT
3. Token returned to client
4. Client includes token in subsequent requests
5. Server validates token on each request

### Authorization

- Role-based permissions
- Object-level permissions
- API endpoint protection
- Admin interface restrictions

### Data Protection

- Password hashing (PBKDF2)
- SQL injection prevention (ORM)
- XSS prevention (template escaping)
- CSRF protection
- Input validation

## Scalability Considerations

### Horizontal Scaling

- Stateless server design
- Shared database and cache
- Load balancing support
- Session storage in Redis

### Vertical Scaling

- Resource limits and requests
- Vertical Pod Autoscaler
- Database connection pooling
- Caching strategies

### Performance Optimization

- Database query optimization
- Caching frequently accessed data
- Static file CDN
- Media file optimization

## Related Pages

- [[Installation]] - Installation instructions
- [[Development]] - Development workflows
- [[API Reference]] - REST API documentation
- [[Deployment]] - Production deployment

