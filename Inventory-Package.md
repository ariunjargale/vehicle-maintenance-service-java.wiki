## 🟢 Inventory Management Package (`inventory_pkg`)

This package manages inventory item operations such as creation, update, deletion, and linking items to services.

### Stored Procedures:

#### `sp_add_inventory_item`
```sql
PROCEDURE sp_add_inventory_item(
  p_item_name IN VARCHAR2,
  p_quantity  IN NUMBER,
  p_price     IN NUMBER
)
```
Inserts a new inventory item into the system.

#### `sp_update_inventory_item`
```sql
PROCEDURE sp_update_inventory_item(
  p_item_id   IN NUMBER,
  p_quantity  IN NUMBER,
  p_price     IN NUMBER
)
```
Updates quantity and price of an existing inventory item.

#### `sp_delete_inventory_item`
```sql
PROCEDURE sp_delete_inventory_item(
  p_item_id IN NUMBER
)
```
Soft-deletes the inventory item by marking it as inactive.