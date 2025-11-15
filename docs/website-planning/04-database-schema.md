# Database Schema Design

**Version:** 1.0
**Date:** November 15, 2025

## Database Overview

The database will use a relational model (PostgreSQL recommended) to store all lease management data. This design ensures data integrity, supports complex queries, and provides ACID compliance for financial transactions.

---

## Entity Relationship Diagram (ERD)

```
┌─────────────────┐         ┌─────────────────┐         ┌─────────────────┐
│     Users       │         │   Properties    │         │  LeaseRecords   │
├─────────────────┤         ├─────────────────┤         ├─────────────────┤
│ id (PK)         │         │ id (PK)         │    ┌────│ id (PK)         │
│ username        │         │ property_id     │    │    │ lease_id        │
│ email           │         │ name            │    │    │ property_fk (FK)│────┐
│ password_hash   │         │ category_fk(FK) │────┤    │ category_fk(FK) │──┐ │
│ full_name       │         │ address         │         │ start_date      │  │ │
│ role_fk (FK)    │──┐      │ status          │         │ end_date        │  │ │
│ is_active       │  │      │ created_at      │         │ monthly_rent    │  │ │
│ created_at      │  │      │ created_by (FK) │──┐      │ is_active       │  │ │
│ last_login      │  │      │ updated_at      │  │      │ created_at      │  │ │
└─────────────────┘  │      │ updated_by (FK) │──┤      │ created_by (FK) │──┤ │
                     │      └─────────────────┘  │      │ updated_at      │  │ │
┌─────────────────┐  │                           │      │ updated_by (FK) │──┤ │
│     Roles       │  │      ┌─────────────────┐  │      └─────────────────┘  │ │
├─────────────────┤  │      │   Categories    │  │                           │ │
│ id (PK)         │◄─┘      ├─────────────────┤  │      ┌─────────────────┐  │ │
│ role_name       │         │ id (PK)         │◄─┴──────│    Payments     │  │ │
│ description     │         │ category_name   │◄───────┤├─────────────────┤  │ │
│ permissions     │         │ description     │         │ id (PK)         │  │ │
└─────────────────┘         └─────────────────┘         │ lease_fk (FK)   │──┘ │
                                                         │ payment_date    │    │
┌─────────────────┐                                     │ amount_paid     │    │
│   AuditLog      │                                     │ payment_method  │    │
├─────────────────┤         ┌─────────────────┐         │ reference_num   │    │
│ id (PK)         │         │  FundTransactions│        │ status          │    │
│ user_fk (FK)    │──┐      ├─────────────────┤         │ recorded_by(FK) │──┐ │
│ entity_type     │  │      │ id (PK)         │         │ created_at      │  │ │
│ entity_id       │  │      │ transaction_date│         └─────────────────┘  │ │
│ action          │  │      │ type            │                              │ │
│ old_value       │  │      │ amount          │         ┌─────────────────┐  │ │
│ new_value       │  │      │ description     │         │  Notifications  │  │ │
│ timestamp       │  │      │ recorded_by(FK) │──┐      ├─────────────────┤  │ │
└─────────────────┘  │      │ balance_after   │  │      │ id (PK)         │  │ │
                     │      │ created_at      │  │      │ user_fk (FK)    │──┘ │
                     └──────┤ created_at      │  └──────│ type            │    │
                            └─────────────────┘         │ message         │    │
                                                         │ link            │    │
                                                         │ is_read         │    │
                                                         │ created_at      │    │
                                                         └─────────────────┘    │
                                                                                │
                            All FKs referencing Users ──────────────────────────┘
```

---

## Table Definitions

### 1. users

Stores user account information and authentication data.

```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    username VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    full_name VARCHAR(255) NOT NULL,
    role_fk INTEGER NOT NULL REFERENCES roles(id),
    is_active BOOLEAN DEFAULT true,
    must_change_password BOOLEAN DEFAULT false,
    failed_login_attempts INTEGER DEFAULT 0,
    last_login_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT chk_username_length CHECK (LENGTH(username) >= 3),
    CONSTRAINT chk_email_format CHECK (email ~* '^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$')
);

CREATE INDEX idx_users_username ON users(username);
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_role ON users(role_fk);
```

**Fields:**
- `id`: Primary key, auto-increment
- `username`: Unique username, 3-50 characters
- `email`: Unique email address
- `password_hash`: Bcrypt hashed password
- `full_name`: User's full name
- `role_fk`: Foreign key to roles table
- `is_active`: Account status (true = active, false = deactivated)
- `must_change_password`: Force password change on next login
- `failed_login_attempts`: Counter for account lockout
- `last_login_at`: Timestamp of last successful login
- `created_at`: Account creation timestamp
- `updated_at`: Last modification timestamp

---

### 2. roles

Defines user roles and permissions.

```sql
CREATE TABLE roles (
    id SERIAL PRIMARY KEY,
    role_name VARCHAR(50) UNIQUE NOT NULL,
    description TEXT,
    permissions JSONB NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Insert default roles
INSERT INTO roles (role_name, description, permissions) VALUES
('Super Admin', 'Full system access including user management',
 '{"users": "crud", "leases": "crud", "properties": "crud", "payments": "crud", "reports": "crud", "settings": "crud"}'::jsonb),
('Lease Administrator', 'Manage leases and properties',
 '{"users": "r", "leases": "crud", "properties": "crud", "payments": "r", "reports": "r", "settings": "r"}'::jsonb),
('Finance User', 'Manage payments and view financial reports',
 '{"users": "r", "leases": "r", "properties": "r", "payments": "crud", "reports": "crud", "settings": "r"}'::jsonb),
('Auditor', 'Read-only access for audit purposes',
 '{"users": "r", "leases": "r", "properties": "r", "payments": "r", "reports": "r", "settings": "r"}'::jsonb);
```

**Fields:**
- `id`: Primary key, auto-increment
- `role_name`: Unique role name
- `description`: Role description
- `permissions`: JSONB object defining permissions (c=create, r=read, u=update, d=delete)
- `created_at`: Creation timestamp
- `updated_at`: Last modification timestamp

---

### 3. categories

Lease and property categories.

```sql
CREATE TABLE categories (
    id SERIAL PRIMARY KEY,
    category_name VARCHAR(50) UNIQUE NOT NULL,
    description TEXT,
    display_order INTEGER DEFAULT 0,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Insert default categories (from existing enum)
INSERT INTO categories (category_name, description, display_order) VALUES
('COMMERCIAL', 'Commercial property leases', 1),
('OFFICE', 'Office space leases', 2),
('RETAIL', 'Retail location leases', 3),
('RESIDENTIAL', 'Residential property leases', 4),
('MIXED', 'Mixed-use property leases', 5);

CREATE INDEX idx_categories_name ON categories(category_name);
```

**Fields:**
- `id`: Primary key, auto-increment
- `category_name`: Unique category name
- `description`: Category description
- `display_order`: Sort order for display
- `is_active`: Whether category is active (prevents deletion, allows deactivation)
- `created_at`: Creation timestamp
- `updated_at`: Last modification timestamp

---

### 4. properties

Property/location master data.

```sql
CREATE TABLE properties (
    id SERIAL PRIMARY KEY,
    property_id VARCHAR(50) UNIQUE NOT NULL,
    name VARCHAR(255) NOT NULL,
    category_fk INTEGER NOT NULL REFERENCES categories(id),
    address TEXT,
    city VARCHAR(100),
    province VARCHAR(50),
    postal_code VARCHAR(20),
    country VARCHAR(50) DEFAULT 'Canada',
    status VARCHAR(20) DEFAULT 'Available',
    notes TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by INTEGER REFERENCES users(id),
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_by INTEGER REFERENCES users(id),
    CONSTRAINT chk_property_status CHECK (status IN ('Available', 'Leased', 'Inactive'))
);

CREATE INDEX idx_properties_id ON properties(property_id);
CREATE INDEX idx_properties_category ON properties(category_fk);
CREATE INDEX idx_properties_status ON properties(status);
```

**Fields:**
- `id`: Primary key, auto-increment
- `property_id`: Business property identifier (e.g., "PROP-001", store number)
- `name`: Property name or description
- `category_fk`: Foreign key to categories table
- `address`, `city`, `province`, `postal_code`, `country`: Location details
- `status`: Current status (Available, Leased, Inactive)
- `notes`: Additional notes about the property
- `created_at`, `created_by`: Creation timestamp and user
- `updated_at`, `updated_by`: Last modification timestamp and user

---

### 5. lease_records

Core lease information (migrated from LeaseRecord.java).

```sql
CREATE TABLE lease_records (
    id SERIAL PRIMARY KEY,
    lease_id VARCHAR(50) UNIQUE NOT NULL,
    property_fk INTEGER NOT NULL REFERENCES properties(id),
    category_fk INTEGER NOT NULL REFERENCES categories(id),
    start_date DATE NOT NULL,
    end_date DATE NOT NULL,
    monthly_rent DECIMAL(10,2) NOT NULL,
    is_active BOOLEAN DEFAULT true,
    notes TEXT,
    deleted_at TIMESTAMP,
    deleted_by INTEGER REFERENCES users(id),
    deletion_reason TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by INTEGER REFERENCES users(id),
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_by INTEGER REFERENCES users(id),
    CONSTRAINT chk_dates CHECK (end_date > start_date),
    CONSTRAINT chk_monthly_rent CHECK (monthly_rent > 0)
);

CREATE INDEX idx_leases_lease_id ON lease_records(lease_id);
CREATE INDEX idx_leases_property ON lease_records(property_fk);
CREATE INDEX idx_leases_category ON lease_records(category_fk);
CREATE INDEX idx_leases_dates ON lease_records(start_date, end_date);
CREATE INDEX idx_leases_active ON lease_records(is_active) WHERE is_active = true;
CREATE INDEX idx_leases_not_deleted ON lease_records(deleted_at) WHERE deleted_at IS NULL;
```

**Fields:**
- `id`: Primary key, auto-increment
- `lease_id`: Business lease identifier (e.g., "LEASE-001")
- `property_fk`: Foreign key to properties table
- `category_fk`: Foreign key to categories table
- `start_date`: Lease start date
- `end_date`: Lease end date
- `monthly_rent`: Monthly rent amount (supports decimals)
- `is_active`: Whether lease is currently active
- `notes`: Additional notes about the lease
- `deleted_at`: Soft delete timestamp (NULL = not deleted)
- `deleted_by`: User who deleted the record
- `deletion_reason`: Reason for deletion
- `created_at`, `created_by`: Creation timestamp and user
- `updated_at`, `updated_by`: Last modification timestamp and user

---

### 6. payments

Payment records for lease rent.

```sql
CREATE TABLE payments (
    id SERIAL PRIMARY KEY,
    lease_fk INTEGER NOT NULL REFERENCES lease_records(id),
    payment_date DATE NOT NULL,
    amount_paid DECIMAL(10,2) NOT NULL,
    payment_method VARCHAR(50) NOT NULL,
    reference_number VARCHAR(100),
    status VARCHAR(20) DEFAULT 'Completed',
    notes TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    recorded_by INTEGER REFERENCES users(id),
    CONSTRAINT chk_amount_paid CHECK (amount_paid > 0),
    CONSTRAINT chk_payment_method CHECK (payment_method IN ('Check', 'Wire Transfer', 'ACH', 'Cash', 'Credit Card', 'Other')),
    CONSTRAINT chk_payment_status CHECK (status IN ('Pending', 'Completed', 'Failed', 'Cancelled'))
);

CREATE INDEX idx_payments_lease ON payments(lease_fk);
CREATE INDEX idx_payments_date ON payments(payment_date);
CREATE INDEX idx_payments_status ON payments(status);
```

**Fields:**
- `id`: Primary key, auto-increment
- `lease_fk`: Foreign key to lease_records table
- `payment_date`: Date payment was made
- `amount_paid`: Amount paid
- `payment_method`: Method of payment
- `reference_number`: Check number, transaction ID, etc.
- `status`: Payment status
- `notes`: Additional notes
- `created_at`: Record creation timestamp
- `recorded_by`: User who recorded the payment

---

### 7. fund_transactions

Fund balance tracking (migrated from LeaseRecordList.java).

```sql
CREATE TABLE fund_transactions (
    id SERIAL PRIMARY KEY,
    transaction_date DATE NOT NULL,
    transaction_type VARCHAR(20) NOT NULL,
    amount DECIMAL(10,2) NOT NULL,
    description TEXT,
    balance_after DECIMAL(10,2) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    recorded_by INTEGER REFERENCES users(id),
    CONSTRAINT chk_transaction_type CHECK (transaction_type IN ('Deposit', 'Payment', 'Adjustment', 'Refund'))
);

CREATE INDEX idx_fund_trans_date ON fund_transactions(transaction_date);
CREATE INDEX idx_fund_trans_type ON fund_transactions(transaction_type);
```

**Fields:**
- `id`: Primary key, auto-increment
- `transaction_date`: Date of transaction
- `transaction_type`: Type of transaction (Deposit, Payment, Adjustment, Refund)
- `amount`: Transaction amount (positive for deposits, negative for payments)
- `description`: Transaction description
- `balance_after`: Fund balance after this transaction
- `created_at`: Record creation timestamp
- `recorded_by`: User who recorded the transaction

---

### 8. audit_log

Comprehensive audit trail for all data changes.

```sql
CREATE TABLE audit_log (
    id SERIAL PRIMARY KEY,
    user_fk INTEGER REFERENCES users(id),
    entity_type VARCHAR(50) NOT NULL,
    entity_id INTEGER NOT NULL,
    action VARCHAR(20) NOT NULL,
    old_value JSONB,
    new_value JSONB,
    ip_address VARCHAR(45),
    user_agent TEXT,
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT chk_action CHECK (action IN ('CREATE', 'UPDATE', 'DELETE', 'LOGIN', 'LOGOUT', 'EXPORT'))
);

CREATE INDEX idx_audit_user ON audit_log(user_fk);
CREATE INDEX idx_audit_entity ON audit_log(entity_type, entity_id);
CREATE INDEX idx_audit_timestamp ON audit_log(timestamp);
CREATE INDEX idx_audit_action ON audit_log(action);
```

**Fields:**
- `id`: Primary key, auto-increment
- `user_fk`: User who performed the action
- `entity_type`: Type of entity (User, Lease, Property, Payment, etc.)
- `entity_id`: ID of the affected entity
- `action`: Action performed (CREATE, UPDATE, DELETE, etc.)
- `old_value`: JSONB of old values (for UPDATE)
- `new_value`: JSONB of new values (for CREATE, UPDATE)
- `ip_address`: IP address of the user
- `user_agent`: Browser/client user agent
- `timestamp`: When the action occurred

---

### 9. notifications

User notifications and alerts.

```sql
CREATE TABLE notifications (
    id SERIAL PRIMARY KEY,
    user_fk INTEGER NOT NULL REFERENCES users(id),
    notification_type VARCHAR(50) NOT NULL,
    title VARCHAR(255) NOT NULL,
    message TEXT NOT NULL,
    link VARCHAR(500),
    is_read BOOLEAN DEFAULT false,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    read_at TIMESTAMP,
    CONSTRAINT chk_notification_type CHECK (notification_type IN
        ('LeaseExpiring', 'PaymentDue', 'PaymentOverdue', 'LowFunds', 'SystemAlert', 'General'))
);

CREATE INDEX idx_notifications_user ON notifications(user_fk);
CREATE INDEX idx_notifications_unread ON notifications(user_fk, is_read) WHERE is_read = false;
CREATE INDEX idx_notifications_created ON notifications(created_at);
```

**Fields:**
- `id`: Primary key, auto-increment
- `user_fk`: Recipient user
- `notification_type`: Type of notification
- `title`: Notification title
- `message`: Notification message
- `link`: Optional link to related entity
- `is_read`: Whether notification has been read
- `created_at`: Creation timestamp
- `read_at`: When notification was read

---

### 10. system_settings

Application configuration settings.

```sql
CREATE TABLE system_settings (
    id SERIAL PRIMARY KEY,
    setting_key VARCHAR(100) UNIQUE NOT NULL,
    setting_value TEXT NOT NULL,
    setting_type VARCHAR(20) NOT NULL,
    description TEXT,
    is_system BOOLEAN DEFAULT false,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_by INTEGER REFERENCES users(id),
    CONSTRAINT chk_setting_type CHECK (setting_type IN ('string', 'number', 'boolean', 'json'))
);

-- Insert default settings
INSERT INTO system_settings (setting_key, setting_value, setting_type, description, is_system) VALUES
('company_name', 'ABC Company', 'string', 'Company name', false),
('currency', 'CAD', 'string', 'Default currency', false),
('date_format', 'DD/MM/YYYY', 'string', 'Default date format', false),
('session_timeout', '480', 'number', 'Session timeout in minutes', true),
('password_min_length', '8', 'number', 'Minimum password length', true),
('backup_retention_days', '30', 'number', 'Number of days to retain backups', true);

CREATE INDEX idx_settings_key ON system_settings(setting_key);
```

**Fields:**
- `id`: Primary key, auto-increment
- `setting_key`: Unique setting identifier
- `setting_value`: Setting value (stored as text)
- `setting_type`: Data type for proper parsing
- `description`: Setting description
- `is_system`: Whether setting is system-managed (cannot be deleted)
- `updated_at`: Last modification timestamp
- `updated_by`: User who last modified the setting

---

## Views

### 1. active_leases_view

Pre-joined view of active leases with property and category information.

```sql
CREATE VIEW active_leases_view AS
SELECT
    lr.id,
    lr.lease_id,
    lr.start_date,
    lr.end_date,
    lr.monthly_rent,
    lr.is_active,
    lr.created_at,
    p.property_id,
    p.name AS property_name,
    p.address,
    p.city,
    c.category_name,
    CURRENT_DATE - lr.end_date AS days_until_expiry,
    u.full_name AS created_by_name
FROM lease_records lr
JOIN properties p ON lr.property_fk = p.id
JOIN categories c ON lr.category_fk = c.id
LEFT JOIN users u ON lr.created_by = u.id
WHERE lr.is_active = true
  AND lr.deleted_at IS NULL;
```

### 2. payment_summary_view

Summary of payments by lease.

```sql
CREATE VIEW payment_summary_view AS
SELECT
    lr.id AS lease_id,
    lr.lease_id,
    lr.monthly_rent,
    COUNT(p.id) AS payment_count,
    COALESCE(SUM(p.amount_paid), 0) AS total_paid,
    lr.monthly_rent * EXTRACT(MONTH FROM AGE(LEAST(lr.end_date, CURRENT_DATE), lr.start_date)) AS expected_total,
    lr.monthly_rent * EXTRACT(MONTH FROM AGE(LEAST(lr.end_date, CURRENT_DATE), lr.start_date)) - COALESCE(SUM(p.amount_paid), 0) AS outstanding_balance
FROM lease_records lr
LEFT JOIN payments p ON lr.id = p.lease_fk AND p.status = 'Completed'
WHERE lr.deleted_at IS NULL
GROUP BY lr.id, lr.lease_id, lr.monthly_rent, lr.start_date, lr.end_date;
```

---

## Database Functions

### 1. Function: Get Current Fund Balance

```sql
CREATE OR REPLACE FUNCTION get_current_fund_balance()
RETURNS DECIMAL(10,2) AS $$
DECLARE
    current_balance DECIMAL(10,2);
BEGIN
    SELECT COALESCE(MAX(balance_after), 0) INTO current_balance
    FROM fund_transactions
    ORDER BY transaction_date DESC, created_at DESC
    LIMIT 1;

    RETURN current_balance;
END;
$$ LANGUAGE plpgsql;
```

### 2. Trigger: Update updated_at Timestamp

```sql
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = CURRENT_TIMESTAMP;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Apply to all tables with updated_at column
CREATE TRIGGER update_users_updated_at BEFORE UPDATE ON users
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_properties_updated_at BEFORE UPDATE ON properties
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_leases_updated_at BEFORE UPDATE ON lease_records
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();
```

### 3. Trigger: Audit Trail Auto-Creation

```sql
CREATE OR REPLACE FUNCTION create_audit_log()
RETURNS TRIGGER AS $$
BEGIN
    IF (TG_OP = 'DELETE') THEN
        INSERT INTO audit_log (entity_type, entity_id, action, old_value)
        VALUES (TG_TABLE_NAME, OLD.id, 'DELETE', row_to_json(OLD));
        RETURN OLD;
    ELSIF (TG_OP = 'UPDATE') THEN
        INSERT INTO audit_log (entity_type, entity_id, action, old_value, new_value)
        VALUES (TG_TABLE_NAME, NEW.id, 'UPDATE', row_to_json(OLD), row_to_json(NEW));
        RETURN NEW;
    ELSIF (TG_OP = 'INSERT') THEN
        INSERT INTO audit_log (entity_type, entity_id, action, new_value)
        VALUES (TG_TABLE_NAME, NEW.id, 'CREATE', row_to_json(NEW));
        RETURN NEW;
    END IF;
END;
$$ LANGUAGE plpgsql;

-- Apply to audited tables
CREATE TRIGGER audit_lease_records AFTER INSERT OR UPDATE OR DELETE ON lease_records
    FOR EACH ROW EXECUTE FUNCTION create_audit_log();

CREATE TRIGGER audit_payments AFTER INSERT OR UPDATE OR DELETE ON payments
    FOR EACH ROW EXECUTE FUNCTION create_audit_log();
```

---

## Data Migration from Current System

### Migration Script Outline

```sql
-- 1. Create temporary staging table for JSON import
CREATE TEMP TABLE json_import_staging (
    data JSONB
);

-- 2. Import JSON data (application layer would populate this)
-- INSERT INTO json_import_staging (data) VALUES ('...json content...');

-- 3. Extract and insert categories (if not already present)
-- Categories should already exist from initial schema setup

-- 4. Extract and insert properties
INSERT INTO properties (property_id, name, category_fk, status, created_at)
SELECT DISTINCT
    (record->>'propID')::VARCHAR,
    'Property ' || (record->>'propID'),
    (SELECT id FROM categories WHERE category_name = (record->>'category')::VARCHAR),
    CASE WHEN (record->>'isCurrent')::BOOLEAN THEN 'Leased' ELSE 'Available' END,
    CURRENT_TIMESTAMP
FROM json_import_staging, jsonb_array_elements(data->'records') AS record
ON CONFLICT (property_id) DO NOTHING;

-- 5. Extract and insert lease records
INSERT INTO lease_records (
    lease_id, property_fk, category_fk, start_date, end_date,
    monthly_rent, is_active, created_at
)
SELECT
    'LEASE-' || (record->>'leaseID'),
    (SELECT id FROM properties WHERE property_id = (record->>'propID')::VARCHAR),
    (SELECT id FROM categories WHERE category_name = (record->>'category')::VARCHAR),
    TO_DATE(record->>'startDate', 'DD/MM/YYYY'),
    TO_DATE(record->>'endDate', 'DD/MM/YYYY'),
    (record->>'monthlyPay')::DECIMAL,
    (record->>'isCurrent')::BOOLEAN,
    CURRENT_TIMESTAMP
FROM json_import_staging, jsonb_array_elements(data->'records') AS record;

-- 6. Verify migration
SELECT
    (SELECT COUNT(*) FROM properties) AS property_count,
    (SELECT COUNT(*) FROM lease_records) AS lease_count,
    (SELECT COUNT(*) FROM lease_records WHERE is_active = true) AS active_lease_count;
```

---

## Backup and Maintenance

### Daily Backup Script

```bash
#!/bin/bash
# Daily backup script
BACKUP_DIR="/backups/lease-mgmt"
DATE=$(date +%Y%m%d_%H%M%S)
FILENAME="leasemgmt_backup_$DATE.sql"

# Create backup
pg_dump -h localhost -U leasemgmt_user leasemgmt_db > "$BACKUP_DIR/$FILENAME"

# Compress backup
gzip "$BACKUP_DIR/$FILENAME"

# Delete backups older than 30 days
find "$BACKUP_DIR" -name "*.sql.gz" -mtime +30 -delete

echo "Backup completed: $FILENAME.gz"
```

### Database Maintenance Tasks

```sql
-- Weekly: Update statistics
ANALYZE;

-- Weekly: Rebuild indexes
REINDEX DATABASE leasemgmt_db;

-- Monthly: Vacuum database
VACUUM ANALYZE;

-- Quarterly: Full vacuum (requires downtime)
VACUUM FULL;
```

---

## Performance Optimization

### Recommended Indexes

All critical indexes have been defined in table definitions above. Additional indexes based on query patterns:

```sql
-- Composite index for lease search by date range and category
CREATE INDEX idx_leases_search ON lease_records(category_fk, start_date, end_date, is_active)
WHERE deleted_at IS NULL;

-- Index for finding expiring leases
CREATE INDEX idx_leases_expiring ON lease_records(end_date)
WHERE is_active = true AND deleted_at IS NULL AND end_date > CURRENT_DATE;

-- Index for payment lookups by date range
CREATE INDEX idx_payments_date_range ON payments(payment_date, status, lease_fk);
```

### Query Optimization Tips

1. Use prepared statements to enable query plan caching
2. Limit result sets with proper pagination
3. Use EXISTS instead of COUNT when checking for existence
4. Avoid SELECT * - specify only needed columns
5. Use EXPLAIN ANALYZE to identify slow queries

---

## Security Considerations

1. **Row-Level Security (RLS)**: Implement if multiple companies use same database
2. **Encrypted Columns**: Consider encrypting sensitive financial data
3. **Connection Security**: Always use SSL/TLS for database connections
4. **Principle of Least Privilege**: Grant minimum necessary permissions to application user
5. **SQL Injection Prevention**: Always use parameterized queries via ORM
6. **Backup Encryption**: Encrypt backup files at rest

---

## Conclusion

This database schema provides:
- **Data Integrity**: Foreign keys, constraints, and transactions
- **Audit Trail**: Comprehensive logging of all changes
- **Performance**: Optimized indexes for common queries
- **Scalability**: Normalized structure supports growth
- **Migration Path**: Clear mapping from current JSON format
- **Security**: Role-based access and audit logging
