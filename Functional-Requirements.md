### 1. Data Retrieval from IoT Devices:

* **Requirement:** The system must retrieve data from IoT devices via USB and UART connections.
* **Description:** When a new IoT device is connected, the system should automatically detect the device type and initiate data retrieval using the appropriate communication handler (USB, UART).
* **Performance Target:** Data must be retrieved within 5 seconds of device connection 95% of the time.

### 2. Data Processing and Storage:

* **Requirement:** The system must process and store retrieved data on both onboard storage (MicroSD card) and external cloud storage.
* **Description:** Retrieved data should be processed for integrity checks and then stored locally on the MicroSD card. Additionally, data should be uploaded to the cloud storage system. The data will be stored in an XML format.
* **Performance Target:** Data uploads must occur without significant delay, maintaining system responsiveness.

### 3. User Interface for Configuration and Monitoring:

* **Requirement:** The system must provide a user interface for configuring storage options and monitoring system status.
* **Description:** Users should be able to configure storage options (local and cloud) and monitor the status of connected devices and data retrieval processes through a simple web-based interface.
* **Usability Target:** The configuration interface should be intuitive and allow for swift task completion.

### 4. Secure Data Transmission:

* **Requirement:** The system must securely transmit data to external systems using encryption protocols.
* **Description:** All data transmitted to external cloud storage or other systems must be encrypted using TLS or an equivalent encryption protocol.
* **Security Target:** Ensure 100% of data transmissions are encrypted.

### 5. System Monitoring and Notifications:

* **Requirement:** The system must monitor device connections and notify external systems or onboard storage modules when new data is retrieved.
* **Description:** Implement an observer pattern to notify other parts of the system when new data is available, ensuring timely data processing and storage.
* **Conditions:** Notifications should be reliable and occur in real-time or near real-time.
