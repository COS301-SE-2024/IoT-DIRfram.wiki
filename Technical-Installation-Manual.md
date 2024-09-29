# Technical Installation Manual for Setting Up our Project on Raspberry Pi and Windows OS

# Hardware

## Overview
This manual provides detailed steps for setting up our project on a Raspberry Pi and the website for this project on a Windows Operating System. The setup for the Raspberry pi involves placing a repository in the `/usr/local/bin` directory, creating a udev rule, installing necessary packages and services, granting appropriate permissions, and ensuring required Python dependencies are installed. 
We assume that you have downloaded all our files from our repository.

## Prerequisites
- A Raspberry Pi running a Linux-based OS
- Sudo privileges on the Raspberry Pi
- Network access for installing packages
- System/Server Running Windows or Unix-based OS    

## Step-by-Step Instructions

### Raspberry Pi:
### 1. Place the /uart/bin folder from our Repository in /usr/local/bin
Copy or clone the project repository to the `/usr/local/bin` directory:

```bash
sudo git clone https://github.com/COS301-SE-2024/IoT-DIRfram.git /tmp/iot-repo
sudo mv /tmp/iot-repo/uart/bin/iot /usr/local/bin/
sudo rm -rf /tmp/iot-repo
```

### 2. Create the udev Rule
Create a udev rule to trigger a script when a USB device is added. Create the file /etc/udev/rules.d/99-usb-logger.rules with the following content:

```bash
sudo nano /etc/udev/rules.d/99-usb-logger.rules
```

Add the following line to the file:

```bash
ACTION=="add", SUBSYSTEM=="tty", RUN+="/bin/sh -c '/usr/local/bin/p1.sh %k | at now'"
```
Save and close the file then enter the following into the console:
```bash
sudo udevadm control --reload-rules
sudo udevadm trigger
```

### 3. Install Necessary Packages and Services
Install the adt package and ensure the atd service is enabled and started:

```bash
sudo apt update
sudo apt install --no-install-recommends at
sudo systemctl enable atd
sudo systemctl start atd
```

### 4. Grant Permissions
Ensure the script p1.sh and the Python script uart.py have the necessary permissions:

```bash
sudo chmod +x /usr/local/bin/p1.sh
sudo chmod +x /usr/local/bin/iot/uart.py
```

###5. Install Python Dependencies
Ensure the necessary Python dependencies are installed. These dependencies include pyserial, argparse, pymongo, and others.

Install the dependencies in requirements.txt using pip:

```bash
pip install -r /usr/local/bin/requirements.txt
```

### 6. Verify Installation
To verify the installation, connect a USB device and ensure that the p1.sh script is triggered and runs correctly. Check the logs to confirm that there are no errors.

The log file is in /usr/local/bin/usb_devices.log

Troubleshooting
Permission Issues: Ensure all scripts have the correct execute permissions.
Service Issues: Ensure the atd service is running by checking its status: sudo systemctl status atd.
Dependency Issues: Ensure all Python dependencies are installed correctly.
Conclusion
Following these steps will set up your project on the Raspberry Pi, enabling it to automatically execute scripts upon USB device connection. Ensure all steps are followed carefully and verify each component to ensure proper setup and functionality.

# IoT-DIRfram Website Setup Instructions

## Prerequisites

Before you begin, make sure you have the following installed:

- [Node.js](https://nodejs.org/) (version 16.0.0 or higher)
- [Git](https://git-scm.com/)

## Cloning the Repository

To get started, clone the repository to your local machine using the following command:

```bash
git clone https://github.com/COS301-SE-2024/IoT-DIRfram.git
cd IoT-DIRfram
```


## Setting Up the Frontend

1. Navigate to the frontend folder:

   ```bash
   cd frontend
   ```

2. Ensure you have the required `.env` file in the frontend folder. If you don't have it, please email [codecrafters2024.capstone@gmail.com](mailto:codecrafters2024.capstone@gmail.com) for the necessary information.


3. Install the required dependencies:

   ```bash
   npm install
   ```

4. Start the frontend application:

   ```bash
   npm start
   ```

## Setting Up the Backend

1. Navigate to the backend folder:

   ```bash
   cd ../backend
   ```

2. Ensure you have the required `.env` file in the backend folder. If you don't have it, please email [codecrafters2024.capstone@gmail.com](mailto:codecrafters2024.capstone@gmail.com) for the necessary information.

3. Start the backend server:

   ```bash
   node server.js
   ```

## Additional Notes

- Make sure to set up the `.env` files in both the frontend and backend folders according to the provided information.
- If you encounter any issues, feel free to reach out for assistance.

