
## 🟢 Context Setup

A custom application context `LOGIN_CTX` is defined to track the currently logged-in user within a session.

### Context:
```sql
CREATE OR REPLACE CONTEXT login_ctx USING user_pkg;
```

### Usage:
```sql
DBMS_SESSION.SET_CONTEXT('LOGIN_CTX', 'USER_ID', v_user_id);
```
Used in triggers and procedures to identify the acting user.