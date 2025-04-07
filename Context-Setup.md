
## 🟢 Context Setup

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