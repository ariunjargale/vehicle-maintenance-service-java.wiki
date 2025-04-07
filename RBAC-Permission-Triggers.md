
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
