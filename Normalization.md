## 📚 Normalization Explanation

The database follows standard normalization rules up to 3NF to reduce redundancy and ensure data consistency.

---

### 🔶 First Normal Form (1NF)
- Each table has atomic values.
- Repeating groups are eliminated (e.g. multiple vehicles per customer = separate VEHICLE table).

---

### 🔷 Second Normal Form (2NF)
- All non-key attributes fully depend on the primary key.
- Example: `APPOINTMENT` stores only appointment-level details, not customer names (they're linked through VEHICLE).

---

### 🔷 Third Normal Form (3NF)
- No transitive dependencies.
- Example: User role names are not stored in `USERS`, but linked via `role_id` to `USER_ROLE`.

---

### ✅ Additional Notes
- Audit and Permission modules are normalized into separate tables for extensibility.
- All foreign keys are declared explicitly.