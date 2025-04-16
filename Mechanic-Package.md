## 📚 Mechanic Management Package (`mechanic_pkg`)

This package provides full CRUD operations and advanced search/filtering for mechanics in the system. It includes appointment tracking, specialization-based filters, and logic to prevent deletion if future appointments exist.

---

### 📘 Functions

#### `fn_get_active_mechanics`
```sql
FUNCTION fn_get_active_mechanics RETURN SYS_REFCURSOR;

```
- Returns all active mechanics along with their appointment count. 
- Joined with appointment table using LEFT JOIN and grouped by mechanic details.

---

#### `fn_get_mechanic_by_id`
```sql
FUNCTION fn_get_mechanic_by_id (
  p_mechanic_id IN NUMBER
) RETURN SYS_REFCURSOR;

```
- Fetches a single active mechanic by their ID.

---

#### `fn_search_mechanics`
```sql
FUNCTION fn_search_mechanics (
  p_search_term IN VARCHAR2
) RETURN SYS_REFCURSOR;

```
- Performs a case-insensitive search across name, phone, and specialization. 
- Includes appointment count.

---

#### `fn_get_mechanics_by_specialization`
```sql
FUNCTION fn_get_mechanics_by_specialization (
  p_specialization IN VARCHAR2
) RETURN SYS_REFCURSOR;

```
- Returns mechanics filtered by specialization, including appointment counts.

---

#### `fn_can_delete_mechanic`
```sql
FUNCTION fn_can_delete_mechanic (
  p_mechanic_id IN NUMBER
) RETURN BOOLEAN;

```
- Checks if the mechanic has future appointments (status 'S' or 'I'). If none, returns TRUE.

---

#### `fn_get_mechanic_appointment_count`
```sql
FUNCTION fn_get_mechanic_appointment_count (
  p_mechanic_id IN NUMBER
) RETURN NUMBER;

```
- Returns the count of active appointments tied to the mechanic.

---

### 🛠 Procedures

#### `sp_create_mechanic`
```sql
PROCEDURE sp_create_mechanic (
  p_name IN VARCHAR2,
  p_phone IN VARCHAR2,
  p_specialization IN VARCHAR2
);

```
- Creates a new mechanic with validation for required fields.

---

#### `sp_update_mechanic`
```sql
PROCEDURE sp_update_mechanic (
  p_mechanic_id IN NUMBER,
  p_name IN VARCHAR2,
  p_phone IN VARCHAR2,
  p_specialization IN VARCHAR2
);

```
- Updates an existing mechanic’s details. Checks that the mechanic is active before proceeding.
---

#### `sp_delete_mechanic`
```sql
PROCEDURE sp_delete_mechanic (
  p_mechanic_id IN NUMBER
);

```
- Soft-deletes a mechanic by setting is_active = 0. 
- Prevents deletion if the mechanic has future appointments.
---

### 📎 Notes

- Soft Deletion: Mechanics are never physically deleted. Instead, is_active is set to 0 for safe rollback and auditing.

- Prevent Deletion with Appointments: sp_delete_mechanic calls fn_can_delete_mechanic to block deletion if any future appointments exist (status_id IN ('S', 'I') and appointment date is in the future).

- Appointment Count: Many functions (fn_get_active_mechanics, fn_search_mechanics, etc.) return the count of active appointments alongside mechanic details.

- Validation: sp_create_mechanic and sp_update_mechanic enforce that name and phone are not null or empty. Attempting to insert/update with blank values will raise custom errors.

- Consistent Output: All data-returning functions use SYS_REFCURSOR for easy UI integration (JavaFX tables, etc.).

- Safe Transactions: All procedures include EXCEPTION blocks with ROLLBACK and RAISE, ensuring database consistency and error propagation.
---

# 🧪 PL/SQL Test Blocks for `mechanic_pkg`

This document includes anonymous PL/SQL blocks for testing procedures and functions in the `mechanic_pkg` package. Update parameter values as needed for your environment.

---

## 📦 mechanic_pkg – Mechanic Management

### ➕ Add New Mechanic
```sql
BEGIN
  mechanic_pkg.sp_create_mechanic(
    p_name => 'John Smith',
    p_phone => '1234567890',
    p_specialization => 'Engine Repair'
  );
  DBMS_OUTPUT.PUT_LINE('Mechanic created successfully');
END;

```

### 🔍 Search Mechanics
```sql
DECLARE
  v_cursor SYS_REFCURSOR;
BEGIN
  v_cursor := mechanic_pkg.fn_search_mechanics('Smith');
  -- Loop and display result
END;

```

### ✏️ Update Mechanic
```sql
BEGIN
  mechanic_pkg.sp_update_mechanic(
    p_mechanic_id => 43,  -- Update with actual ID
    p_name => 'John Smith Jr',
    p_phone => '1234567890',
    p_specialization => 'Advanced Engine Repair'
  );
  DBMS_OUTPUT.PUT_LINE('Mechanic updated successfully');
END;

```

### 📄 Get All Active Mechanics
```sql
DECLARE
  v_cursor SYS_REFCURSOR;
BEGIN
  v_cursor := mechanic_pkg.fn_get_active_mechanics;
  -- Fetch each mechanic with appointment count
END;

```

### 🗑️ Delete Mechanic
```sql
BEGIN
  mechanic_pkg.sp_delete_mechanic(43); -- Replace with valid ID
  DBMS_OUTPUT.PUT_LINE('Mechanic deleted successfully');
END;


```

📎 Notes:
- Run `SET SERVEROUTPUT ON` in your SQL Developer or tool to see `DBMS_OUTPUT`.