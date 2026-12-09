<div align="center">

# Laboratory Activity 7

### Master-Slave BLE Communication on ESP32

![Platform](https://img.shields.io/badge/Platform-ESP32-E7352C?logo=espressif&logoColor=white)
![Protocol](https://img.shields.io/badge/Protocol-BLE-0082FC?logo=bluetooth&logoColor=white)
![Framework](https://img.shields.io/badge/Framework-Arduino-00979D?logo=arduino&logoColor=white)
![Language](https://img.shields.io/badge/Language-C%2B%2B-00599C?logo=cplusplus&logoColor=white)
![Architecture](https://img.shields.io/badge/Architecture-Master--Slave-orange)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

</div>

---

## Table of Contents

- [Group and Member Details](#group-and-member-details)
- [Overview](#overview)
- [System Specifications](#system-specifications)
- [MAC Address Finder Sketch](#mac-address-finder-sketch)
- [Demonstration Video](#demonstration-video)

---

## Group and Member Details

**Group Name:** Team BSCA_IoT

| Role | Student Name | Contributions |
| :--- | :--- | :--- |
| **Master Controller** | Miche Louie B. Acompañado | Developed the Master ESP32 firmware, integrated the push button on GPIO 18, and implemented the multi-client BLE scanning and connection logic. |
| **Slave 1 Node** | Emmery Kelsey V. Mendoza | Configured the Slave 1 ESP32 BLE server, set up the unique Service and Characteristic UUIDs, and wired the LED circuit on GPIO 4. |
| **Slave 2 Node** | Shyane Novelle R. Canayan | Configured the Slave 2 ESP32 BLE server, handled hardware debugging, and verified real-time command responses. |

## Overview

This project implements a Master-Slave Bluetooth Low Energy (BLE) network using ESP32 microcontrollers. The Master reads a physical button press and wirelessly transmits state commands to multiple Slaves, which toggle their external LEDs simultaneously.

## System Specifications

| Device Role | Board Model | MAC Address | GPIO Pin Mapping |
| :--- | :--- | :--- | :--- |
| **Master** | ESP32 DevKitC | `b0:3f:d3:5b:bf:be` | Push button: `GPIO 18` |
| **Slave 1** | ESP32 DevKitC | `cc:db:a7:3d:aa:22` | LED and resistor: `GPIO 4` |
| **Slave 2** | ESP32 DevKitC | `3c:8a:1f:a3:59:e2` | LED and resistor: `GPIO 4` |

### BLE Service and Characteristic UUIDs

| Device Role | Service UUID | Characteristic UUID |
| :--- | :--- | :--- |
| **Slave 1** | `2b92513e-afed-40ac-afa6-e54c63acdceb` | `ea3d7c32-0013-4447-8f7b-47b959b5cddc` |
| **Slave 2** | `2b92513e-afed-40ac-afa6-e54c63acdcec` | `ea3d7c32-0013-4447-8f7b-47b959b5cddc` |

The Master does not advertise a service, so no UUIDs apply to it.

## MAC Address Finder Sketch

To resolve connectivity issues and target specific devices during multi-client scanning, each board's Bluetooth address was retrieved using this sketch:

```cpp
#include <Arduino.h>
#include <BLEDevice.h>

void setup() {
  Serial.begin(115200);
  BLEDevice::init("MAC_Checker");
  Serial.println("Bluetooth initialized!");
  Serial.print("Device MAC Address: ");
  Serial.println(BLEDevice::getAddress().toString().c_str());
}

void loop() {
  delay(2000);
}
```

## Demonstration Video

[Watch the System Operation Video](documentation/demo_video.md)
