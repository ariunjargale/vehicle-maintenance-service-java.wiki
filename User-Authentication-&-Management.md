## 📚 User Authentication & Management Package (`user_pkg`)

This package provides full user account management, authentication, and role-based access control utility functions and procedures. It uses soft deletion and session context to control security and access.

---

### 📘 Functions

#### `login`
```sql
FUNCTION login (
  p_username IN VARCHAR2,
  p_password IN VARCHAR2
) RETURN SYS_REFCURSOR;
```
- Authenticates user credentials.
- Sets session context using `DBMS_SESSION.SET_CONTEXT`.
- Returns user ID, username, and role.

---

#### `get_role_permissions`
```sql
FUNCTION get_role_permissions (
  p_role_id IN NUMBER
) RETURN SYS_REFCURSOR;
```
- Returns a list of permitted table actions for the specified role.

---

#### `get_users`
```sql
FUNCTION get_users RETURN SYS_REFCURSOR;
```
- Returns all active users sorted by ID.

---

#### `get_user_roles`
```sql
FUNCTION get_user_roles RETURN SYS_REFCURSOR;
```
- Returns all available roles from `user_role`.

---

#### `get_user_by_username`
```sql
FUNCTION get_user_by_username (
  p_username IN VARCHAR2
) RETURN SYS_REFCURSOR;
```
- Retrieves user details by case-insensitive match on username.

---

#### `get_user_by_id`
```sql
FUNCTION get_user_by_id (
  p_user_id IN NUMBER
) RETURN SYS_REFCURSOR;
```
- Retrieves a user record by ID.

---

### 🛠 Procedures

#### `insert_user`
```sql
PROCEDURE insert_user (
  p_username IN VARCHAR2,
  p_password IN VARCHAR2,
  p_role_id  IN NUMBER
);
```
- Adds a new user with `is_active = 1`.

---

#### `update_user`
```sql
PROCEDURE update_user (
  p_user_id  IN NUMBER,
  p_username IN VARCHAR2,
  p_role_id  IN NUMBER
);
```
- Updates the username and role ID of an existing user.

---

#### `reset_password`
```sql
PROCEDURE reset_password (
  p_user_id      IN NUMBER,
  p_new_password IN VARCHAR2
);
```
- Updates only the user's password.

---

#### `deactivate_user`
```sql
PROCEDURE deactivate_user (
  p_user_id IN NUMBER
);
```
- Performs a soft delete by setting `is_active = 0`.

---

### 📎 Notes

- Password hashing is expected to be performed in the frontend.
- The login function raises exceptions on invalid credentials or inactive accounts.
- `DBMS_SESSION.SET_CONTEXT` is used to track the current session user.

---

# 🧪 PL/SQL Test Blocks for `user_pkg`

This document includes anonymous PL/SQL blocks for testing procedures and functions in the `user_pkg` package. Update parameter values as needed for your environment.

## 📚 user_pkg – User Management

### ➕ Insert a new user
```sql
BEGIN
  user_pkg.insert_user('john_doe', '<hashed_password>', 2);
END;
```

### ✏️ Update user info
```sql
BEGIN
  user_pkg.update_user(1, 'john_updated', 3);
END;
```

### 🔒 Change password
```sql
BEGIN
  user_pkg.reset_password(1, '<new_hashed_password>');
END;
```

### ❌ Deactivate user
```sql
BEGIN
  user_pkg.deactivate_user(1);
END;
```

### 🔍 Get user by username
```sql
DECLARE
  v_cursor SYS_REFCURSOR;
BEGIN
  v_cursor := user_pkg.get_user_by_username('john_doe');
  -- Fetch results in client
END;
```

### 🔓 Login
```sql
DECLARE
  v_cursor SYS_REFCURSOR;
BEGIN
  v_cursor := user_pkg.login('john_doe', '<hashed_password>');
END;
```

---

📎 Notes:
- Replace `<hashed_password>` with the actual SHA-256 + Base64 encoded string generated in Java.
- Run `SET SERVEROUTPUT ON` in your SQL Developer or tool to see `DBMS_OUTPUT`.