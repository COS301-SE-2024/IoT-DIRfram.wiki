# IoT DIRfram

## Architectural Requirements

### Quality Requirements

#### Performance
- **Requirement:** The system must retrieve data from IoT devices within 5 seconds of connection (can be modified).
- **Metric:** Data retrieval time.
- **Target:** 95% of data retrievals complete within 5 seconds.

#### Reliability
- **Requirement:** The system should have an uptime of 99.9% to ensure continuous availability.
- **Metric:** System uptime percentage.
- **Target:** Maximum downtime of 8.76 hours per year (if uptime is 99.9%).

#### Scalability
- **Requirement:** The system must support up to 50 concurrent IoT device connections (the number will be finalized at a later stage).
- **Metric:** Number of concurrent connections.
- **Target:** Support for 50 devices without performance degradation.

#### Security
- **Requirement:** The system must securely transmit data to external systems using encryption.
- **Metric:** Use of encryption protocols.
- **Target:** 100% of data transmissions encrypted using TLS or equivalent.

#### Maintainability
- **Requirement:** The system should allow for easy updates and maintenance.
- **Metric:** Time required to apply updates.
- **Target:** Updates applied within 30 minutes with minimal downtime.

#### Usability
- **Requirement:** The system must have a simple configuration interface for selecting storage options.
- **Metric:** User satisfaction and task completion time.
- **Target:** 90% user satisfaction with configuration interface and task completion within 5 minutes.

### Architectural Patterns

#### Layered Architecture
- **Description:** The system will be organized into layers, each responsible for specific functionality. This includes:
  - **Presentation Layer:** Interface for configuration and status monitoring.
  - **Business Logic Layer:** Handles data retrieval, processing, and decision-making.
  - **Data Access Layer:** Manages communication with IoT devices and data storage.
- **Benefits:** Separation of concerns, ease of maintenance, and scalability.

#### Microservices Architecture
- **Description:** The system will be divided into small, independent services that communicate over a network. Each service will handle a specific aspect of the system, such as data retrieval, data storage, and data transmission.
- **Benefits:** Scalability, flexibility, and fault isolation.

### Design Patterns

#### Singleton Pattern
- **Usage:** Ensure that only one instance of the data retrieval manager exists to manage device connections and data processing.
- **Benefit:** Controlled access to the data retrieval manager, preventing conflicts.

#### Factory Pattern
- **Usage:** Create instances of communication handlers (USB, UART) based on the connected device type.
- **Benefit:** Simplifies object creation and promotes code reusability.

#### Observer Pattern
- **Usage:** Notify external systems or onboard storage modules when new data is retrieved.
- **Benefit:** Decouples data retrieval from data storage/transmission, promoting scalability.

### Constraints

#### Hardware Constraints
- The system must run on a Raspberry Pi 3 or higher.
- Memory usage should not exceed 1GB to ensure smooth operation.

#### Software Constraints
- The software must be developed in Python 3.x.
- Only use libraries that are compatible with Raspbian or other compatible Linux distributions.

#### Communication Constraints
- The system must support USB and UART communication protocols (potentially have more eligible communication protocols).
- Data must be transmitted securely using encryption.

#### Data Storage Constraints
- Onboard storage will use a MicroSD card with at least 8GB capacity.
- External systems must support XML data format for compatibility.

This architectural document outlines the key requirements and patterns necessary to design and implement the IoT DIRfram project effectively. By adhering to these guidelines, the system will meet its performance, reliability, and scalability goals while ensuring maintainability, security, and usability.
