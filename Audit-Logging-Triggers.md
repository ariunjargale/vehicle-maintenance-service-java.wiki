
## 📚 Audit Logging Triggers

Audit triggers track changes made to critical tables and record metadata such as the action type, affected record, and user who performed the action. The information is stored in `AUDIT_LOG` and `AUDIT_LOG_DETAIL` tables.

### Common Behavior:
- Triggered after INSERT/UPDATE/DELETE
- Reads `CURRENT_USER_ID` from context
- Records action metadata with timestamp

### Triggers:

#### `trg_audit_customer`
Logs create/update/delete actions on customers.

#### `trg_audit_vehicle`
Tracks changes to vehicle information.

#### `trg_audit_users`
Monitors user account modifications.

#### `trg_audit_appointment`
Records appointment status updates and deletions.

#### `trg_audit_inventory`
Logs stock item changes.

#### `trg_audit_mechanic`
Tracks mechanic data operations.

#### `trg_audit_service`
Audits modifications to service records.

---

## 📚 Audit Trigger Test Blocks

These test blocks help verify whether the audit triggers are working correctly. They walk through a full cycle of INSERT → UPDATE → DELETE and check if changes are logged in `AUDIT_LOG`.

---

### 🧪 Full Cycle Test on `INVENTORY` Table

#### 1️⃣ Insert a test item
```sql
BEGIN
  INSERT INTO inventory (item_id, item_name, quantity, price, is_active)
  VALUES (9999, 'Test Audit Item', 10, 99.99, 1);
END;
```

#### 2️⃣ Update the test item
```sql
BEGIN
  UPDATE inventory
  SET quantity = 20, price = 109.99
  WHERE item_id = 9999;
END;
```

#### 3️⃣ Delete (soft-delete) the test item
```sql
BEGIN
  UPDATE inventory
  SET is_active = 0
  WHERE item_id = 9999;
END;
```

#### 4️⃣ Check audit log entries
```sql
SELECT * FROM audit_log
WHERE table_name = 'INVENTORY'
  AND primary_key_value = 9999
ORDER BY performed_at DESC;
```

---

### 🧽 Clean Up (Optional)
```sql
DELETE FROM inventory WHERE item_id = 9999;
```

📌 Note: Replace `item_id = 9999` if that ID already exists in your system.
