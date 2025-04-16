## service_pkg - Service Management Package

This package handles the creation, updating, retrieval, searching, and soft-deletion of services in the vehicle maintenance system. It includes validation logic for name uniqueness and price values, and prevents deletion of services linked to future appointments.

---

### 📘 Functions

#### `fn_get_active_services`
```sql
FUNCTION fn_get_active_services
RETURN SYS_REFCURSOR;

```
- Returns all active services sorted by name.

---

#### `fn_get_service_by_id`
```sql
FUNCTION fn_get_service_by_id (
  p_service_id IN NUMBER
) RETURN SYS_REFCURSOR;


```
- Returns a service record for a specific ID, if active.

---

#### `fn_search_services`
```sql
FUNCTION fn_search_services (
  p_search_term IN VARCHAR2
) RETURN SYS_REFCURSOR;



```
- Performs flexible, case-insensitive searching by name, type, or price.

---

#### `fn_get_service_type_name`
```sql
FUNCTION fn_get_service_type_name (
  p_service_type_id IN VARCHAR2
) RETURN VARCHAR2;


```
- Returns a human-readable name for a given service_type_id.

---

### 🛠 Procedures

#### `sp_create_service`
```sql
PROCEDURE sp_create_service (
  p_service_name IN VARCHAR2,
  p_service_type_id IN VARCHAR2,
  p_price IN NUMBER
);

```
- Checks for duplicate active service names (case-insensitive).

- Raises error if price is less than or equal to 0.

- Commits if successful, rolls back on exception.

---

#### `sp_update_service`
```sql
PROCEDURE sp_update_service (
  p_service_id IN NUMBER,
  p_service_name IN VARCHAR2,
  p_service_type_id IN VARCHAR2,
  p_price IN NUMBER
);


```
- Ensures service exists and is active.

- Validates new name is not used by another service.

- Commits or rolls back on error.

---

#### `sp_delete_service`
```sql
PROCEDURE sp_delete_service (
  p_service_id IN NUMBER
);

```
- Ensures the service is active.

- Prevents deletion if linked to any future appointment.

- Commits or rolls back on exception.

---

### 📎 Notes

- All FUNCTION calls return a SYS_REFCURSOR for compatibility with JavaFX table loading.

- Validation is enforced in both creation and update procedures.

- Soft delete keeps records in the system, allowing safe rollback and audit.

- Uses RAISE_APPLICATION_ERROR to provide meaningful feedback.

- Prevents deleting services if they’re scheduled for future appointments.

---

# 🧪 PL/SQL Test Blocks for `service_pkg`
This document includes anonymous PL/SQL blocks for testing procedures and functions in the `service_pkg` package. Update parameter values as needed for your environment.

---

### ➕ Add a new service
```sql
BEGIN
  service_pkg.sp_create_service('Test Service', '1', 79.99);
END;

```

### ✏️ Update Service
```sql
BEGIN
  service_pkg.sp_update_service(1, 'Updated Test Service', '2', 89.99);
END;

```

### ❌ Soft Delete Service
```sql
BEGIN
  service_pkg.sp_delete_service(1);
END;

```

### 📄 Get All Active Services
```sql
DECLARE
  v_cursor SYS_REFCURSOR;
BEGIN
  v_cursor := service_pkg.fn_get_active_services;
  -- FETCH loop goes here
END;

```

### 🔍 Search for Services
```sql
DECLARE
  v_cursor SYS_REFCURSOR;
BEGIN
  v_cursor := service_pkg.fn_search_services('Test');
  -- FETCH loop goes here
END;

```

### 🔎 Get Service by ID
```sql
DECLARE
  v_cursor SYS_REFCURSOR;
BEGIN
  v_cursor := service_pkg.fn_get_service_by_id(1);
  -- FETCH loop goes here
END;

```

### 🔁 Map Service Type ID
```sql
SELECT service_pkg.fn_get_service_type_name('2') FROM dual;
-- Output: Engine Repair

```

📎 Notes:
- Run `SET SERVEROUTPUT ON` in your SQL Developer or tool to see `DBMS_OUTPUT`.