# Appointment System

The Appointment System is a core module of the Vehicle Maintenance Service application. It allows users to manage appointments, including creating, editing, deleting, and viewing appointments. This page provides an overview of the system's features, architecture, and usage.

---

## Features

- **Appointment Management**:
  - Add new appointments.
  - Edit existing appointments.
  - Delete appointments (soft delete).
  - Search and filter appointments.

- **Customer and Vehicle Integration**:
  - Link appointments to specific customers and their vehicles.
  - Automatically load vehicles based on the selected customer.

- **Service and Mechanic Assignment**:
  - Assign services and mechanics to appointments.
  - Display service details, including price and type.

- **Status Tracking**:
  - Track appointment statuses: Scheduled, In Progress, Completed, or Cancelled.

- **Time Slot Management**:
  - Ensure no time conflicts for appointments.
  - Display available time slots for selected dates.

---

## Architecture

### Database Schema

The following tables are used in the Appointment System:

- **APPOINTMENT**:
  - Stores appointment details, including customer, vehicle, service, mechanic, date, and status.

- **CUSTOMER**:
  - Stores customer information.

- **VEHICLE**:
  - Stores vehicle information linked to customers.

- **SERVICE**:
  - Stores service details, including type and price.

- **MECHANIC**:
  - Stores mechanic details, including specialization.

### Key Relationships

- `APPOINTMENT.CUSTOMER_ID` → `CUSTOMER.CUSTOMER_ID`
- `APPOINTMENT.VEHICLE_ID` → `VEHICLE.VEHICLE_ID`
- `APPOINTMENT.SERVICE_ID` → `SERVICE.SERVICE_ID`
- `APPOINTMENT.MECHANIC_ID` → `MECHANIC.MECHANIC_ID`

---

## User Interface

### Appointments Tab

The **Appointments Tab** provides a table view of all appointments with the following columns:

- Appointment ID
- Customer Name
- Vehicle Info
- Date
- Time
- Service Type
- Status

#### Actions

- **Add Appointment**: Opens a form to create a new appointment.
- **Edit Appointment**: Opens a form to edit the selected appointment.
- **Delete Appointment**: Soft deletes the selected appointment.
- **Refresh**: Reloads the appointment list.
- **Search**: Filters appointments based on a search term.

### Appointment Form

The **Appointment Form** is used for adding or editing appointments. It includes the following fields:

- **Customer**: Dropdown to select a customer.
- **Vehicle**: Dropdown to select a vehicle (auto-populated based on the selected customer).
- **Service**: Dropdown to select a service.
- **Mechanic**: Dropdown to assign a mechanic.
- **Date**: Date picker to select the appointment date.
- **Time**: Dropdown to select an available time slot.
- **Status**: Dropdown to set the appointment status.

---

## Code Overview

### AppointmentsTabController

The `AppointmentsTabController` manages the Appointments Tab. Key methods include:

- `loadAppointments()`: Loads all active appointments into the table.
- `handleAddAppointment()`: Opens the form to add a new appointment.
- `handleEditAppointment()`: Opens the form to edit the selected appointment.
- `handleDeleteAppointment()`: Deletes the selected appointment.
- `handleRefreshAppointment()`: Refreshes the appointment list.
- `handleAppointmentSearch()`: Filters appointments based on a search term.

### AppointmentFormController

The `AppointmentFormController` manages the Appointment Form. Key methods include:

- `loadCustomers()`: Loads all active customers into the dropdown.
- `loadVehicles(int customerId)`: Loads vehicles for the selected customer.
- `loadServices()`: Loads all active services into the dropdown.
- `loadMechanics()`: Loads all active mechanics into the dropdown.
- `loadAvailableTimes(LocalDate date)`: Loads available time slots for the selected date.
- `handleSave()`: Validates and saves the appointment.
- `handleCancel()`: Closes the form without saving.

---

## Database Functions

### Revenue Reports

The `report_pkg` package provides functions for generating revenue reports:

- `fn_revenue_report(year, month)`: Generates a revenue report for a specific year and month.
- `fn_revenue_report_by_date_range(start_date, end_date)`: Generates a revenue report for a date range.
- `fn_revenue_report_by_service_type(service_type, start_date, end_date)`: Generates a revenue report for a specific service type.

### Invoice Reports

The `report_pkg` package also provides functions for generating invoice reports:

- `fn_invoice_by_id(invoice_number)`: Retrieves an invoice by its ID.
- `fn_invoices_by_customer(customer_id, start_date, end_date)`: Retrieves invoices for a specific customer.
- `fn_invoices_by_status(status, start_date, end_date)`: Retrieves invoices by status.

---

## Example Usage

### Adding an Appointment

1. Click the **Add** button in the Appointments Tab.
2. Fill in the form fields:
   - Select a customer and vehicle.
   - Choose a service and mechanic.
   - Pick a date and time.
   - Set the status.
3. Click **Save** to create the appointment.

### Editing an Appointment

1. Select an appointment in the table.
2. Click the **Edit** button.
3. Modify the desired fields in the form.
4. Click **Update** to save changes.

### Deleting an Appointment

1. Select an appointment in the table.
2. Click the **Delete** button.
3. Confirm the deletion in the dialog.

---

## Troubleshooting

### Common Issues

- **Time Slot Conflict**: Ensure the selected time slot is available.
- **Missing Data**: Verify that all required fields are filled in.
- **Database Errors**: Check the database logs for constraint violations or missing foreign keys.

### Logs

Logs are available in the application console and can be used to debug issues.

---

## Future Enhancements

- Add support for recurring appointments.
- Implement notifications for upcoming appointments.
- Enhance search functionality with advanced filters.

---

## References

- [AppointmentsTabController.java](src/main/java/ca/humber/controller/AppointmentsTabController.java)
- [AppointmentFormController.java](src/main/java/ca/humber/controller/AppointmentFormController.java)
- [report_pkg.sql](db changes/report_pkg_20250406.sql)