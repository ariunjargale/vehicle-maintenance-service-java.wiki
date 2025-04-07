# report_pkg - Report Package Documentation

The `report_pkg` package provides functions and procedures for generating and exporting revenue and invoice reports. Reports can be filtered by date range, service type, customer, and status.

---

## Package Specification

### fn_revenue_report(p_year, p_month)
**Returns**: `SYS_REFCURSOR`  
**Description**: Fetches revenue report for a specific year and month.

**Parameters**:
- `p_year` (`NUMBER`)
- `p_month` (`NUMBER`)

---

### fn_revenue_report_by_date_range(p_start_date, p_end_date)
**Returns**: `SYS_REFCURSOR`  
**Description**: Returns revenue data within a given date range.

**Parameters**:
- `p_start_date` (`DATE`)
- `p_end_date` (`DATE`)

---

### fn_revenue_report_by_service_type(p_service_type, p_start_date, p_end_date)
**Returns**: `SYS_REFCURSOR`  
**Description**: Revenue report filtered by service type and date range.

**Parameters**:
- `p_service_type` (`VARCHAR2`)
- `p_start_date` (`DATE`) *(Default: 1 month ago)*
- `p_end_date` (`DATE`) *(Default: today)*

---

### fn_invoice_by_id(p_invoice_number)
**Returns**: `SYS_REFCURSOR`  
**Description**: Returns invoice details using an invoice number (appointment ID).

**Parameters**:
- `p_invoice_number` (`NUMBER`)

---

### fn_invoices_by_customer(p_customer_id, p_start_date, p_end_date)
**Returns**: `SYS_REFCURSOR`  
**Description**: Invoice report for a customer within a date range.

**Parameters**:
- `p_customer_id` (`NUMBER`)
- `p_start_date` (`DATE`) *(Default: 6 months ago)*
- `p_end_date` (`DATE`) *(Default: today)*

---

### fn_invoices_by_status(p_status, p_start_date, p_end_date)
**Returns**: `SYS_REFCURSOR`  
**Description**: Invoice report by status (e.g. completed invoices) within a date range.

**Parameters**:
- `p_status` (`CHAR`)
- `p_start_date` (`DATE`) *(Default: 1 month ago)*
- `p_end_date` (`DATE`) *(Default: today)*

---

### sp_export_revenue_report_to_csv(p_year, p_month, p_filename, p_directory, p_status OUT)
**Description**: Exports revenue report to a CSV file.

**Parameters**:
- `p_year` (`NUMBER`)
- `p_month` (`NUMBER`)
- `p_filename` (`VARCHAR2`)
- `p_directory` (`VARCHAR2`)
- `p_status` (`OUT VARCHAR2`) - `SUCCESS` or error message

---

### sp_export_invoice_report_to_csv(p_start_date, p_end_date, p_status, p_filename, p_directory, p_status_out OUT)
**Description**: Exports invoice report to a CSV file (filtered by optional status).

**Parameters**:
- `p_start_date` (`DATE`)
- `p_end_date` (`DATE`)
- `p_status` (`CHAR`) *(Optional)*
- `p_filename` (`VARCHAR2`)
- `p_directory` (`VARCHAR2`)
- `p_status_out` (`OUT VARCHAR2`) - `SUCCESS` or error message

---

## Notes

- All reports return `SYS_REFCURSOR`.
- Data is primarily sourced from `vw_revenue_report` and `vw_invoice_report`.
- CSV export procedures require a valid Oracle directory object.
- Uses `UTL_FILE` for file operations.
