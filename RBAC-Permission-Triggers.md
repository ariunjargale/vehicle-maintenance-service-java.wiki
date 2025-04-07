
## 📚 Role-Based Access Control (RBAC) Triggers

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

---

## 📚 Permission Trigger Test Blocks

These test blocks help verify that permission-checking triggers are rejecting unauthorized actions when the user context is not permitted.

---

### 🧪 Set Session Context for Restricted User

```sql
BEGIN
  DBMS_SESSION.SET_CONTEXT('LOGIN_CTX', 'USER_ID', 2); -- Assume role_id of 2 has limited access
END;
```

---

### ❌ Try INSERT to `INVENTORY` (Expect ORA-20001)

```sql
BEGIN
  INSERT INTO inventory (item_name, quantity, price)
  VALUES ('Unauthorized Item', 10, 123.45);
END;
```

---

### ❌ Try DELETE on `CUSTOMER` (Expect ORA-20001)

```sql
BEGIN
  DELETE FROM customer
  WHERE customer_id = 1;
END;
```

---

### ✅ Set Session Context for Admin User (full access)

```sql
BEGIN
  DBMS_SESSION.SET_CONTEXT('LOGIN_CTX', 'USER_ID', 1); -- Admin user with full access
END;
```

---

### ✅ Now INSERT should work

```sql
BEGIN
  INSERT INTO inventory (item_name, quantity, price)
  VALUES ('Authorized Item', 20, 199.99);
END;
```