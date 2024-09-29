# IoT DIRfram

## Architectural Requirements

### Quality Requirements and Architectural Strategies

#### 1. Performance

**Requirement:**
- The system must retrieve data from IoT devices within 20 seconds of connection.

**Metric:**
- Data retrieval time.

**Target:**
- 95% of data retrievals complete within 120 seconds.

**Architectural Strategies:**
1. **Efficient Data Handling:** Use efficient data structures and algorithms to minimize data processing time.
2. **Edge Computing:** Process data at the edge (Raspberry Pi) before sending it to the cloud to reduce latency.
3. **Caching:** Implement caching mechanisms to store frequently accessed data locally.

#### 2. Reliability

**Requirement:**
- The system should have an uptime of 99.9% to ensure continuous availability.

**Metric:**
- System uptime percentage.
- Data retrieval success rate.

**Target:**
- Maximum downtime of 8.76 hours per year (if uptime is 99.9%).
- The retrieved data for the voltage reading are reliable and have has a small to no error ratio.

**Architectural Strategies:**
1. **Redundancy:** Implement redundant components and failover mechanisms to ensure system availability.
2. **Health Monitoring:** Use monitoring tools to continuously check the health of the system and detect issues early.
3. **Scalable Infrastructure:** Utilize cloud services with high availability guarantees.
4. **Backup Systems:** Regularly backup data and system configurations to quickly restore operations after a failure.
5. **Data integrity Checks:** Validate the integrity of retrieved data before processing.

#### 3. Scalability

**Requirement:**
- The system must support a minimum of 1 concurrent IoT device connection per Raspberry Pi and storage and upload capability of a minimum of 4 devices at any given time.

**Metric:**
- Number of concurrent connections.

**Target:**
- Support for 4+ devices concurrently per Raspberry Pi as well as 50+ concurrent connections to cloud storage without performance degradation.

**Architectural Strategies:**
1. **Horizontal Scaling:** Add more Raspberry Pi units or cloud instances to handle increased load.
2. **Microservices Architecture:** Break down the system into smaller services that can be scaled independently.
3. **Asynchronous Processing:** Use asynchronous processing for tasks that do not require immediate responses.as needed.

#### 4. Security

**Requirement:**
- The system must securely transmit data to external systems using encryption.

**Metric:**
- Use of encryption protocols for data storage and transmission.

**Target:**
- 100% of data transmissions encrypted using TLS or equivalent.

**Architectural Strategies:**
1. **Encryption:** Use hashing for sensitive data transmissions such as passwords.
2. **Authentication:** Implement strong authentication mechanisms (API keys) for accessing the system.
3. **Data Integrity:** Use cryptographic hash functions to ensure data integrity during transmission.

#### 5. Maintainability

**Requirement:**
- The system should allow for easy updates and maintenance.

**Metric:**
- Time required to apply updates or make modifications.

**Target:**
- Updates applied within 30 minutes with minimal downtime.

**Architectural Strategies:**
1. **Modular Design:** Use a modular architecture to isolate different parts of the system for easier updates.
2. **Automated Deployment:** Implement automated deployment pipelines (CI/CD) for quick and reliable updates.
3. **Documentation:** Maintain comprehensive documentation for the system to simplify maintenance tasks.
4. **Logging and Monitoring:** Implement detailed logging and monitoring to quickly identify and troubleshoot issues.
5. **Version Control:** Use version control systems to manage and track changes in the codebase.

#### 6. Usability

**Requirement:**
- The system must have a simple configuration interface for selecting storage options. System also has a help button for users if they have any query.

**Metric:**
- User satisfaction and task completion time.

**Target:**
- 90% user satisfaction with configuration interface and task completion within 5 minutes.

**Architectural Strategies:**
1. **Intuitive UI/UX:** Use intuitive design principles to ensure the configuration interface is easy to navigate.
2. **Feedback Mechanisms:** Provide real-time feedback to users to guide them through the process.
3. **Help and Documentation:** Include in-app help and detailed documentation to assist users.
4. **Consistent Design:** Maintain a consistent look and feel across the interface to reduce the learning curve.
## Architectural Strategies

1. **Layered (n-tier) Architecture**
    - **Description**: The layered architecture pattern organizes the system into layers with each layer having specific responsibilities, such as presentation, business logic, and data access.
    - **Performance**: By separating concerns into distinct layers, each can be optimized independently, improving data retrieval times.
    - **Reliability**: Clear separation between layers can improve reliability as each layer can be tested and debugged independently.
    - **Scalability**: Layers can be distributed across multiple servers or devices, enhancing the ability to handle more connections and devices.
    - **Security**: Layers can include dedicated security functions, such as encryption at the data access layer.
    - **Maintainability**: Code in each layer is more modular, making it easier to update or replace components.
    - **Usability**: The presentation layer can be tailored for simple configuration interfaces.

2. **Microservices Architecture**
    - **Description**: This pattern decomposes the system into small, independent services that communicate over a network.
    - **Performance**: Each microservice can be optimized for performance, and services can be scaled independently.
    - **Reliability**: Failure in one microservice does not affect others, improving overall system reliability.
    - **Scalability**: Microservices can be deployed across multiple nodes, supporting high concurrency and scalability.
    - **Security**: Each microservice can implement its own security measures, ensuring secure data transmission.
    - **Maintainability**: Independent services are easier to maintain, update, and deploy without affecting the entire system.
    - **Usability**: Each microservice can be designed with a specific, user-friendly interface for configuration.

3. **Event-Driven Architecture**
    - **Description**: This pattern uses events to trigger and communicate between decoupled services.
    - **Performance**: Asynchronous event processing can enhance performance by allowing parallel processing of tasks.
    - **Reliability**: Decoupling components through events can improve system resilience, as components operate independently.
    - **Scalability**: Event queues and brokers can handle varying loads, supporting more connections and devices.
    - **Security**: Secure event channels can ensure data integrity and confidentiality.
    - **Maintainability**: Event-driven systems are modular, making it easier to add or modify components.
    - **Usability**: Events can trigger configuration changes dynamically, improving user experience.

4. **Client-Server Architecture**
    - **Description**: This pattern divides the system into clients, which request services, and servers, which provide services.
    - **Performance**: Efficient communication protocols between client and server can optimize data retrieval times.
    - **Reliability**: Servers can be redundant and load-balanced, improving system uptime.
    - **Scalability**: Additional servers can be added to handle more clients, enhancing scalability.
    - **Security**: Server-side security measures can enforce encryption and access control.
    - **Maintainability**: Server-side updates can be deployed without affecting clients.
    - **Usability**: The client interface can be designed for ease of use, allowing simple configuration.

5. **Service-Oriented Architecture (SOA)**
    - **Description**: This pattern structures the system into reusable, loosely coupled services that communicate via standard protocols.
    - **Performance**: Services can be optimized individually for better performance.
    - **Reliability**: Independent services increase system reliability by isolating faults.
    - **Scalability**: Services can be scaled independently to handle more connections and data.
    - **Security**: Standard security protocols can be applied to each service, ensuring secure data transmission.
    - **Maintainability**: Services can be updated independently, reducing downtime during maintenance.
    - **Usability**: SOA allows for flexible and user-friendly service interfaces for configuration.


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

#### Event-Driven Architecture
- **Description:** Use events to trigger actions such as data retrieval and storage
- **Benefits:** Improved performance, scalability, and system resilience.

#### Client-Server Architecture
- **Description:** Implement a client-server model where the Raspberry Pi acts as a client, and the cloud or external system as the server.
- **Benefits:** Scalability, security, maintainability.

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

### Simple Diagram Representing the usage of the different patterns
```mermaid
graph TD
    A[User Interface] -->|Interacts with| B[Presentation Layer]
    B -->|Calls| C[Business Logic Layer]
    C -->|Fetches/Stores Data| D[Data Access Layer]
    D -->|Communicates with| E[IoT Devices]
    
    subgraph Architectural Patterns
        B[Presentation Layer]
        C[Business Logic Layer]
        D[Data Access Layer]
    end

    subgraph Business Logic Layer
        F[Singleton Pattern]
        G[Factory Pattern]
        H[Observer Pattern]
    end

    subgraph Data Access Layer
        I[USB Communication Handler]
        J[UART Communication Handler]
    end

    F --> C
    G --> D
    H --> D

    D -->|Handles USB| I
    D -->|Handles UART| J

    I -->|Fetch Data| E
    J -->|Fetch Data| E
```

### Updated Architectural Diagram
![Architectural Diagram drawio](https://github.com/user-attachments/assets/18ad3832-601b-4bd0-8fc8-42f14be7dc21)

### Explanation of Diagram

- **User Interface:** Represents the interface for configuring and monitoring the system.
- **Presentation Layer:** Handles user interactions and passes requests to the Business Logic Layer.
- **Business Logic Layer:** Manages the core functionalities, including data retrieval, processing, and decision-making. Implements the **Singleton Pattern** to ensure a single instance of the data retrieval manager, the **Factory Pattern** to create communication handlers, and the **Observer Pattern** to notify when new data is retrieved.
- **Data Access Layer:** Manages communication with IoT devices and handles data storage. It includes handlers for USB and UART communication.
- **IoT Devices:** Represents the devices connected to the Raspberry Pi via USB or UART.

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
