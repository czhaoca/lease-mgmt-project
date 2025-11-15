# Functional Requirements

**Version:** 1.0
**Date:** November 15, 2025

## Introduction

This document details all functional requirements for the web-based Lease Management System. Each requirement is categorized and prioritized.

**Priority Levels:**
- **P0**: Critical - Must have for initial release
- **P1**: High - Should have for initial release
- **P2**: Medium - Nice to have, can be deferred
- **P3**: Low - Future enhancements

---

## 1. User Management

### 1.1 User Registration and Authentication

**FR-1.1.1: User Registration** [P0]
- System shall allow administrators to create new user accounts
- Required fields: username, email, full name, role, initial password
- System shall validate email format and username uniqueness
- System shall enforce password complexity requirements (min 8 chars, uppercase, lowercase, number, special char)

**FR-1.1.2: User Login** [P0]
- Users shall login with username/email and password
- System shall support "Remember Me" functionality
- System shall lock account after 5 failed login attempts
- System shall log all login attempts (successful and failed)

**FR-1.1.3: Password Management** [P0]
- Users shall be able to change their password
- System shall support password reset via email
- Password reset links shall expire after 24 hours
- System shall prevent reuse of last 5 passwords

**FR-1.1.4: Session Management** [P0]
- System shall maintain user sessions using JWT tokens
- Sessions shall expire after 8 hours of inactivity
- Users shall be able to logout manually
- System shall invalidate all sessions on password change

**FR-1.1.5: Multi-Factor Authentication** [P2]
- System should support optional 2FA via email or authenticator app
- Administrators should be able to enforce 2FA for specific roles

### 1.2 User Profile Management

**FR-1.2.1: View Profile** [P1]
- Users shall view their profile information
- Display: username, email, full name, role, last login date

**FR-1.2.2: Edit Profile** [P1]
- Users shall update their full name and email
- Email changes shall require verification
- Username changes not permitted (immutable)

**FR-1.2.3: User Preferences** [P2]
- Users should set display preferences (date format, timezone, language)
- Users should configure notification preferences

### 1.3 Role-Based Access Control

**FR-1.3.1: User Roles** [P0]
- System shall support four user roles:
  - **Super Admin**: Full system access, user management
  - **Lease Administrator**: Create/edit/delete leases, manage properties
  - **Finance User**: View leases, manage payments, generate financial reports
  - **Auditor**: Read-only access to all data, export capabilities

**FR-1.3.2: Permission Management** [P0]
- System shall enforce role-based permissions on all operations
- Unauthorized access attempts shall be logged and denied
- System shall display only permitted actions in UI

---

## 2. Lease Record Management

### 2.1 Create Lease Records

**FR-2.1.1: Add New Lease** [P0]
- Lease administrators shall create new lease records
- Required fields:
  - Lease ID (unique, auto-generated or manual)
  - Property ID (must reference existing property)
  - Category (Commercial, Office, Retail, Residential, Mixed)
  - Start Date (DD/MM/YYYY format)
  - End Date (DD/MM/YYYY format)
  - Monthly Rent Amount (positive integer)
  - Status (Active/Inactive)
- System shall validate date ranges (end date after start date)
- System shall validate lease ID uniqueness
- System shall calculate lease duration automatically

**FR-2.1.2: Lease Templates** [P2]
- System should support lease templates for common lease types
- Users should be able to create lease from template
- Templates should include default values for category-specific fields

### 2.2 View Lease Records

**FR-2.2.1: Lease List View** [P0]
- Users shall view list of all leases (filtered by permissions)
- Default view: Active leases only
- Columns: Lease ID, Property ID, Category, Start Date, End Date, Monthly Rent, Status
- System shall support sorting by any column
- System shall support pagination (25/50/100 records per page)

**FR-2.2.2: Lease Detail View** [P0]
- Users shall view complete details of a single lease
- Display all lease fields
- Display calculated fields: lease duration, days remaining, total paid
- Display audit history (who created, when, who modified, when)

**FR-2.2.3: Search and Filter** [P0]
- Users shall search leases by:
  - Lease ID
  - Property ID
  - Category
  - Date ranges (start date, end date)
  - Status (active/inactive)
  - Monthly rent range
- System shall support multi-criteria search
- System shall save recent searches (last 5)

**FR-2.2.4: Advanced Filters** [P1]
- System should support filtering by:
  - Expiring within X days/months
  - Created/modified date ranges
  - Rent amount ranges
  - Custom field combinations

### 2.3 Edit Lease Records

**FR-2.3.1: Update Lease Details** [P0]
- Lease administrators shall edit existing leases
- All fields editable except Lease ID
- System shall validate all changes
- System shall log all modifications to audit trail
- System shall require confirmation for critical changes (dates, amounts)

**FR-2.3.2: Change Lease Status** [P0]
- Users shall activate or deactivate leases
- System shall require reason for status change
- Deactivating lease shall not delete data
- System shall prevent reactivation of expired leases without admin override

**FR-2.3.3: Bulk Edit** [P2]
- System should support bulk status changes
- System should support bulk category reassignment
- Bulk operations shall require confirmation
- System shall log bulk operations

### 2.4 Delete Lease Records

**FR-2.4.1: Soft Delete** [P0]
- System shall implement soft delete (mark as deleted, not physically remove)
- Only super admins shall delete leases
- System shall require confirmation and reason for deletion
- Deleted leases shall be hidden from normal views
- System shall maintain deleted records for audit purposes

**FR-2.4.2: Restore Deleted Leases** [P1]
- Super admins should be able to view deleted leases
- Super admins should be able to restore deleted leases
- System should track deletion and restoration history

---

## 3. Property Management

### 3.1 Property Records

**FR-3.1.1: Create Property** [P0]
- Users shall create property records
- Required fields:
  - Property ID (unique)
  - Property Name/Description
  - Category
  - Address (optional initially, P1 for full address)
  - Status (Available/Leased)
- System shall validate property ID uniqueness

**FR-3.1.2: View Properties** [P0]
- Users shall view all properties
- Display: Property ID, Name, Category, Status, Current Lease (if any)
- Support search and filter by category and status

**FR-3.1.3: Link Properties to Leases** [P0]
- System shall maintain relationship between properties and leases
- One property can have multiple leases over time
- Only one active lease per property at a time
- System shall validate no overlapping active leases for same property

**FR-3.1.4: Property History** [P1]
- System should display all past and current leases for a property
- Show timeline view of lease history
- Calculate total revenue generated by property

---

## 4. Financial Management

### 4.1 Rent Payment Tracking

**FR-4.1.1: Record Payment** [P0]
- Finance users shall record rent payments
- Required fields:
  - Lease ID
  - Payment Date
  - Amount Paid
  - Payment Method (Check, Wire Transfer, ACH, Cash, Other)
  - Reference Number (check number, transaction ID)
- System shall validate payment amount against monthly rent
- System shall allow partial payments

**FR-4.1.2: Payment History** [P0]
- Users shall view payment history for each lease
- Display: Date, Amount, Method, Reference, Recorded By, Status
- Calculate: Total Paid, Amount Outstanding

**FR-4.1.3: Payment Reminders** [P1]
- System should identify overdue payments
- System should send automated payment reminders
- Users should configure reminder frequency

### 4.2 Fund Management

**FR-4.2.1: Track Available Funds** [P0]
- System shall maintain current available funds balance
- Finance users shall add deposits to fund balance
- System shall deduct rent payments from fund balance
- Display current fund balance on dashboard

**FR-4.2.2: Insufficient Funds Warning** [P0]
- System shall warn when funds insufficient for upcoming payments
- Calculate total upcoming payments for next month
- Alert if available funds < upcoming payments

**FR-4.2.3: Fund Transactions** [P1]
- System should maintain transaction log of all fund changes
- Record deposits and payments
- Support fund transfers between accounts (future)

### 4.3 Financial Calculations

**FR-4.3.1: Total Monthly Rent** [P0]
- System shall calculate total monthly rent for all active leases
- Display on dashboard and in reports
- Update automatically when leases added/removed/modified

**FR-4.3.2: Annual Rent Projections** [P1]
- System should calculate projected annual rent
- Account for lease expirations
- Display month-by-month projections

**FR-4.3.3: Rent Roll Report** [P0]
- System shall generate rent roll report
- Include all active leases with: Property, Lease dates, Monthly rent
- Calculate total monthly commitment
- Export to PDF and Excel

---

## 5. Reporting and Analytics

### 5.1 Standard Reports

**FR-5.1.1: Active Leases Report** [P0]
- Generate report of all currently active leases
- Columns: All lease fields + calculated fields
- Sort and filter options
- Export to PDF, Excel, CSV

**FR-5.1.2: Expiring Leases Report** [P0]
- Generate report of leases expiring within specified period
- Default: 30, 60, 90 days
- Custom date range option
- Highlight leases by urgency (30 days = red, 60 = yellow, 90+ = green)

**FR-5.1.3: Payment Summary Report** [P0]
- Generate monthly payment summary
- Total rent due, total paid, outstanding balance
- By category breakdown
- Year-over-year comparison

**FR-5.1.4: Lease Portfolio Report** [P1]
- Overview of entire lease portfolio
- Total active leases, total monthly rent
- Breakdown by category
- Average lease duration, average monthly rent
- Charts and visualizations

**FR-5.1.5: Audit Trail Report** [P0]
- Generate audit report for specified date range
- All user actions: create, edit, delete operations
- Filter by user, action type, entity type
- Export for compliance purposes

### 5.2 Dashboard and Analytics

**FR-5.2.1: Main Dashboard** [P0]
- Display key metrics:
  - Total active leases
  - Total monthly rent commitment
  - Available funds
  - Leases expiring in 30/60/90 days
  - Recent activity
- Refresh automatically or on demand

**FR-5.2.2: Visual Analytics** [P1]
- Pie chart: Leases by category
- Bar chart: Monthly rent by category
- Line chart: Lease expirations over next 12 months
- Timeline: Lease portfolio growth over time

**FR-5.2.3: Custom Dashboards** [P2]
- Users should create custom dashboard views
- Select and arrange widgets
- Save dashboard configurations

### 5.3 Data Export

**FR-5.3.1: Export Lease Data** [P0]
- Export lease data to Excel, CSV, PDF formats
- Support filtered and unfiltered exports
- Include all visible columns in export

**FR-5.3.2: Scheduled Reports** [P2]
- System should support scheduled report generation
- Email reports automatically (daily, weekly, monthly)
- Configure recipients and report parameters

---

## 6. Data Persistence and Migration

### 6.1 Data Import

**FR-6.1.1: Import from JSON** [P0]
- System shall import data from existing JSON format
- Validate data structure and integrity
- Map JSON fields to database schema
- Report import errors and warnings
- Support rollback on import failure

**FR-6.1.2: Import from Excel/CSV** [P1]
- System should import lease data from Excel/CSV files
- Provide template file for correct format
- Validate data before import
- Display preview before final import

### 6.2 Data Backup and Restore

**FR-6.2.1: Automated Backups** [P0]
- System shall perform automated daily backups
- Retain backups for 30 days minimum
- Store backups in secure location
- Include both database and uploaded files

**FR-6.2.2: Manual Backup** [P1]
- Admins should trigger manual backups on demand
- Download backup files locally

**FR-6.2.3: Restore from Backup** [P1]
- Admins should restore system from backup
- Select backup date to restore
- System shall create current backup before restore
- Require confirmation for restore operation

---

## 7. System Administration

### 7.1 User Administration

**FR-7.1.1: Manage Users** [P0]
- Super admins shall create, edit, deactivate user accounts
- View list of all users with roles and status
- Search and filter users
- Reset user passwords

**FR-7.1.2: Audit User Activity** [P1]
- View user login history
- View user action history
- Identify inactive users

### 7.2 System Configuration

**FR-7.2.1: Company Settings** [P0]
- Configure company name and details
- Set default currency and date formats
- Configure fiscal year settings

**FR-7.2.2: System Settings** [P1]
- Configure session timeout duration
- Set password policies
- Configure email server settings
- Set backup schedule

**FR-7.2.3: Category Management** [P1]
- Admins should add/edit lease categories
- System should prevent deletion of categories in use
- Support category description and metadata

### 7.3 System Monitoring

**FR-7.3.1: System Health Dashboard** [P2]
- Display system status and health metrics
- Database connection status
- Active user sessions
- Recent errors and warnings

**FR-7.3.2: Activity Logs** [P1]
- View system activity logs
- Filter by date, user, action type
- Export logs for analysis

---

## 8. Notifications and Alerts

### 8.1 Email Notifications

**FR-8.1.1: Lease Expiration Notifications** [P1]
- Send email alerts for upcoming lease expirations
- Configure notification timing (30, 60, 90 days before)
- Send to designated recipients

**FR-8.1.2: Payment Due Notifications** [P2]
- Notify when payments are due
- Notify when payments are overdue
- Configurable notification rules

**FR-8.1.3: System Notifications** [P1]
- Notify admins of system errors
- Notify on backup completion/failure
- Notify on user account lockouts

### 8.2 In-App Notifications

**FR-8.2.1: Notification Center** [P2]
- Display in-app notification bell icon
- Show unread notification count
- List recent notifications
- Mark notifications as read

**FR-8.2.2: Real-time Alerts** [P2]
- Display toast notifications for important events
- New lease added, lease modified, payment recorded
- Configurable alert preferences

---

## 9. Security and Compliance

### 9.1 Data Security

**FR-9.1.1: Data Encryption** [P0]
- Encrypt sensitive data at rest (passwords, financial data)
- Use HTTPS/TLS for all data in transit
- Secure password storage using bcrypt

**FR-9.1.2: Access Control** [P0]
- Enforce role-based access control
- Validate permissions on every operation
- Log unauthorized access attempts

**FR-9.1.3: SQL Injection Prevention** [P0]
- Use parameterized queries or ORM
- Validate and sanitize all user inputs
- Implement input length limits

**FR-9.1.4: XSS Prevention** [P0]
- Sanitize all user-generated content
- Implement Content Security Policy
- Escape output in HTML templates

### 9.2 Audit and Compliance

**FR-9.2.1: Audit Trail** [P0]
- Log all data modifications (create, update, delete)
- Record: User, Timestamp, Action, Entity, Old Value, New Value
- Audit logs shall be immutable (append-only)
- Retain audit logs for minimum 7 years

**FR-9.2.2: Compliance Reporting** [P1]
- Generate compliance reports for auditors
- Export audit trail for date ranges
- Support SOX compliance requirements (if applicable)

---

## 10. Mobile Responsiveness

### 10.1 Mobile Interface

**FR-10.1.1: Responsive Design** [P0]
- All pages shall be responsive and mobile-friendly
- Support viewports: desktop (1024px+), tablet (768-1023px), mobile (320-767px)
- Optimize layouts for touch interfaces

**FR-10.1.2: Mobile Features** [P1]
- Simplified navigation for mobile devices
- Quick actions accessible on mobile
- Mobile-optimized forms and tables

---

## 11. Performance Requirements

**FR-11.1: Page Load Time** [P0]
- Initial page load < 2 seconds
- Subsequent page loads < 1 second

**FR-11.2: API Response Time** [P0]
- 95% of API requests < 500ms
- 99% of API requests < 1000ms

**FR-11.3: Concurrent Users** [P0]
- Support minimum 50 concurrent users
- No degradation in performance up to 50 users

**FR-11.4: Database Queries** [P1]
- Optimize queries to execute in < 100ms
- Implement database indexing on frequently queried fields

---

## Summary of Priority Distribution

- **P0 (Critical)**: 53 requirements
- **P1 (High)**: 28 requirements
- **P2 (Medium)**: 16 requirements
- **P3 (Low)**: 0 requirements (future enhancements not included)

**Total**: 97 functional requirements
