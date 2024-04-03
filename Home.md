Welcome to the Tympan_Rev_F_Hardware wiki!

# Requirements for BLE Firmware (for nRF52840)

## Overview

The nRF52840 must act as a data bridge between an external device (like a smartphone) and the main processor at the heart of the Tympan Rev F.  The nRF52840, therefore, must have firmware that addresses these two primary interfaces:

* **BLE Link to External Device:**  Obviously, the link between the nRF52840 and the external device is via BLE.  Therefore, the nRF52840 needs firmware to execute all of the relevant BLE functions.

* **UART Link to Tympan Processor:** The link between he nRF52840 and the Tympan processor is via serial UART.  Therefore, the nRF52840 needs firmware to send and receive messages via the UART link and to have those messages interact with the BLE setup or BLE communication functions.

## BLE Functions

The following functions are required for the nRF52840 to manage and use its connections via BLE to an external device (like a phone):

* **Advertising with Tympan-Specific Service**: To appear in the Tympan Remote App, the Tympan's bluetooth module (ie, the nRF52840) must advertise that it offers a service with a specific UUID.

* **Present a Custom Name**: When advertising, the nRF52840 firmware must allow us to set what name is shown for the device.

* **Connect to Remote Device**: The nRF52840 must handle the full connection process.

* **Transmit out to BLE**: The nRF52840 must be able to transmit bytes out via BLE to the remote device

* **Receive in from BLE**: The nRF52840 must be able to receive bytes via BLE in from the remote device

* **Turn Off BLE**: The nRF52840 must be able to power off or silence its BLE emissions.

The following functions are desired (but not required) for BLE for the Tympan:

* **Advertising with nRF UART Service**: To enable the Tympan to also be usable from the Adafruit Bluefruit Connect app as well as the Nordic nRF Connect app, it is desired to have the nRF52840 also advertise that it offers the nRF UART service.  It is not known whether it is technically feasible to advertise simultaneously that it offers both the Tympan-specific service as well as the nRF UART service.

* **Over-the-Air Firmware Updating**: To enable the nRF firmware to be updated without the physical programming nest, it is desired that the nRF58240 continue to offer the service that allows firmware to be updated over-the-air (OTA).

## UART Functions

The following functions are required for the nRF52840 to manage and use its UART connection back to the Tympan processor:






