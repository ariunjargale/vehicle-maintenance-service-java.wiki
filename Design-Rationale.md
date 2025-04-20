The database design of the Vehicle Maintenance & Service Management System was created to ensure data integrity, modularity, and scalability. The structure follows a normalized schema to eliminate redundancy and improve efficiency across operations such as appointment scheduling, service tracking, and inventory management.

The use of primary and foreign keys allows us to maintain strong relationships between entities such as Customer, Vehicle, Mechanic, Service, and Appointment. This relational design ensures that each entity can be managed independently while maintaining consistent data linkages.

Normalization was applied up to the Third Normal Form (3NF) to reduce data anomalies and storage inefficiencies. For example, separating service records and inventory requirements into their own tables allows better tracking and future extensibility.

Additionally, the system supports role-based access control (RBAC), ensuring secure and restricted access to sensitive operations. The design also supports audit logging and soft deletion, which are implemented via triggers and PL/SQL packages to enhance data traceability.

Together, this architecture supports a robust backend for seamless integration with the JavaFX frontend, enabling a scalable and maintainable system.