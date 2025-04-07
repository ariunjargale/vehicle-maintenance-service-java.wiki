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
