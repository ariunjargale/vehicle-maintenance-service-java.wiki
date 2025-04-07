## 📚 Sequences & Constraints

This section outlines how primary key values are generated in the schema, and the key constraints defined between related tables.

---

### 🔁 Primary Key Generation

Most ID columns are defined using `GENERATED AS IDENTITY` in the schema:

```sql
CREATE TABLE users (
  user_id NUMBER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  ...
);
```

This automatically handles sequence generation internally in Oracle 12c+ and above.

> ⚠️ If you're using Oracle 11g or a DB that does not support `IDENTITY`, you may need to create sequences manually as below:

```sql
CREATE SEQUENCE seq_user_id START WITH 1 INCREMENT BY 1;
CREATE SEQUENCE seq_item_id START WITH 1 INCREMENT BY 1;
CREATE SEQUENCE seq_customer_id START WITH 1 INCREMENT BY 1;
CREATE SEQUENCE seq_vehicle_id START WITH 1 INCREMENT BY 1;
CREATE SEQUENCE seq_service_id START WITH 1 INCREMENT BY 1;
CREATE SEQUENCE seq_mechanic_id START WITH 1 INCREMENT BY 1;
CREATE SEQUENCE seq_appointment_id START WITH 1 INCREMENT BY 1;
CREATE SEQUENCE seq_audit_id START WITH 1 INCREMENT BY 1;
CREATE SEQUENCE seq_audit_detail_id START WITH 1 INCREMENT BY 1;
```

---

### 🔐 Constraints

- **Primary Keys**: Every entity table includes a unique primary key.
- **Foreign Keys**:
  - `users.role_id → user_role.role_id`
  - `vehicle.customer_id → customer.customer_id`
  - `appointment.vehicle_id → vehicle.vehicle_id`
  - `appointment.mechanic_id → mechanic.mechanic_id`
  - `appointment.service_id → service.service_id`
  - `role_permission.role_id → user_role.role_id`
  - `role_permission.permission_id → permission.permission_id`
  - `audit_log_detail.audit_id → audit_log.audit_id`
- **Not Null**: Applied to essential fields (e.g., username, service name).
- **Check Constraints**:
  - Example: `is_active IN (0, 1)`
  - Enum types: `appointment_status.status_id IN ('S', 'I', 'C', 'X')`