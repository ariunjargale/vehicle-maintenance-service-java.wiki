## 📚 Context Setup

To implement secure, user-aware operations at the database level, a custom application context named `LOGIN_CTX` is used. This allows the database to remember which user is currently active during a session. The context is utilized by audit triggers and permission-checking triggers to ensure actions are logged and validated correctly.

### 🧩 Purpose
- Associate the current session with a user ID.
- Provide user context to triggers and procedures.
- Enforce access control dynamically via `SYS_CONTEXT`.

### 💡 Where it's used:
- **Audit triggers** use `SYS_CONTEXT('LOGIN_CTX', 'USER_ID')` to log who performed the action.
- **Permission triggers** verify user access using their role via this same context.
- **Login procedures** such as `user_pkg.login` set the context using `DBMS_SESSION.SET_CONTEXT` after authentication.

### Context Declaration:
```sql
CREATE OR REPLACE CONTEXT LOGIN_CTX USING pkg_session;
```
This creates the context namespace `LOGIN_CTX` managed by the `pkg_session` package (or other backend logic).

### Example: Set user ID into context
```sql
DBMS_SESSION.SET_CONTEXT('LOGIN_CTX', 'USER_ID', <user_id>);
```
Typically called right after successful login.

### Example: Read from context in trigger
```sql
v_user_id := SYS_CONTEXT('LOGIN_CTX', 'USER_ID');
```
Used in audit and RBAC triggers to determine the acting user.

✅ This allows centralized, dynamic security enforcement at the DB level without passing parameters into each trigger or procedure manually.sql
CREATE OR REPLACE CONTEXT LOGIN_CTX USING pkg_session;
```

### Usage:
```sql
DBMS_SESSION.SET_CONTEXT('LOGIN_CTX', 'USER_ID', <user_id>);
```
Used in triggers and procedures to identify the acting user.