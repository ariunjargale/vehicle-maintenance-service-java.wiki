# Vehicle Maintenance & Service Management System

## Project Overview
This project aims to develop a **Vehicle Maintenance & Service Management System** for automotive service centers. The system includes **customer management, vehicle tracking, service scheduling, mechanic assignment, inventory control, and reporting**.

### **Technology Stack**
- **Frontend:** JavaFX (J2SE)
- **Backend:** Oracle Database (PL/SQL)
- **Security:** Role-Based Access Control (RBAC)
- **Authentication:** PL/SQL Stored Procedures
- **Data Handling:** Hibernate (JDBC)
- **Reporting:** PL/SQL Queries, Audit Logs

# Database Schema

## Tables
- **User** (`user_id`, `username`, `password_hash`, `role_id`, `is_active`)
- **Role** (`role_id`, `role_name`)
- **Customer** (`customer_id`, `name`, `phone`, `email`, `is_active`)
- **Vehicle** (`vehicle_id`, `customer_id`, `model`, `year`, `license_plate`, `is_active`)
- **Mechanic** (`mechanic_id`, `name`, `specialization`, `is_active`)
- **ServiceType** (`service_type_id`, `type_name`)
- **Service** (`service_id`, `service_name`, `service_type_id`, `price`, `is_active`)
- **AppointmentStatus** (`status_id`, `status_name`)
- **Appointment** (`appointment_id`, `customer_id`, `vehicle_id`, `service_id`, `mechanic_id`, `appointment_date`, `status_id`, `is_active`)
- **Inventory** (`item_id`, `item_name`, `quantity`, `price`, `is_active`)
- **AuditLog** (`audit_id`, `table_name`, `operation_type`, `performed_by`, `performed_at`)

# API & Backend Functions

## Authentication (`auth_pkg`)
- `sp_authenticate_user(p_username, p_password)`
- `sp_reset_password(p_user_id, p_new_password)`
- `sp_create_user(p_username, p_password, p_role_id)`
- `sp_update_user_role(p_user_id, p_role_id)`

## Customer & Vehicle (`customer_pkg`)
- `sp_create_customer(p_name, p_phone, p_email)`
- `sp_update_customer(p_customer_id, p_name, p_phone, p_email)`
- `sp_create_vehicle(p_customer_id, p_model, p_year, p_license_plate)`
- `sp_update_vehicle(p_vehicle_id, p_model, p_year, p_license_plate)`

## Appointment Management (`appointment_pkg`)
- `sp_create_appointment(p_customer_id, p_vehicle_id, p_service_id, p_mechanic_id, p_appointment_date, p_status_id)`
- `sp_update_appointment_status(p_appointment_id, p_status_id)`
- `sp_assign_mechanic(p_appointment_id, p_mechanic_id)`

## Inventory Management (`inventory_pkg`)
- `sp_add_inventory_item(p_item_name, p_quantity, p_price)`
- `sp_update_inventory_item(p_item_id, p_quantity, p_price)`

## Reporting (`reporting_pkg`)
- `sp_generate_appointment_report(p_start_date, p_end_date)`
- `sp_generate_mechanic_performance_report(p_mechanic_id)`

## Triggers
- `tr_log_authentication`
- `tr_log_appointment_changes`
- `tr_low_stock_alert`

# Frontend Development (JavaFX)

## UI Components
- **Login UI** (User authentication & role-based control)
- **Customer Management UI** (Register, Edit, Soft Delete)
- **Vehicle Management UI** (Link to customers)
- **Appointment Booking UI** (Choose service, assign mechanic)
- **Mechanic Dashboard UI** (Track assigned tasks)
- **Inventory Management UI** (CRUD Operations)
- **Reports UI** (View system reports)

## Frontend Tools
- **JavaFX** (UI Design)
- **Hibernate/JDBC** (Database Interaction)
- **Figma/Balsamiq/Draw.io** (Wireframing)

## Integration Plan
1. Backend functions tested via **PL/SQL anonymous blocks**
2. Frontend calls backend using **Hibernate**
3. UI interacts with stored procedures for CRUD operations
