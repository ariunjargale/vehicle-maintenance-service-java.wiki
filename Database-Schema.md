## 📚 Database Schema & Tables

This section provides a description of the database schema based on the ERD. It includes the major entity tables, their relationships, and key attributes.

---

### 🧾 Main Tables

#### `USERS`
- `user_id` (PK)
- `username`
- `password` (hashed from frontend)
- `role_id` (FK to `USER_ROLE`)
- `is_active`

#### `USER_ROLE`
- `role_id` (PK)
- `role_name`

#### `PERMISSION`
- `permission_id` (PK)
- `table_name`
- `action`

#### `ROLE_PERMISSION`
- `role_id` (FK)
- `permission_id` (FK)

#### `CUSTOMER`
- `customer_id` (PK)
- `name`, `email`, `phone`

#### `VEHICLE`
- `vehicle_id` (PK)
- `customer_id` (FK)
- `make`, `model`, `year`

#### `INVENTORY`
- `item_id` (PK)
- `item_name`, `quantity`, `price`, `is_active`

#### `SERVICE`
- `service_id` (PK)
- `name`, `description`, `cost`

#### `MECHANIC`
- `mechanic_id` (PK)
- `name`, `specialty`

#### `APPOINTMENT`
- `appointment_id` (PK)
- `vehicle_id` (FK)
- `mechanic_id` (FK)
- `service_id` (FK)
- `appointment_date`, `status`

#### `AUDIT_LOG`
- `audit_id` (PK)
- `table_name`, `operation_type`
- `primary_key_value`, `performed_by`, `performed_at`

#### `AUDIT_LOG_DETAIL`
- `audit_detail_id` (PK)
- `audit_id` (FK)
- `column_name`, `old_value`, `new_value`