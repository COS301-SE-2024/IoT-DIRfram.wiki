# Hardware
# Technical Installation Manual for Setting Up our Project on Raspberry Pi and Windows OS

## Overview
This manual provides detailed steps for setting up our project on a Raspberry Pi. The setup involves placing a repository in the `/usr/local/bin` directory, creating a udev rule, installing necessary packages and services, granting appropriate permissions, and ensuring required Python dependencies are installed.

## Prerequisites
- A Raspberry Pi running a Linux-based OS
- Sudo privileges on the Raspberry Pi
- Network access for installing packages

## Step-by-Step Instructions

### 1. Place the Repository in /usr/local/bin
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
Install the at package and ensure the atd service is enabled and started:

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

#

# Frontend

- **Splash Page**
 - The *Splash* page is the landing page of the website which details the information regarding the project. You can navigate to log in or sign up using this page.
![splash](https://github.com/COS301-SE-2024/IoT-DIRfram/assets/102994572/6965dda6-e47d-4639-91ce-28cbb0833128)

- **Sign-up Page**
 - The *Sign-up* page is where a user can create an account to then access the features of our website.
![signup](https://github.com/COS301-SE-2024/IoT-DIRfram/assets/102994572/ee7df189-8bff-4cde-b5cd-e7fd249f80f0)

- **Login Page**
 - The *Login* page is where a registered user can then authenticate to access the website.
![login](https://github.com/COS301-SE-2024/IoT-DIRfram/assets/102994572/5f13258b-9dfa-4f87-b6ab-9f356545098b)

- **Dashboard**
  - The *Dashboard* is the main page of the website, it lists the Raspberry Pis currently on the system as well as info about these devices.
![dash_point](https://github.com/COS301-SE-2024/IoT-DIRfram/assets/102994572/4210d195-14ee-45de-a96b-387347b887fe)

- **Menu Button**
  - This is the *Menu* button. It appears in the top left. Clicking it will expand the side-menu.
![menu_point](https://github.com/COS301-SE-2024/IoT-DIRfram/assets/102994572/fd8cdb3a-d7a3-4169-8e86-bd6f2cff9340)

- **Side-menu**
  - This is the side menu. It appears after the *Menu* button is clicked. This allows you to navigate to various pages as well as log out.
![side_point](https://github.com/COS301-SE-2024/IoT-DIRfram/assets/102994572/06f9c295-8289-49d5-8bc9-863243e30ccc)

- **Pages**
  - This lists the various pages that are currently accessible.
![side_nav_point](https://github.com/COS301-SE-2024/IoT-DIRfram/assets/102994572/a0d29b19-f921-40ba-b49a-6109f08fb8fd)

- **Logout**
  - This button will log you out. It appears in the bottom of the side menu. This returns you to our splash page.
![logout_point](https://github.com/COS301-SE-2024/IoT-DIRfram/assets/102994572/0de92dc7-5bbb-4622-abce-047ef8ab6c23)

- **Navigation**
  - These appear in the top right. You can use these icons to navigate between previously accessed tabs/pages.
![nav_point](https://github.com/COS301-SE-2024/IoT-DIRfram/assets/102994572/4c0a7a30-5ea5-4da2-80e1-681093de1577)

- **Help Icon**
  - This icon provides help within the application. It appears in the bottom right.
![help_point](https://github.com/COS301-SE-2024/IoT-DIRfram/assets/102994572/b925baba-1800-418e-a060-e4c24a53e7ce)

- **Header**
  - The header includes our *Name*, *Navigation*, *About* icon as well as *Menu* icon. The header is fixed to the top of the page.
![header_point](https://github.com/COS301-SE-2024/IoT-DIRfram/assets/102994572/8cf5bf44-3156-475c-8ad8-16927b707f0d)

- **About icon**
  - This takes you to the *About* section of our web application.
![about_point](https://github.com/COS301-SE-2024/IoT-DIRfram/assets/102994572/5313309a-d9b1-4de3-82cc-bc15525b47d0)

- **About**
  - This page relates to documentation and Architectural requirements of our application.
![about](https://github.com/COS301-SE-2024/IoT-DIRfram/assets/102994572/802afb3b-57d1-4efb-bd91-e41c359e0e3d)

- **Title**
  - Click on our Name to return to the *Dashboard* at any time.
![main_point](https://github.com/COS301-SE-2024/IoT-DIRfram/assets/102994572/73877351-1793-4865-b161-02e47425d517)

- **Pi Device**
  - This is the available devices on our system. We display the **Name and Serial number** of the device and clicking on it will take you to our *IoT Device* page.
![device_point](https://github.com/COS301-SE-2024/IoT-DIRfram/assets/102994572/f570e60b-2bec-461d-9017-cd7a4505abb6)

- **IoT Device Page**
  - Here you can view all **Serial data** that has been extracted using the selected Raspberry Pi.
![iot_point](https://github.com/COS301-SE-2024/IoT-DIRfram/assets/102994572/8225e373-4fdf-40a8-962b-df53760f815d)

- **Download Button**
  - You can click this to bring up a prompt to download the data log as either **text** or **XML**.
![download_point](https://github.com/COS301-SE-2024/IoT-DIRfram/assets/102994572/fd945df2-f558-4884-af6c-85454682487e)

- **Download Prompt**
  - Enter the format of the file you want to download. eg. *'text'*
![download_prompt](https://github.com/COS301-SE-2024/IoT-DIRfram/assets/102994572/1309bdb5-c839-436e-b33e-75d992c7491c)

- **Delete Button**
  - Allows a user to remove device info. This will prompt you to delete said device info.
![delete_point](https://github.com/COS301-SE-2024/IoT-DIRfram/assets/102994572/d8b12ddb-b8c4-409d-888e-8e1989fa619b)

- **Delete Prompt**
  - Prompt asking if a user wants to delete a device. Clicking *Okay* will delete this info **PERMANENTLY**.
![delete_prompt](https://github.com/COS301-SE-2024/IoT-DIRfram/assets/102994572/f8c3a3bf-2ebb-43cb-b378-61a960b86db4)

- **IoT Info**
  - This section lists the **Firmware and Chip info** that has been extracted from a selected IoT device.
![iot_info_point](https://github.com/COS301-SE-2024/IoT-DIRfram/assets/102994572/a717fe76-39e0-4e47-b047-cbd74af77715)

- **Raw data**
  - Preview of the entirety of the raw data extracted. This is the data that will be downloaded.
![data_point](https://github.com/COS301-SE-2024/IoT-DIRfram/assets/102994572/d30cc63d-ca96-4c89-ab52-770abcd41ae2)
