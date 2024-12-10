Welcome to the AirTagTag wiki!

Note the build flags:

[env:esp32dev]

platform = espressif32

board = esp32dev

framework = arduino

monitor_speed = 115200

lib_deps = 

	ESPAsyncWebServer

	AsyncTCP

**debug_build_flags = -g0**

**board_build.partitions = huge_app.csv**





![AirTagTag - Web Portal Output](https://github.com/7ENSOR/AirTagTag/blob/main/AirTagTag-DisplayList.jpg)

RED is tag trending closer

BLUE is static tag

GREEN is tag retreating

COUNT is how many times tag has been detected

RSSI is Distance to tag.

__

Build needs to be done for large files to fit on ESP32

AirTags are identified using Bluetooth Low Energy (BLE) advertisements. These advertisements include specific data fields that allow devices like the ESP32 to detect and classify them as AirTags. Here's a breakdown of how the identification works:
1. BLE Advertisements

AirTags broadcast BLE advertisements periodically. These broadcasts contain metadata such as:

    Device Address: A unique identifier for the Bluetooth device, typically randomized by AirTags for privacy.
    Manufacturer Data: Custom data fields included by the manufacturer (Apple).
    RSSI (Signal Strength): The Received Signal Strength Indicator, useful for estimating distance.

2. Identifying AirTags

AirTags are identified by parsing their manufacturer data in BLE advertisements. The key steps are:
Manufacturer Data Format

    Apple's Manufacturer ID: All Apple devices, including AirTags, include a unique identifier (0x4C00) in their manufacturer data.
    This identifier helps differentiate Apple devices from others.

Steps to Detect an AirTag

    Scan BLE Advertisements:
        Use the ESP32 or a similar device to start a BLE scan and collect advertisements from nearby devices.

    Check Manufacturer Data:
        Look for the specific 0x4C00 identifier in the manufacturer data field.
        This identifier signals that the device is an Apple device.

    Refine Detection:
        While 0x4C00 is common to all Apple devices, AirTags have unique advertising patterns and payload structures that further distinguish them.

3. Enhancing AirTag Detection

To improve accuracy and utility:

    RSSI and Distance Estimation:
        RSSI values provide a rough estimate of the AirTag's distance, with higher RSSI indicating closer proximity.

    Counting Detections:
        Tracking the number of detections for each AirTag helps confirm its presence and handle cases where the AirTag periodically goes out of range.

    RSSI Trends:
        Monitoring RSSI trends (increasing, stable, or decreasing) helps determine whether the AirTag is moving closer, staying still, or moving away.