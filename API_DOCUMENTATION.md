# Cashbook Management System - API Documentation

## Base URL

```
http://localhost:5000/api
```

## Authentication

All endpoints (except login/register) require JWT authentication via the `Authorization` header:

```
Authorization: Bearer <access_token>
```

Tokens are also set as HTTP-only cookies automatically.

---

## Authentication Endpoints

### 1. User Registration

**POST** `/auth/register`

```json
{
  "email": "user@example.com",
  "password": "SecurePassword123!",
  "firstName": "John",
  "lastName": "Doe"
}
```

**Response (201):**
```json
{
  "success": true,
  "data": {
    "id": 1,
    "email": "user@example.com"
  }
}
```

### 2. User Login

**POST** `/auth/login`

```json
{
  "email": "user@example.com",
  "password": "SecurePassword123!"
}
```

**Response (200):**
```json
{
  "success": true,
  "data": {
    "accessToken": "eyJhbGciOiJIUzI1NiIs...",
    "refreshToken": "eyJhbGciOiJIUzI1NiIs...",
    "user": {
      "id": 1,
      "email": "user@example.com",
      "firstName": "John",
      "lastName": "Doe",
      "roles": ["accountant"],
      "permissions": ["view_receipts", "create_receipt", ...]
    },
    "expiresIn": 3600
  }
}
```

### 3. User Logout

**POST** `/auth/logout`

**Response (200):**
```json
{
  "success": true,
  "message": "Logout successful"
}
```

### 4. Refresh Token

**POST** `/auth/refresh`

**Response (200):**
```json
{
  "success": true,
  "data": {
    "accessToken": "eyJhbGciOiJIUzI1NiIs...",
    "expiresIn": 3600
  }
}
```

### 5. Get Current User

**GET** `/auth/me`

**Response (200):**
```json
{
  "success": true,
  "data": {
    "id": 1,
    "email": "user@example.com",
    "firstName": "John",
    "lastName": "Doe"
  }
}
```

---

## Company Endpoints

### 1. List Companies

**GET** `/companies?page=1&limit=20&search=ABC`

**Query Parameters:**
- `page`: Page number (default: 1)
- `limit`: Records per page (default: 20, max: 100)
- `search`: Search company name or code
- `sort`: Sort field (format: `field:asc|desc`)

**Response (200):**
```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "companyName": "ABC Real Estate",
      "companyCode": "ABC",
      "registrationNumber": "REG123",
      "country": "United States",
      "baseCurrency": "USD",
      "isActive": true,
      "createdAt": "2024-01-01T00:00:00Z"
    }
  ],
  "meta": {
    "totalCount": 50,
    "pageCount": 3,
    "currentPage": 1
  }
}
```

### 2. Create Company

**POST** `/companies`

```json
{
  "companyName": "XYZ Properties",
  "companyCode": "XYZ",
  "registrationNumber": "REG456",
  "country": "United States",
  "state": "California",
  "city": "Los Angeles",
  "address": "123 Main St",
  "phone": "(555) 123-4567",
  "email": "info@xyzproperties.com",
  "website": "https://xyzproperties.com",
  "taxId": "12-3456789",
  "baseCurrency": "USD"
}
```

**Response (201):**
```json
{
  "success": true,
  "data": {
    "id": 2,
    "companyName": "XYZ Properties",
    "companyCode": "XYZ",
    ...rest of data
  }
}
```

### 3. Get Company

**GET** `/companies/:id`

**Response (200):** Same as create response

### 4. Update Company

**PUT** `/companies/:id`

**Request Body:** Same as create (all fields are optional for update)

**Response (200):** Updated company object

### 5. Delete Company

**DELETE** `/companies/:id`

**Response (200):**
```json
{
  "success": true,
  "message": "Company deleted successfully"
}
```

---

## Chart of Accounts Endpoints

### 1. List Accounts

**GET** `/accounts?companyId=1&type=asset`

**Query Parameters:**
- `companyId`: Filter by company (required)
- `type`: Filter by account type (asset, liability, equity, revenue, expense)
- `isHeader`: Filter header accounts (true/false)

**Response (200):**
```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "companyId": 1,
      "accountCode": "1000",
      "accountName": "Cash",
      "accountType": "asset",
      "debitCredit": "debit",
      "isHeader": false,
      "parentAccountId": null,
      "openingBalance": 10000.00,
      "isActive": true
    }
  ]
}
```

### 2. Get Account Tree

**GET** `/accounts/tree?companyId=1`

**Response (200):**
```json
{
  "success": true,
  "data": {
    "accountCode": "1000",
    "accountName": "ASSETS",
    "isHeader": true,
    "children": [
      {
        "accountCode": "1100",
        "accountName": "Current Assets",
        "children": [
          {
            "accountCode": "1110",
            "accountName": "Cash"
          }
        ]
      }
    ]
  }
}
```

### 3. Create Account

**POST** `/accounts`

```json
{
  "companyId": 1,
  "accountCode": "1200",
  "accountName": "Accounts Receivable",
  "accountType": "asset",
  "debitCredit": "debit",
  "parentAccountId": 1,
  "openingBalance": 0
}
```

**Response (201):** Created account object

### 4. Update Account

**PUT** `/accounts/:id`

**Request Body:** Same structure as create (optional fields)

**Response (200):** Updated account object

### 5. Delete Account

**DELETE** `/accounts/:id`

**Response (200):** Success message

---

## Receipt Endpoints

### 1. List Receipts

**GET** `/receipts?cashbookId=1&status=approved&fromDate=2024-01-01&toDate=2024-12-31`

**Query Parameters:**
- `cashbookId`: Filter by cashbook
- `status`: draft, pending_approval, approved, rejected, posted, cancelled
- `fromDate`: Start date (YYYY-MM-DD)
- `toDate`: End date (YYYY-MM-DD)
- `page`: Page number
- `limit`: Records per page

**Response (200):**
```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "receiptNumber": "RCP-2024-000001",
      "receiptDate": "2024-01-15",
      "receivedFrom": "ABC Tenant",
      "receiptAmount": 5000.00,
      "description": "Monthly rent payment",
      "status": "approved",
      "accountName": "Rental Income",
      "createdBy": "john@example.com",
      "createdAt": "2024-01-15T10:00:00Z"
    }
  ],
  "meta": {
    "totalCount": 150,
    "pageCount": 8,
    "currentPage": 1
  }
}
```

### 2. Create Receipt

**POST** `/receipts`

```json
{
  "cashbookId": 1,
  "receiptDate": "2024-01-15",
  "receivedFrom": "ABC Tenant",
  "receiptAmount": 5000.00,
  "accountId": 50,
  "description": "Monthly rent payment",
  "paymentMethod": "cheque",
  "referenceNumber": "CHQ123456"
}
```

**Response (201):** Created receipt object

### 3. Get Receipt

**GET** `/receipts/:id`

**Response (200):** Receipt object with details

### 4. Update Receipt

**PUT** `/receipts/:id`

**Allowed only in DRAFT status**

**Response (200):** Updated receipt object

### 5. Approve Receipt

**POST** `/receipts/:id/approve`

```json
{
  "notes": "Approved for posting"
}
```

**Response (200):**
```json
{
  "success": true,
  "message": "Receipt approved and posted",
  "data": {
    "id": 1,
    "status": "posted",
    "approvedAt": "2024-01-15T11:00:00Z"
  }
}
```

### 6. Delete Receipt

**DELETE** `/receipts/:id`

**Allowed only in DRAFT status**

**Response (200):** Success message

---

## Payment Endpoints

### 1. List Payments

**GET** `/payments?cashbookId=1&status=approved`

**Query Parameters:** Same as receipts

**Response (200):**
```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "paymentNumber": "PAY-2024-000001",
      "paymentDate": "2024-01-20",
      "paidTo": "Utility Company",
      "paymentAmount": 1200.00,
      "paymentMethod": "transfer",
      "status": "posted",
      "accountName": "Utilities",
      "createdAt": "2024-01-20T09:00:00Z"
    }
  ]
}
```

### 2. Create Payment

**POST** `/payments`

```json
{
  "cashbookId": 1,
  "paymentDate": "2024-01-20",
  "paidTo": "Utility Company",
  "paymentAmount": 1200.00,
  "accountId": 60,
  "paymentMethod": "transfer",
  "description": "Electricity bill"
}
```

**Response (201):** Created payment object

### 3. Approve Payment

**POST** `/payments/:id/approve`

**Response (200):** Payment approved and posted

---

## Report Endpoints

### 1. General Ledger Report

**GET** `/reports/general-ledger?companyId=1&accountId=1&fromDate=2024-01-01&toDate=2024-12-31`

**Response (200):**
```json
{
  "success": true,
  "data": {
    "accountCode": "1000",
    "accountName": "Cash",
    "period": {
      "from": "2024-01-01",
      "to": "2024-12-31"
    },
    "entries": [
      {
        "date": "2024-01-15",
        "description": "Monthly rent receipt",
        "debit": 5000.00,
        "credit": 0,
        "balance": 5000.00
      }
    ],
    "totals": {
      "totalDebits": 50000.00,
      "totalCredits": 30000.00,
      "finalBalance": 20000.00
    }
  }
}
```

### 2. Trial Balance Report

**GET** `/reports/trial-balance?companyId=1&asOfDate=2024-12-31`

**Response (200):**
```json
{
  "success": true,
  "data": {
    "asOfDate": "2024-12-31",
    "accounts": [
      {
        "accountCode": "1000",
        "accountName": "Cash",
        "type": "asset",
        "debit": 20000.00,
        "credit": 0
      }
    ],
    "totals": {
      "totalDebits": 500000.00,
      "totalCredits": 500000.00,
      "isBalanced": true
    }
  }
}
```

### 3. Income Statement Report

**GET** `/reports/income-statement?companyId=1&fromDate=2024-01-01&toDate=2024-12-31`

**Response (200):**
```json
{
  "success": true,
  "data": {
    "period": {
      "from": "2024-01-01",
      "to": "2024-12-31"
    },
    "revenues": 500000.00,
    "expenses": 300000.00,
    "grossProfit": 200000.00,
    "netProfit": 200000.00,
    "profitMargin": 40.00
  }
}
```

### 4. Balance Sheet Report

**GET** `/reports/balance-sheet?companyId=1&asOfDate=2024-12-31`

**Response (200):**
```json
{
  "success": true,
  "data": {
    "asOfDate": "2024-12-31",
    "assets": 500000.00,
    "liabilities": 200000.00,
    "equity": 300000.00,
    "totalLiabilitiesAndEquity": 500000.00,
    "isBalanced": true
  }
}
```

### 5. Budget vs Actual Report

**GET** `/reports/budget-analysis?companyId=1&year=2024&month=1`

**Response (200):**
```json
{
  "success": true,
  "data": {
    "period": "January 2024",
    "accounts": [
      {
        "accountCode": "5100",
        "accountName": "Salary Expenses",
        "budget": 50000.00,
        "actual": 48000.00,
        "variance": 2000.00,
        "variancePercent": 4.00
      }
    ]
  }
}
```

---

## Error Responses

### Validation Error (400)

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Validation failed",
    "details": [
      {
        "field": "email",
        "message": "Invalid email format"
      },
      {
        "field": "password",
        "message": "Password must be at least 8 characters"
      }
    ]
  }
}
```

### Unauthorized (401)

```json
{
  "success": false,
  "error": {
    "code": "UNAUTHORIZED",
    "message": "Invalid or expired token"
  }
}
```

### Forbidden (403)

```json
{
  "success": false,
  "error": {
    "code": "FORBIDDEN",
    "message": "Insufficient permissions for this action"
  }
}
```

### Not Found (404)

```json
{
  "success": false,
  "error": {
    "code": "NOT_FOUND",
    "message": "Resource not found"
  }
}
```

### Server Error (500)

```json
{
  "success": false,
  "error": {
    "code": "INTERNAL_ERROR",
    "message": "An unexpected error occurred"
  }
}
```

---

## Rate Limiting

- **Public Endpoints (Auth)**: 10 requests per minute
- **Authenticated Endpoints**: 100 requests per minute
- **Report Endpoints**: 20 requests per minute

**Rate Limit Headers:**
```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1704067200
```

---

## Pagination

All list endpoints support pagination with the following parameters:

- `page`: Page number (default: 1)
- `limit`: Items per page (default: 20, max: 100)

**Response Headers:**
```
X-Total-Count: 250
X-Page-Count: 13
X-Current-Page: 1
X-Items-Per-Page: 20
```

---

## Sorting

Use the `sort` query parameter to sort results:

```
GET /receipts?sort=receiptDate:desc,receiptAmount:asc
```

Format: `field:asc|desc` (comma-separated for multiple fields)

---

## Filtering

Multiple filters can be combined:

```
GET /receipts?cashbookId=1&status=approved&fromDate=2024-01-01&toDate=2024-12-31&page=1&limit=50
```

---

## Webhooks (Future Implementation)

Planned webhook events:
- `receipt.created`
- `receipt.approved`
- `receipt.posted`
- `payment.approved`
- `transaction.reconciled`
- `report.generated`
