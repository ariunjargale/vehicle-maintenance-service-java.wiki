## 🟢 User Authentication & Management (`user_pkg`)

This package provides procedures for managing user accounts and authentication within the system. It includes login verification, account creation, role assignment, and deactivation logic. Passwords are hashed using SHA-256 and Base64 encoded in the Java frontend before being passed to the database.

### Stored Procedures:

#### `sp_login`
```sql
PROCEDURE sp_login(
  p_username   IN VARCHAR2,
  p_password   IN VARCHAR2,
  p_result     OUT NUMBER
)
```
Verifies username and hashed password. On success, sets session context with the user ID.

#### `sp_create_user`
```sql
PROCEDURE sp_create_user(
  p_username   IN VARCHAR2,
  p_password   IN VARCHAR2,
  p_role_id    IN NUMBER
)
```
Creates a new user. Accepts SHA-256 Base64-encoded password string from frontend.

#### `sp_update_user_role`
```sql
PROCEDURE sp_update_user_role(
  p_user_id    IN NUMBER,
  p_role_id    IN NUMBER
)
```
Updates the role of an existing user.

#### `sp_reset_password`
```sql
PROCEDURE sp_reset_password(
  p_user_id        IN NUMBER,
  p_new_password   IN VARCHAR2
)
```
Updates the user's password. The new password is expected to be pre-hashed in the frontend.

#### `sp_deactivate_user`
```sql
PROCEDURE sp_deactivate_user(
  p_user_id    IN NUMBER
)
```
Soft-deletes the user by setting their active flag to false.

#### `sp_set_user_context`
```sql
PROCEDURE sp_set_user_context(
  p_user_id IN NUMBER
)
```
Sets the application context for the current session, used for permission and audit triggers.


## 🔑 Role-Based Access Control (RBAC) Triggers

These triggers enforce access control at the database level by checking if the current user has permission to perform a given action on a table. If the user lacks the necessary permission, an error is raised.

### Shared Logic:
Each trigger uses a session context variable `CURRENT_USER_ID` (set via `sp_set_user_context`) to look up the user's role and permissions in the `ROLE_PERMISSION` and `PERMISSION` tables.

### Triggers:

#### `trg_check_permission_customer`
Prevents unauthorized INSERT/UPDATE/DELETE on `CUSTOMER` table.

#### `trg_check_permission_vehicle`
Prevents unauthorized INSERT/UPDATE/DELETE on `VEHICLE` table.

#### `trg_check_permission_users`
Restricts user management operations to users with proper permissions.

#### `trg_check_permission_appointment`
Applies access control for appointment-related changes.

#### `trg_check_permission_inventory`
Prevents unauthorized inventory modifications.

#### `trg_check_permission_mechanic`
Validates user permission before updating mechanic records.

#### `trg_check_permission_service`
Restricts service-related data changes to authorized roles.


## 🔑 Audit Logging Triggers

Audit triggers track changes made to critical tables and record metadata such as the action type, affected record, and user who performed the action. The information is stored in `AUDIT_LOG` and `AUDIT_LOG_DETAIL` tables.

### Common Behavior:
- Triggered after INSERT/UPDATE/DELETE
- Reads `CURRENT_USER_ID` from context
- Records action metadata with timestamp

### Triggers:

#### `trg_audit_customer`
Logs create/update/delete actions on customers.

#### `trg_audit_vehicle`
Tracks changes to vehicle information.

#### `trg_audit_users`
Monitors user account modifications.

#### `trg_audit_appointment`
Records appointment status updates and deletions.

#### `trg_audit_inventory`
Logs stock item changes.

#### `trg_audit_mechanic`
Tracks mechanic data operations.

#### `trg_audit_service`
Audits modifications to service records.


## 🔑 Context Setup

A custom application context `app_ctx` is defined to track the currently logged-in user within a session.

### Context:
```sql
CREATE OR REPLACE CONTEXT app_ctx USING pkg_session;
```

### Usage:
```sql
DBMS_SESSION.SET_CONTEXT('app_ctx', 'CURRENT_USER_ID', <user_id>);
```
Used in triggers and procedures to identify the acting user.
