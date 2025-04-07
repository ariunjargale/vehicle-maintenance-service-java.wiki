
## 🟢 Audit Logging Triggers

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
