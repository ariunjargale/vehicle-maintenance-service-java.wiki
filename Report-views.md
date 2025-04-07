# Database Views Documentation

This document provides an overview of the `vw_revenue_report` and `vw_invoice_report` views used in reporting features.

---

## View: `vw_revenue_report`

**Description**:  
Aggregated revenue and appointment data by year, month, and service type.

**Source Tables**:
- `APPOINTMENT`
- `SERVICE`

**Fields**:
| Column Name             | Description                                                  |
|-------------------------|--------------------------------------------------------------|
| `year`                  | Year extracted from the appointment date                     |
| `month`                 | Month extracted from the appointment date                    |
| `total_appointments`    | Total number of appointments in the period                   |
| `completed_appointments`| Number of appointments with status `'C'` (completed)         |
| `total_revenue`         | Total revenue from completed services                        |
| `avg_service_price`     | Average price of completed services                          |
| `service_type`          | Service type ID                                              |
| `service_type_count`    | Number of completed appointments for the service type        |

**Grouping**:
- Year
- Month
- Service Type

---

## View: `vw_invoice_report`

**Description**:  
Detailed invoice view combining customer, vehicle, service, mechanic, and appointment data.

**Source Tables**:
- `APPOINTMENT`
- `CUSTOMER`
- `VEHICLE`
- `SERVICE`
- `MECHANIC` (left join)

**Fields**:
| Column Name         | Description                                                 |
|---------------------|-------------------------------------------------------------|
| `invoice_number`    | Appointment ID used as invoice number                       |
| `invoice_date`      | Date of the appointment                                     |
| `customer_name`     | Name of the customer                                        |
| `customer_phone`    | Phone number of the customer                                |
| `customer_email`    | Email address of the customer                               |
| `vehicle_info`      | Formatted string: Make + Model + (Year)                     |
| `vehicle_vin`       | Vehicle Identification Number                               |
| `service_description`| Name of the service provided                                |
| `service_category`  | ID of the service type                                      |
| `service_price`     | Price of the service                                        |
| `mechanic_name`     | Name of the assigned mechanic (nullable)                    |
| `status_id`         | Status code of the appointment (e.g., `'C'`, `'S'`)         |
| `status_name`       | Human-readable status name (e.g., `COMPLETED`, `CANCELED`) |

**Status Mapping**:
- `'C'` → `COMPLETED`
- `'S'` → `SCHEDULED`
- `'I'` → `IN PROGRESS`
- `'X'` → `CANCELED`
- *(Others)* → `UNKNOWN`

---

## Notes

- These views are foundational to the `report_pkg` functions and procedures.
- Data is pre-aggregated or joined for convenience and performance in reporting queries.
- Ensure appropriate indexing on `APPOINTMENT_DATE`, `STATUS_ID`, and join keys for performance.

