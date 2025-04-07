# vehicle_pkg - Vehicle Management Package

The `vehicle_pkg` package contains procedures and functions for managing vehicle records. This includes adding, updating, soft/hard deleting, querying, and searching vehicle data.

---

## Procedures

### sp_add_vehicle
**Description**: Adds a new vehicle record and returns the new `VEHICLE_ID`.

**Parameters**:
- `p_customer_id` (`NUMBER`)
- `p_make` (`VARCHAR2`)
- `p_model` (`VARCHAR2`)
- `p_year` (`NUMBER`)
- `p_vin` (`VARCHAR2`)
- `p_vehicle_id` (`OUT NUMBER`)

---

### sp_update_vehicle
**Description**: Updates an existing vehicle’s information.

**Parameters**:
- `p_vehicle_id` (`NUMBER`)
- `p_make` (`VARCHAR2`)
- `p_model` (`VARCHAR2`)
- `p_year` (`NUMBER`)
- `p_vin` (`VARCHAR2`)

---

### sp_change_vehicle_owner
**Description**: Changes the ownership of a vehicle by updating the customer ID.

**Parameters**:
- `p_vehicle_id` (`NUMBER`)
- `p_new_customer_id` (`NUMBER`)

---

### sp_deactivate_vehicle
**Description**: Soft deletes a vehicle by setting `IS_ACTIVE = 0`.

**Parameters**:
- `p_vehicle_id` (`NUMBER`)

---

### sp_reactivate_vehicle
**Description**: Reactivates a previously deactivated vehicle.

**Parameters**:
- `p_vehicle_id` (`NUMBER`)

---

### sp_delete_vehicle
**Description**: Permanently deletes a vehicle record from the database.

**Parameters**:
- `p_vehicle_id` (`NUMBER`)

---

## Functions

### fn_get_vehicles_by_customer
**Description**: Returns all active vehicles for a specific customer.

**Parameters**:
- `p_customer_id` (`NUMBER`)

**Returns**: `SYS_REFCURSOR`

---

### fn_get_vehicle_by_vin
**Description**: Retrieves vehicle details by VIN.

**Parameters**:
- `p_vin` (`VARCHAR2`)

**Returns**: `SYS_REFCURSOR`

---

### fn_get_vehicle_by_id
**Description**: Retrieves vehicle details by vehicle ID.

**Parameters**:
- `p_vehicle_id` (`NUMBER`)

**Returns**: `SYS_REFCURSOR`

---

### fn_search_vehicles
**Description**: Searches for vehicles using a flexible text term (e.g., make, model, VIN, year, customer name).

**Parameters**:
- `p_search_term` (`VARCHAR2`)

**Returns**: `SYS_REFCURSOR`

---

### fn_get_all_active_vehicles
**Description**: Returns all active vehicles in the system.

**Returns**: `SYS_REFCURSOR`

---

## Notes

- Soft deletes are handled using the `IS_ACTIVE` flag.
- All procedures include exception handling and rollback on failure.
- Queries include customer name via a join to the `CUSTOMER` table.
- VINs are expected to be unique identifiers for each vehicle.
