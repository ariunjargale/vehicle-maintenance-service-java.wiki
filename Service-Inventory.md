## 📚 Service Inventory Management Package (`service_inventory_pkg`)

This package manages the association between services and inventory items, specifying the quantity of each item required for a particular service. It includes functions for retrieval and search, as well as procedures for creation, updating, and deletion of service inventory records.

---

### 📘 Functions

#### `fn_get_all_service_inventory`
```sql
FUNCTION fn_get_all_service_inventory RETURN SYS_REFCURSOR;

```
- Returns all records from the service_inventory table.
- Each record includes service_id, item_id, and quantity_required.

---

#### `fn_get_detailed_service_inventory`
```sql
FUNCTION fn_get_detailed_service_inventory RETURN SYS_REFCURSOR;

```
- Retrieves service inventory records along with associated service_name and item_name.
- Joins service_inventory with service and inventory tables.

---

#### `fn_get_service_inventory`
```sql
FUNCTION fn_get_service_inventory(
  p_service_id IN NUMBER,
  p_item_id IN NUMBER
) RETURN SYS_REFCURSOR;

```
- Fetches a specific service inventory record based on service_id and item_id.
- Includes detailed information from related service and inventory tables.

---

#### `fn_search_service_inventory`
```sql
FUNCTION fn_search_service_inventory(
  p_search_term IN VARCHAR2
) RETURN SYS_REFCURSOR;

```
- Performs a case-insensitive search across service_id, item_id, service_name, and item_name.
- Useful for finding records that match a specific term.
---

### 🛠 Procedures

#### `sp_create_service_inventory`
```sql
PROCEDURE sp_create_service_inventory(
  p_service_id IN NUMBER,
  p_item_id IN NUMBER,
  p_quantity_required IN NUMBER
);

```
- Adds a new record to the service_inventory table.

- Validates that the combination of service_id and item_id does not already exist.

- Ensures that both the service and item exist in their respective tables.

---

#### `sp_update_service_inventory`
```sql
PROCEDURE sp_update_service_inventory(
  p_service_id IN NUMBER,
  p_item_id IN NUMBER,
  p_quantity_required IN NUMBER
);

```
- Updates the quantity_required for an existing service inventory record.
- Validates the existence of the specified service_id and item_id combination.

---

#### `sp_delete_service_inventory`
```sql
PROCEDURE sp_delete_service_inventory(
  p_service_id IN NUMBER,
  p_item_id IN NUMBER
);

```
- Deletes a specific record from the service_inventory table.
- Validates the existence of the specified service_id and item_id combination before deletion.
---

### 📎 Notes

- All functions return SYS_REFCURSOR for flexibility in fetching result sets.
- Procedures include validation checks to maintain data integrity.
- Error handling is implemented to provide meaningful messages and ensure transactional safety.
---

# 🧪 PL/SQL Test Blocks for service_inventory_pkg`

These anonymous PL/SQL blocks can be used to test the procedures and functions within the service_inventory_pkg package. Replace placeholder values with actual IDs from your database as needed.

---

## 📦 service_inventory_pkg – Service Inventory Management

### ➕ Add a New Service Inventory Item
```sql
BEGIN
  service_inventory_pkg.sp_create_service_inventory(
    p_service_id => 1,        -- Replace with an existing service ID
    p_item_id => 6,           -- Replace with an existing item ID not already linked to this service
    p_quantity_required => 5
  );
  DBMS_OUTPUT.PUT_LINE('Service inventory item added successfully');
EXCEPTION
  WHEN OTHERS THEN
    DBMS_OUTPUT.PUT_LINE('Error: ' || SQLERRM);
END;
/

```

### ✏️ Update an Existing Service Inventory Item
```sql
BEGIN
  service_inventory_pkg.sp_update_service_inventory(
    p_service_id => 1,        -- Use the same IDs from your test insert
    p_item_id => 6,
    p_quantity_required => 10  -- New quantity
  );
  DBMS_OUTPUT.PUT_LINE('Service inventory item updated successfully');
EXCEPTION
  WHEN OTHERS THEN
    DBMS_OUTPUT.PUT_LINE('Error: ' || SQLERRM);
END;
/

```

### 🔍 Search Service Inventory
```sql
DECLARE
  v_cursor SYS_REFCURSOR;
  v_service_id NUMBER;
  v_item_id NUMBER;
  v_quantity NUMBER;
  v_service_name VARCHAR2(100);
  v_item_name VARCHAR2(100);
BEGIN
  v_cursor := service_inventory_pkg.fn_search_service_inventory('Oil');

  DBMS_OUTPUT.PUT_LINE('Search results:');
  LOOP
    FETCH v_cursor INTO v_service_id, v_item_id, v_quantity, v_service_name, v_item_name;
    EXIT WHEN v_cursor%NOTFOUND;

    DBMS_OUTPUT.PUT_LINE('Service: ' || v_service_name ||
                         ', Item: ' || v_item_name ||
                         ', Quantity: ' || v_quantity);
  END LOOP;

  CLOSE v_cursor;
EXCEPTION
  WHEN OTHERS THEN
    DBMS_OUTPUT.PUT_LINE('Error: ' || SQLERRM);
    IF v_cursor%ISOPEN THEN
      CLOSE v_cursor;
    END IF;
END;
/

```

### ❌ Delete a Service Inventory Item
```sql
BEGIN
  service_inventory_pkg.sp_delete_service_inventory(
    p_service_id => 1,        -- Use the same IDs from your test insert
    p_item_id => 6
  );
  DBMS_OUTPUT.PUT_LINE('Service inventory item deleted successfully');
EXCEPTION
  WHEN OTHERS THEN
    DBMS_OUTPUT.PUT_LINE('Error: ' || SQLERRM);
END;
/

📎 Notes:
- Run `SET SERVEROUTPUT ON` in your SQL Developer or tool to see `DBMS_OUTPUT`.

```