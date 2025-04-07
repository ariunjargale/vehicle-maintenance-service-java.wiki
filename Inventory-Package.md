## 📚 Inventory Management Package (`inventory_pkg`)

This package provides full CRUD operations and query functions for managing inventory items in the system. It includes filtering, counting, and soft-deletion mechanisms.

---

### 📘 Functions

#### `fn_get_inventory`
```sql
FUNCTION fn_get_inventory (
  p_item_id IN NUMBER
) RETURN inventory_table_type;
```
- Returns a single inventory item by ID.
- Filters by `is_active = 1`.
- Uses `BULK COLLECT INTO` and returns an empty collection on error.

---

#### `fn_get_all_inventory`
```sql
FUNCTION fn_get_all_inventory RETURN inventory_table_type;
```
- Returns all active inventory records.
- Filters by `is_active = 1`.
- Wrapped with `WHEN OTHERS THEN RETURN empty`.

---

#### `fn_search_inventory`
```sql
FUNCTION fn_search_inventory (
  p_filter_value IN VARCHAR2
) RETURN inventory_table_type;
```
- Performs case-insensitive search across `item_name`, `item_id`, `quantity`, and `price`.
- All numeric fields are cast to text using `TO_CHAR`.

---

#### `fn_get_inventory_count`
```sql
FUNCTION fn_get_inventory_count RETURN NUMBER;
```
- Returns count of all active inventory items.
- Returns 0 if any error occurs.

---

### 🛠 Procedures

#### `sp_create_inventory`
```sql
PROCEDURE sp_create_inventory (
  p_item_name IN VARCHAR2,
  p_quantity  IN NUMBER,
  p_price     IN NUMBER
);
```
- Inserts a new inventory record.
- Exception block suppresses all errors silently.

---

#### `sp_update_inventory`
```sql
PROCEDURE sp_update_inventory (
  p_item_id   IN NUMBER,
  p_item_name IN VARCHAR2,
  p_quantity  IN NUMBER,
  p_price     IN NUMBER
);
```
- Updates full item details by ID.
- Exception block does not return error messages.

---

#### `sp_delete_inventory`
```sql
PROCEDURE sp_delete_inventory (
  p_item_id IN NUMBER
);
```
- Soft-deletes an inventory item by setting `is_active = 0`.
- Physically keeps the record in the table.

---

### 📎 Notes

- All functions return a custom `inventory_table_type`.
- Soft delete enables historical tracking and audit compatibility.
- Errors are silently ignored in all procedures (`WHEN OTHERS THEN NULL`).
- Search is flexible and works across multiple fields.