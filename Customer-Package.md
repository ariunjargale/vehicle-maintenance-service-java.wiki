## 📚 Customer Management Package (`customer_pkg`)

This package provides full CRUD operations and search functions for managing customer data in the system. It includes built-in validation for email and phone number formats, ensures email uniqueness, and safely handles soft deletion with linked vehicles and appointments.

---

### 📘 Functions

#### `fn_get_active_customers`
```sql
FUNCTION fn_get_active_customers RETURN SYS_REFCURSOR;

```
- Returns all active customers with vehicle and appointment counts.
- Uses LEFT JOIN and GROUP BY to aggregate counts.

---

#### `fn_get_customer_by_id`
```sql
FUNCTION fn_get_customer_by_id (
  p_customer_id IN NUMBER
) RETURN SYS_REFCURSOR;

```
- Returns a single customer by ID.
- Filters by is_active = 1.

---

#### `fn_search_customers`
```sql
FUNCTION fn_search_customers (
  p_search_term IN VARCHAR2
) RETURN SYS_REFCURSOR;

```
- Case-insensitive search by name, phone, or email.
- Filters by is_active = 1.
---

#### `fn_validate_email`
```sql
FUNCTION fn_validate_email (
  p_email IN VARCHAR2
) RETURN BOOLEAN;

```
- Checks basic email format using regex.
- Must contain @ and a valid domain.

---


#### `fn_validate_phone`
```sql
FUNCTION fn_validate_phone (
  p_phone IN VARCHAR2
) RETURN BOOLEAN;


```
- Validates phone numbers must contain exactly 10 digits.
- Strips non-numeric characters first.

---


#### `fn_can_delete_customer`
```sql
FUNCTION fn_can_delete_customer (
  p_customer_id IN NUMBER
) RETURN BOOLEAN;


```
- Returns TRUE if customer has no future appointments.
- Used by sp_delete_customer to prevent data conflicts.

---

#### `fn_get_customer_vehicle_count`
```sql
FUNCTION fn_get_customer_vehicle_count (
  p_customer_id IN NUMBER
) RETURN NUMBER;

```
- Returns count of active vehicles registered to the customer.

---


#### `fn_get_customer_appointment_count`
```sql
FUNCTION fn_get_customer_appointment_count (
  p_customer_id IN NUMBER
) RETURN NUMBER;


```
- Returns count of active appointments booked by the customer.
---

### 🛠 Procedures

#### `sp_create_customer`
```sql
PROCEDURE sp_create_customer (
  p_name IN VARCHAR2,
  p_phone IN VARCHAR2,
  p_email IN VARCHAR2,
  p_customer_id OUT NUMBER
);

```
- Validates required fields and phone/email format.

- Enforces email uniqueness.

- Returns new customer ID.

---

#### `sp_update_customer`
```sql
PROCEDURE sp_update_customer (
  p_customer_id IN NUMBER,
  p_name IN VARCHAR2,
  p_phone IN VARCHAR2,
  p_email IN VARCHAR2
);

```
- Updates customer info.

- Performs validations and uniqueness checks.

- Raises meaningful error codes if issues occur.

---

#### `sp_delete_customer`
```sql
PROCEDURE sp_delete_customer (
  p_customer_id IN NUMBER
);

```
- Soft-deletes a customer by setting is_active = 0.

- Also deactivates all related vehicles.

- Prevents deletion if future appointments exist.

---

### 📎 Notes

- All functions return SYS_REFCURSOR for JavaFX table integration.

- sp_create_customer returns the newly created customer_id.

- Phone and email format validation is built-in.

- Email must be unique across active customers.

- Deletion cascades to vehicles, but not appointments.

- WHEN OTHERS THEN ROLLBACK used to ensure safe transactions.

---

# 🧪 PL/SQL Test Blocks for `customer_pkg`

This section includes PL/SQL test scripts for executing and validating the procedures and functions in the customer_pkg.

---

## 📦 customer_pkg – Customer Management

### ➕ Create a new customer
```sql
BEGIN
  DECLARE
    v_customer_id NUMBER;
  BEGIN
    customer_pkg.sp_create_customer(
      p_name => 'Timur Dauletov',
      p_phone => '1234567890',
      p_email => 'timur.dauletov@email.com',
      p_customer_id => v_customer_id
    );
    DBMS_OUTPUT.PUT_LINE('Customer created with ID: ' || v_customer_id);
  END;
END;

```

### ❌ Invalid email test
```sql
BEGIN
  DECLARE
    v_customer_id NUMBER;
  BEGIN
    customer_pkg.sp_create_customer(
      p_name => 'Jane Smith',
      p_phone => '9876543210',
      p_email => 'invalid-email',
      p_customer_id => v_customer_id
    );
  END;
END;

```

### ❌ Invalid phone number test
```sql
BEGIN
  DECLARE
    v_customer_id NUMBER;
  BEGIN
    customer_pkg.sp_create_customer(
      p_name => 'Jane Smith',
      p_phone => '123',
      p_email => 'jane.smith@email.com',
      p_customer_id => v_customer_id
    );
  END;
END;

```

### ❌ Duplicate email test
```sql
BEGIN
  DECLARE
    v_customer_id NUMBER;
  BEGIN
    customer_pkg.sp_create_customer(
      p_name => 'Another Person',
      p_phone => '5551234567',
      p_email => 'timur.dauletov@email.com',
      p_customer_id => v_customer_id
    );
  END;
END;

```

### 🔍 Search for customer
```sql
DECLARE
  v_cursor SYS_REFCURSOR;
BEGIN
  v_cursor := customer_pkg.fn_search_customers('Timur');
  -- Fetch and print
END;


```

### ✏️ Update customer info
```sql
BEGIN
  customer_pkg.sp_update_customer(
    p_customer_id => 1,
    p_name => 'Timur K. Dauletov',
    p_phone => '1234567890',
    p_email => 'timur.k.dauletov@email.com'
  );
END;


```

### 📄 Get customer by ID
```sql
DECLARE
  v_cursor SYS_REFCURSOR;
BEGIN
  v_cursor := customer_pkg.fn_get_customer_by_id(1);
  -- Fetch and print
END;


```

### 🗑️ Delete customer
```sql
BEGIN
  customer_pkg.sp_delete_customer(1);
END;


```

### 📊 List all active customers
```sql
DECLARE
  v_cursor SYS_REFCURSOR;
BEGIN
  v_cursor := customer_pkg.fn_get_active_customers;
  -- Print name, phone, email, vehicle and appointment counts
END;


```


📎 Notes:
- Run `SET SERVEROUTPUT ON` in your SQL Developer or tool to see `DBMS_OUTPUT`.