# Coding Standards/Guidelines/Principles

## Overview

Our project focuses on developing a software solution for the Raspberry Pi platform, aimed at automating the retrieval of essential information from IoT devices connected via USB or UART. The software gathers details such as firmware version, chip model, and voltage usage, compiling this data into an XML format for storage or transmission for further analysis. The goal is to deliver a robust, scalable, and maintainable system that efficiently manages data retrieval and storage, ensuring high performance and reliability.

### Development Tools

For development, we will use Python, leveraging its extensive libraries and simplicity for IoT applications.

### Components Library

Make use of Python’s `pyusb` for USB communication and `xml.etree.ElementTree` for XML data formatting and parsing.

### Database and Backend

For data storage, we will utilize local storage on the Raspberry Pi, leveraging the file system for XML data storage. Future extensions could include integration with external databases or cloud storage solutions.

### File and Folder Naming Conventions

File and folder names should be in snake_case wherever possible.

The reason for avoiding uppercase letters is to ensure compatibility across different filesystems and avoid issues with case sensitivity, especially when using `git`.

For example, on Windows systems `this_is_a_file.py` and `thisIsAFile.py` are considered equivalent, but those would be considered distinct names on non-Windows systems (macOS and Linux variants).

## Python Code

1. **General Naming Conventions:**

    - **Variables and Functions:** Use snake_case for variable and function names.
    
    > Correct
    ```python
    def get_device_info():
        device_name = "Raspberry Pi"
    ```

    > Incorrect
    ```python
    def getDeviceInfo():
        deviceName = "Raspberry Pi"
    ```

    - **Classes:** Use CamelCase for class names.
    
    > Correct
    ```python
    class DeviceManager:
        pass
    ```

    > Incorrect
    ```python
    class device_manager:
        pass
    ```

2. **Error Handling:**

    - Use exceptions to handle errors and special conditions. Do not use return codes or other error indicators.

    > Correct
    ```python
    def read_data_from_device(device):
        if not device.is_connected():
            raise ConnectionError("Device not connected")
        return device.read_data()
    ```

    > Incorrect
    ```python
    def read_data_from_device(device):
        if not device.is_connected():
            return None
        return device.read_data()
    ```

3. **Constants:**

    - Constants should be defined at the top of the file and use all uppercase letters with underscores separating words.

    > Correct
    ```python
    MAX_VOLTAGE = 5.0
    ```

    > Incorrect
    ```python
    maxVoltage = 5.0
    ```

4. **Function and Variable Names:**

    - Names should be descriptive and unambiguous. Avoid single-letter names except for loop counters.

## Git Usage and Branching Model

Follow the conventional [Gitflow workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) branching model which includes but is not restricted to the following branches:

 - Main
 - Develop
 - Feature branches
 - Hotfix
 - Production

### Ensure Commit Comments are Descriptive

Example: For a commit that refactors or improves the readability of code:

> Correct

"Refactor the conditional logic in handle_device_connection function for clarity"


> Incorrect

"Updated function"


## Conclusion

By adhering to these coding standards, we aim to ensure consistency, readability, and maintainability across our Raspberry Pi IoT project. Consistent coding practices also facilitate easier collaboration among team members and contribute to the overall quality of our application.
