# API Design Specification

**Version:** 1.0
**Date:** November 15, 2025

## API Overview

The Lease Management System will expose a RESTful API following industry best practices. The API will serve as the backend for the web application and can also be used by third-party integrations.

---

## General API Conventions

### Base URL

```
Development: http://localhost:3000/api/v1
Staging:     https://staging-api.leasemgmt.com/api/v1
Production:  https://api.leasemgmt.com/api/v1
```

### Versioning

- API version included in URL path (`/api/v1/`)
- Major version changes for breaking changes
- Minor updates handled without version change

### Authentication

All API requests (except login/register) require authentication using JWT tokens.

**Request Header:**
```
Authorization: Bearer <JWT_TOKEN>
```

**Token Expiration:** 8 hours

### Request/Response Format

- **Content-Type:** `application/json`
- **Character Encoding:** UTF-8
- **Date Format:** ISO 8601 (`YYYY-MM-DD` for dates, `YYYY-MM-DDTHH:mm:ssZ` for timestamps)
- **Currency:** Decimal with 2 decimal places

### HTTP Status Codes

| Status Code | Description                |
|-------------|----------------------------|
| 200         | OK - Request successful    |
| 201         | Created - Resource created |
| 204         | No Content - Successful delete |
| 400         | Bad Request - Invalid input |
| 401         | Unauthorized - Authentication required |
| 403         | Forbidden - Insufficient permissions |
| 404         | Not Found - Resource not found |
| 409         | Conflict - Duplicate resource |
| 422         | Unprocessable Entity - Validation failed |
| 429         | Too Many Requests - Rate limit exceeded |
| 500         | Internal Server Error |
| 503         | Service Unavailable |

### Standard Error Response

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Request validation failed",
    "details": [
      {
        "field": "end_date",
        "message": "End date must be after start date"
      }
    ],
    "timestamp": "2025-11-15T10:30:00Z",
    "path": "/api/v1/leases",
    "requestId": "uuid-here"
  }
}
```

### Standard Success Response

```json
{
  "data": { /* response data */ },
  "meta": {
    "timestamp": "2025-11-15T10:30:00Z",
    "requestId": "uuid-here"
  }
}
```

### Pagination

Paginated endpoints use query parameters:

```
GET /api/v1/leases?page=1&limit=25&sortBy=lease_id&sortOrder=asc
```

**Parameters:**
- `page`: Page number (default: 1)
- `limit`: Items per page (default: 25, max: 100)
- `sortBy`: Field to sort by
- `sortOrder`: `asc` or `desc` (default: `asc`)

**Paginated Response:**
```json
{
  "data": [ /* array of items */ ],
  "meta": {
    "page": 1,
    "limit": 25,
    "totalItems": 150,
    "totalPages": 6,
    "hasNext": true,
    "hasPrev": false
  }
}
```

### Rate Limiting

- **Limit:** 100 requests per minute per user
- **Headers:**
  - `X-RateLimit-Limit: 100`
  - `X-RateLimit-Remaining: 75`
  - `X-RateLimit-Reset: 1638964800`

---

## API Endpoints

### 1. Authentication

#### POST /auth/login

Authenticate user and receive JWT token.

**Request:**
```json
{
  "username": "john.doe",
  "password": "SecurePass123!"
}
```

**Response (200 OK):**
```json
{
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "user": {
      "id": 123,
      "username": "john.doe",
      "email": "john.doe@example.com",
      "fullName": "John Doe",
      "role": "Lease Administrator"
    },
    "expiresAt": "2025-11-15T18:30:00Z"
  }
}
```

#### POST /auth/logout

Logout and invalidate token.

**Response (204 No Content)**

#### POST /auth/refresh

Refresh JWT token.

**Request:**
```json
{
  "token": "current-jwt-token"
}
```

**Response (200 OK):**
```json
{
  "data": {
    "token": "new-jwt-token",
    "expiresAt": "2025-11-15T18:30:00Z"
  }
}
```

#### POST /auth/forgot-password

Request password reset email.

**Request:**
```json
{
  "email": "john.doe@example.com"
}
```

**Response (200 OK):**
```json
{
  "data": {
    "message": "Password reset email sent"
  }
}
```

#### POST /auth/reset-password

Reset password using reset token.

**Request:**
```json
{
  "token": "reset-token-from-email",
  "newPassword": "NewSecurePass123!"
}
```

**Response (200 OK):**
```json
{
  "data": {
    "message": "Password successfully reset"
  }
}
```

---

### 2. Users

#### GET /users

Get list of users (Admin only).

**Query Parameters:**
- `role`: Filter by role name
- `isActive`: Filter by active status (true/false)
- `search`: Search by username, email, or full name

**Response (200 OK):**
```json
{
  "data": [
    {
      "id": 123,
      "username": "john.doe",
      "email": "john.doe@example.com",
      "fullName": "John Doe",
      "role": "Lease Administrator",
      "isActive": true,
      "lastLogin": "2025-11-14T15:20:00Z",
      "createdAt": "2025-01-15T10:00:00Z"
    }
  ],
  "meta": { /* pagination info */ }
}
```

#### GET /users/:id

Get user details.

**Response (200 OK):**
```json
{
  "data": {
    "id": 123,
    "username": "john.doe",
    "email": "john.doe@example.com",
    "fullName": "John Doe",
    "role": "Lease Administrator",
    "isActive": true,
    "lastLogin": "2025-11-14T15:20:00Z",
    "createdAt": "2025-01-15T10:00:00Z",
    "updatedAt": "2025-11-10T12:30:00Z"
  }
}
```

#### POST /users

Create new user (Admin only).

**Request:**
```json
{
  "username": "jane.smith",
  "email": "jane.smith@example.com",
  "fullName": "Jane Smith",
  "role": "Finance User",
  "password": "TempPass123!",
  "mustChangePassword": true
}
```

**Response (201 Created):**
```json
{
  "data": {
    "id": 124,
    "username": "jane.smith",
    "email": "jane.smith@example.com",
    "fullName": "Jane Smith",
    "role": "Finance User",
    "isActive": true,
    "createdAt": "2025-11-15T10:30:00Z"
  }
}
```

#### PUT /users/:id

Update user (Admin only, users can update their own profile).

**Request:**
```json
{
  "fullName": "Jane Elizabeth Smith",
  "email": "jane.e.smith@example.com",
  "isActive": true
}
```

**Response (200 OK):**
```json
{
  "data": {
    "id": 124,
    "username": "jane.smith",
    "email": "jane.e.smith@example.com",
    "fullName": "Jane Elizabeth Smith",
    "role": "Finance User",
    "isActive": true,
    "updatedAt": "2025-11-15T10:35:00Z"
  }
}
```

#### PUT /users/:id/change-password

Change user password.

**Request:**
```json
{
  "currentPassword": "OldPass123!",
  "newPassword": "NewSecurePass456!"
}
```

**Response (200 OK):**
```json
{
  "data": {
    "message": "Password successfully changed"
  }
}
```

#### DELETE /users/:id

Deactivate user (soft delete).

**Response (204 No Content)**

---

### 3. Lease Records

#### GET /leases

Get list of leases.

**Query Parameters:**
- `status`: Filter by active status (active/inactive/all)
- `category`: Filter by category name
- `propertyId`: Filter by property ID
- `startDateFrom`, `startDateTo`: Filter by start date range
- `endDateFrom`, `endDateTo`: Filter by end date range
- `expiringInDays`: Filter leases expiring within X days
- `search`: Search by lease ID or property ID

**Response (200 OK):**
```json
{
  "data": [
    {
      "id": 1,
      "leaseId": "LEASE-001",
      "property": {
        "id": 10,
        "propertyId": "PROP-100",
        "name": "Downtown Office Space"
      },
      "category": "Office",
      "startDate": "2023-01-01",
      "endDate": "2026-12-31",
      "monthlyRent": 5000.00,
      "isActive": true,
      "daysUntilExpiry": 412,
      "createdAt": "2023-01-01T08:00:00Z",
      "createdBy": "John Doe"
    }
  ],
  "meta": { /* pagination info */ }
}
```

#### GET /leases/:id

Get lease details.

**Response (200 OK):**
```json
{
  "data": {
    "id": 1,
    "leaseId": "LEASE-001",
    "property": {
      "id": 10,
      "propertyId": "PROP-100",
      "name": "Downtown Office Space",
      "address": "123 Main St, Toronto, ON",
      "category": "Office"
    },
    "category": "Office",
    "startDate": "2023-01-01",
    "endDate": "2026-12-31",
    "monthlyRent": 5000.00,
    "isActive": true,
    "notes": "Annual 2% escalation clause",
    "daysUntilExpiry": 412,
    "leaseDuration": 1461,
    "totalPaid": 140000.00,
    "expectedTotal": 180000.00,
    "outstandingBalance": 40000.00,
    "createdAt": "2023-01-01T08:00:00Z",
    "createdBy": {
      "id": 123,
      "fullName": "John Doe"
    },
    "updatedAt": "2025-10-15T14:20:00Z",
    "updatedBy": {
      "id": 124,
      "fullName": "Jane Smith"
    }
  }
}
```

#### POST /leases

Create new lease.

**Request:**
```json
{
  "leaseId": "LEASE-002",
  "propertyId": 11,
  "category": "Retail",
  "startDate": "2025-12-01",
  "endDate": "2030-11-30",
  "monthlyRent": 7500.00,
  "notes": "Option to renew for 5 years"
}
```

**Response (201 Created):**
```json
{
  "data": {
    "id": 2,
    "leaseId": "LEASE-002",
    "propertyId": 11,
    "category": "Retail",
    "startDate": "2025-12-01",
    "endDate": "2030-11-30",
    "monthlyRent": 7500.00,
    "isActive": true,
    "createdAt": "2025-11-15T10:40:00Z"
  }
}
```

#### PUT /leases/:id

Update lease details.

**Request:**
```json
{
  "endDate": "2031-11-30",
  "monthlyRent": 8000.00,
  "notes": "Renewed for 1 additional year with rent increase"
}
```

**Response (200 OK):**
```json
{
  "data": {
    "id": 2,
    "leaseId": "LEASE-002",
    "endDate": "2031-11-30",
    "monthlyRent": 8000.00,
    "updatedAt": "2025-11-15T10:45:00Z"
  }
}
```

#### PATCH /leases/:id/status

Change lease status (activate/deactivate).

**Request:**
```json
{
  "isActive": false,
  "reason": "Property sold"
}
```

**Response (200 OK):**
```json
{
  "data": {
    "id": 2,
    "leaseId": "LEASE-002",
    "isActive": false,
    "updatedAt": "2025-11-15T10:50:00Z"
  }
}
```

#### DELETE /leases/:id

Soft delete lease (Admin only).

**Request:**
```json
{
  "reason": "Duplicate entry, should use LEASE-003 instead"
}
```

**Response (204 No Content)**

---

### 4. Properties

#### GET /properties

Get list of properties.

**Query Parameters:**
- `category`: Filter by category
- `status`: Filter by status (Available/Leased/Inactive)
- `search`: Search by property ID or name

**Response (200 OK):**
```json
{
  "data": [
    {
      "id": 10,
      "propertyId": "PROP-100",
      "name": "Downtown Office Space",
      "category": "Office",
      "address": "123 Main St",
      "city": "Toronto",
      "province": "ON",
      "status": "Leased",
      "currentLease": {
        "id": 1,
        "leaseId": "LEASE-001",
        "endDate": "2026-12-31"
      },
      "createdAt": "2023-01-01T08:00:00Z"
    }
  ],
  "meta": { /* pagination info */ }
}
```

#### GET /properties/:id

Get property details.

**Response (200 OK):**
```json
{
  "data": {
    "id": 10,
    "propertyId": "PROP-100",
    "name": "Downtown Office Space",
    "category": "Office",
    "address": "123 Main St",
    "city": "Toronto",
    "province": "ON",
    "postalCode": "M5H 2N2",
    "country": "Canada",
    "status": "Leased",
    "notes": "Premium location",
    "currentLease": {
      "id": 1,
      "leaseId": "LEASE-001",
      "startDate": "2023-01-01",
      "endDate": "2026-12-31",
      "monthlyRent": 5000.00
    },
    "leaseHistory": [
      {
        "id": 1,
        "leaseId": "LEASE-001",
        "startDate": "2023-01-01",
        "endDate": "2026-12-31",
        "monthlyRent": 5000.00,
        "isActive": true
      }
    ],
    "totalRevenueGenerated": 140000.00,
    "createdAt": "2023-01-01T08:00:00Z"
  }
}
```

#### POST /properties

Create new property.

**Request:**
```json
{
  "propertyId": "PROP-101",
  "name": "Suburban Retail Store",
  "category": "Retail",
  "address": "456 Oak Avenue",
  "city": "Mississauga",
  "province": "ON",
  "postalCode": "L5B 1M2",
  "notes": "High traffic area"
}
```

**Response (201 Created):**
```json
{
  "data": {
    "id": 11,
    "propertyId": "PROP-101",
    "name": "Suburban Retail Store",
    "category": "Retail",
    "status": "Available",
    "createdAt": "2025-11-15T11:00:00Z"
  }
}
```

#### PUT /properties/:id

Update property details.

**Request:**
```json
{
  "name": "Suburban Retail Store - Updated",
  "notes": "High traffic area, recently renovated"
}
```

**Response (200 OK):**
```json
{
  "data": {
    "id": 11,
    "propertyId": "PROP-101",
    "name": "Suburban Retail Store - Updated",
    "updatedAt": "2025-11-15T11:05:00Z"
  }
}
```

---

### 5. Payments

#### GET /payments

Get list of payments.

**Query Parameters:**
- `leaseId`: Filter by lease
- `dateFrom`, `dateTo`: Filter by payment date range
- `paymentMethod`: Filter by payment method
- `status`: Filter by status

**Response (200 OK):**
```json
{
  "data": [
    {
      "id": 1,
      "lease": {
        "id": 1,
        "leaseId": "LEASE-001",
        "propertyId": "PROP-100"
      },
      "paymentDate": "2025-11-01",
      "amountPaid": 5000.00,
      "paymentMethod": "Wire Transfer",
      "referenceNumber": "WT-202511-001",
      "status": "Completed",
      "recordedBy": "Jane Smith",
      "createdAt": "2025-11-01T09:00:00Z"
    }
  ],
  "meta": { /* pagination info */ }
}
```

#### GET /payments/:id

Get payment details.

**Response (200 OK):**
```json
{
  "data": {
    "id": 1,
    "lease": {
      "id": 1,
      "leaseId": "LEASE-001",
      "propertyId": "PROP-100",
      "monthlyRent": 5000.00
    },
    "paymentDate": "2025-11-01",
    "amountPaid": 5000.00,
    "paymentMethod": "Wire Transfer",
    "referenceNumber": "WT-202511-001",
    "status": "Completed",
    "notes": "November 2025 rent",
    "recordedBy": {
      "id": 124,
      "fullName": "Jane Smith"
    },
    "createdAt": "2025-11-01T09:00:00Z"
  }
}
```

#### POST /payments

Record new payment.

**Request:**
```json
{
  "leaseId": 1,
  "paymentDate": "2025-12-01",
  "amountPaid": 5000.00,
  "paymentMethod": "Check",
  "referenceNumber": "CHK-1234567",
  "notes": "December 2025 rent"
}
```

**Response (201 Created):**
```json
{
  "data": {
    "id": 2,
    "leaseId": 1,
    "paymentDate": "2025-12-01",
    "amountPaid": 5000.00,
    "status": "Completed",
    "createdAt": "2025-11-15T11:10:00Z"
  }
}
```

#### GET /leases/:leaseId/payments

Get payment history for a specific lease.

**Response (200 OK):**
```json
{
  "data": {
    "lease": {
      "id": 1,
      "leaseId": "LEASE-001",
      "monthlyRent": 5000.00
    },
    "payments": [
      {
        "id": 1,
        "paymentDate": "2025-11-01",
        "amountPaid": 5000.00,
        "paymentMethod": "Wire Transfer",
        "referenceNumber": "WT-202511-001",
        "status": "Completed"
      }
    ],
    "summary": {
      "totalPaid": 140000.00,
      "paymentCount": 28,
      "lastPaymentDate": "2025-11-01",
      "outstandingBalance": 40000.00
    }
  }
}
```

---

### 6. Financial Management

#### GET /funds/balance

Get current fund balance.

**Response (200 OK):**
```json
{
  "data": {
    "currentBalance": 250000.00,
    "asOf": "2025-11-15T11:15:00Z"
  }
}
```

#### GET /funds/transactions

Get fund transaction history.

**Query Parameters:**
- `dateFrom`, `dateTo`: Filter by date range
- `type`: Filter by transaction type

**Response (200 OK):**
```json
{
  "data": [
    {
      "id": 1,
      "transactionDate": "2025-11-01",
      "type": "Deposit",
      "amount": 100000.00,
      "description": "Monthly fund allocation",
      "balanceAfter": 250000.00,
      "recordedBy": "Jane Smith",
      "createdAt": "2025-11-01T08:00:00Z"
    }
  ],
  "meta": { /* pagination info */ }
}
```

#### POST /funds/deposit

Add funds.

**Request:**
```json
{
  "transactionDate": "2025-11-15",
  "amount": 50000.00,
  "description": "Additional fund allocation"
}
```

**Response (201 Created):**
```json
{
  "data": {
    "id": 2,
    "transactionDate": "2025-11-15",
    "type": "Deposit",
    "amount": 50000.00,
    "balanceAfter": 300000.00,
    "createdAt": "2025-11-15T11:20:00Z"
  }
}
```

#### GET /funds/status

Check if funds are sufficient for upcoming payments.

**Response (200 OK):**
```json
{
  "data": {
    "currentBalance": 300000.00,
    "nextMonthTotal": 245000.00,
    "isSufficient": true,
    "surplus": 55000.00,
    "nextPaymentDate": "2025-12-01"
  }
}
```

---

### 7. Reports

#### GET /reports/rent-roll

Generate rent roll report.

**Query Parameters:**
- `format`: Response format (json/pdf/excel)
- `asOfDate`: Report date (default: today)
- `category`: Filter by category
- `activeOnly`: Include only active leases (default: true)

**Response (200 OK) - JSON format:**
```json
{
  "data": {
    "asOfDate": "2025-11-15",
    "companyName": "ABC Company",
    "leases": [
      {
        "leaseId": "LEASE-001",
        "propertyId": "PROP-100",
        "category": "Office",
        "startDate": "2023-01-01",
        "endDate": "2026-12-31",
        "monthlyRent": 5000.00
      }
    ],
    "summary": {
      "totalActiveLeases": 45,
      "totalMonthlyRent": 245000.00,
      "byCategory": {
        "Office": 85000.00,
        "Retail": 120000.00,
        "Commercial": 40000.00
      }
    }
  }
}
```

#### GET /reports/expiring-leases

Generate expiring leases report.

**Query Parameters:**
- `daysAhead`: Look ahead days (default: 90)
- `format`: Response format (json/pdf/excel)

**Response (200 OK):**
```json
{
  "data": {
    "reportDate": "2025-11-15",
    "daysAhead": 90,
    "expiringLeases": [
      {
        "leaseId": "LEASE-005",
        "propertyId": "PROP-105",
        "category": "Retail",
        "endDate": "2026-01-31",
        "daysUntilExpiry": 77,
        "monthlyRent": 6000.00,
        "urgency": "medium"
      }
    ],
    "summary": {
      "total": 8,
      "critical": 2,
      "medium": 4,
      "low": 2,
      "totalMonthlyRentAtRisk": 48000.00
    }
  }
}
```

#### GET /reports/payment-summary

Generate payment summary report.

**Query Parameters:**
- `dateFrom`, `dateTo`: Date range
- `format`: Response format (json/pdf/excel)
- `groupBy`: Grouping (month/quarter/year/category)

**Response (200 OK):**
```json
{
  "data": {
    "period": {
      "from": "2025-01-01",
      "to": "2025-11-15"
    },
    "summary": {
      "totalRentDue": 2695000.00,
      "totalPaid": 2640000.00,
      "outstandingBalance": 55000.00,
      "collectionRate": 97.96
    },
    "byCategory": [
      {
        "category": "Office",
        "rentDue": 935000.00,
        "paid": 920000.00,
        "outstanding": 15000.00,
        "rate": 98.40
      }
    ]
  }
}
```

#### GET /reports/dashboard

Get dashboard data (all key metrics).

**Response (200 OK):**
```json
{
  "data": {
    "activeLeases": 45,
    "totalMonthlyRent": 245000.00,
    "currentFunds": 300000.00,
    "expiringIn30Days": 2,
    "expiringIn60Days": 4,
    "expiringIn90Days": 8,
    "recentActivity": [
      {
        "type": "lease_created",
        "description": "New lease LEASE-050 created",
        "timestamp": "2025-11-14T14:30:00Z",
        "user": "John Doe"
      }
    ],
    "leasesByCategory": {
      "Office": 15,
      "Retail": 20,
      "Commercial": 10
    },
    "monthlyRentByCategory": {
      "Office": 85000.00,
      "Retail": 120000.00,
      "Commercial": 40000.00
    }
  }
}
```

---

### 8. Categories

#### GET /categories

Get all lease categories.

**Response (200 OK):**
```json
{
  "data": [
    {
      "id": 1,
      "categoryName": "COMMERCIAL",
      "description": "Commercial property leases",
      "isActive": true,
      "leaseCount": 10
    },
    {
      "id": 2,
      "categoryName": "OFFICE",
      "description": "Office space leases",
      "isActive": true,
      "leaseCount": 15
    }
  ]
}
```

#### POST /categories

Create new category (Admin only).

**Request:**
```json
{
  "categoryName": "INDUSTRIAL",
  "description": "Industrial warehouse leases"
}
```

**Response (201 Created):**
```json
{
  "data": {
    "id": 6,
    "categoryName": "INDUSTRIAL",
    "description": "Industrial warehouse leases",
    "isActive": true,
    "createdAt": "2025-11-15T11:30:00Z"
  }
}
```

---

### 9. Audit Trail

#### GET /audit

Get audit trail logs (Admin only).

**Query Parameters:**
- `dateFrom`, `dateTo`: Date range
- `userId`: Filter by user
- `entityType`: Filter by entity type (User/Lease/Property/Payment)
- `action`: Filter by action (CREATE/UPDATE/DELETE)

**Response (200 OK):**
```json
{
  "data": [
    {
      "id": 1,
      "user": {
        "id": 123,
        "username": "john.doe",
        "fullName": "John Doe"
      },
      "entityType": "Lease",
      "entityId": 1,
      "action": "UPDATE",
      "oldValue": {
        "monthlyRent": 5000.00
      },
      "newValue": {
        "monthlyRent": 5500.00
      },
      "ipAddress": "192.168.1.100",
      "timestamp": "2025-11-15T10:00:00Z"
    }
  ],
  "meta": { /* pagination info */ }
}
```

---

### 10. System Administration

#### GET /admin/system-info

Get system information (Admin only).

**Response (200 OK):**
```json
{
  "data": {
    "version": "1.0.0",
    "environment": "production",
    "uptime": "15 days 3 hours",
    "databaseStatus": "healthy",
    "activeUsers": 12,
    "activeSessions": 15,
    "lastBackup": "2025-11-15T02:00:00Z"
  }
}
```

#### GET /admin/settings

Get system settings (Admin only).

**Response (200 OK):**
```json
{
  "data": [
    {
      "key": "company_name",
      "value": "ABC Company",
      "type": "string",
      "description": "Company name"
    },
    {
      "key": "session_timeout",
      "value": "480",
      "type": "number",
      "description": "Session timeout in minutes"
    }
  ]
}
```

#### PUT /admin/settings/:key

Update system setting (Admin only).

**Request:**
```json
{
  "value": "XYZ Corporation"
}
```

**Response (200 OK):**
```json
{
  "data": {
    "key": "company_name",
    "value": "XYZ Corporation",
    "updatedAt": "2025-11-15T11:40:00Z"
  }
}
```

---

## Data Import/Export

#### POST /import/json

Import data from JSON file.

**Request:**
- Content-Type: multipart/form-data
- File: JSON file from legacy system

**Response (200 OK):**
```json
{
  "data": {
    "status": "success",
    "imported": {
      "properties": 50,
      "leases": 45,
      "errors": 0
    },
    "warnings": [
      "Property PROP-025 already exists, skipped"
    ]
  }
}
```

#### POST /export/excel

Export data to Excel file.

**Request:**
```json
{
  "entityType": "leases",
  "filters": {
    "activeOnly": true,
    "category": "Office"
  }
}
```

**Response:**
- Content-Type: application/vnd.openxmlformats-officedocument.spreadsheetml.sheet
- Content-Disposition: attachment; filename="leases_export_20251115.xlsx"
- Binary Excel file

---

## WebSocket API (Real-time Updates)

### Connection

```
wss://api.leasemgmt.com/ws
```

**Authentication:**
- Send JWT token in connection query parameter: `?token=<JWT_TOKEN>`

### Events

#### Server → Client Events

**lease.created**
```json
{
  "event": "lease.created",
  "data": {
    "id": 50,
    "leaseId": "LEASE-050",
    "propertyId": "PROP-125"
  },
  "timestamp": "2025-11-15T11:45:00Z"
}
```

**lease.updated**
```json
{
  "event": "lease.updated",
  "data": {
    "id": 1,
    "leaseId": "LEASE-001",
    "changes": ["monthlyRent"]
  },
  "timestamp": "2025-11-15T11:46:00Z"
}
```

**payment.recorded**
```json
{
  "event": "payment.recorded",
  "data": {
    "id": 15,
    "leaseId": "LEASE-010",
    "amountPaid": 7000.00
  },
  "timestamp": "2025-11-15T11:47:00Z"
}
```

**notification.new**
```json
{
  "event": "notification.new",
  "data": {
    "id": 25,
    "type": "LeaseExpiring",
    "title": "Lease Expiring Soon",
    "message": "LEASE-015 expires in 30 days"
  },
  "timestamp": "2025-11-15T11:48:00Z"
}
```

---

## API Security Best Practices

1. **Always use HTTPS** in production
2. **Validate JWT tokens** on every request
3. **Implement rate limiting** to prevent abuse
4. **Sanitize all inputs** to prevent injection attacks
5. **Use parameterized queries** to prevent SQL injection
6. **Log all failed authentication** attempts
7. **Implement CORS** properly for web clients
8. **Never expose sensitive data** in error messages
9. **Use secure password hashing** (bcrypt with high cost factor)
10. **Implement request signing** for sensitive operations

---

## API Testing

### Postman Collection

A Postman collection will be provided with:
- All endpoint examples
- Environment variables for different environments
- Pre-request scripts for authentication
- Test scripts for response validation

### Sample cURL Commands

**Login:**
```bash
curl -X POST https://api.leasemgmt.com/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"john.doe","password":"SecurePass123!"}'
```

**Get Leases:**
```bash
curl -X GET "https://api.leasemgmt.com/api/v1/leases?status=active" \
  -H "Authorization: Bearer <JWT_TOKEN>"
```

**Create Lease:**
```bash
curl -X POST https://api.leasemgmt.com/api/v1/leases \
  -H "Authorization: Bearer <JWT_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{
    "leaseId":"LEASE-051",
    "propertyId":15,
    "category":"Office",
    "startDate":"2026-01-01",
    "endDate":"2031-12-31",
    "monthlyRent":9500.00
  }'
```

---

## Conclusion

This API design provides:
- **RESTful architecture** following industry standards
- **Comprehensive endpoints** for all system functions
- **Secure authentication** using JWT tokens
- **Detailed documentation** for developers
- **Consistent error handling** and response formats
- **Real-time capabilities** via WebSockets
- **Scalability** through pagination and filtering
- **Audit trail** for compliance requirements
