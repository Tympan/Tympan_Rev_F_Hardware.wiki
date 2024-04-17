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

The following functions are desired (but not required) for BLE for the Tympan:

* **Over-the-Air Firmware Updating**: To enable the nRF firmware to be updated without the physical programming nest, it is desired that the nRF58240 continue to offer the service that allows firmware to be updated over-the-air (OTA).

* **Turn Off BLE**: It is desirable to be able to power off or silence the radio emissions from the nRF52840.

* **Advertising with nRF UART Service**: To enable the Tympan to also be usable from the Adafruit Bluefruit Connect app as well as the Nordic nRF Connect app, it is desired to have the nRF52840 also advertise that it offers the nRF UART service.  It is not known whether it is technically feasible to advertise simultaneously that it offers both the Tympan-specific service as well as the nRF UART service.


## UART Functions

The following functions are required for the nRF52840 to manage and use its UART connection back to the Tympan processor:

* **Serial Format**: All communication over the UART link will be in 8-bits, no parity bit, and 1 stop bit ("8-N-1").

* **Baud Rate**: Communication over the UART link shall start at a documented baud rate.  The baseline value is 115200bps unless documented elsewhere.

* **Consistent Starting State**: All configurable parameters of the nRF UART link (such as the baud rate) shall always start at the same values, regardless of any changes to the baud rate that might have been commanded in a previous session.  As a result, no "factory reset" function should be necessary as the nRF unit should always start at its "factory" (ie, Tympan/Creare) pre-defined configuration.

* **Messages vs Data Payload**: There are two types of communication that might occur over the UART link.  The first type of communication are "messages" that are intended to be between the Tympan and the nRF unit itself.  The second type of communication are "Data Payload" that is intended to be conveyed between the Tympan and the remote device _through_ the nRF unit.

* **A Message**: A message to or from the nRF52840 is defined as a string of bytes (up to 255 bytes) preceded by a preamble string (ex: "OK" or "FAIL") optionally followed by additional message bytes, and finally terminated by a carriage return ('\r').  Most bytes are expected to be characters that are human-readable in a serial monitor (assumed ASCII).

* **Message Acknowledgement**: Every message from the Tympan to the nRF shall be acknowledged with a responding message from the nRF.  At minimum, the acknowledgement will consist of a preamble word ("OK" or "FAIL") and be terminated by a carriage return.  In contrast, the nRF unit expects no acknowledgement from the Tympan.

* **A Data Payload**: All communication from the Tympan will be in the form of messages (ie, start with a preamble word and end in a carriage return). Most messages from the nRF unti will also be in the form of messages.  But, in the case of data coming to the nRF from its BLE link to an external device, any such bytes will be conveyed to the Tympan via UART with no additional formatting.  This "data payload" will have no preamble nor any terminating carriage return, unless that is part of the message supplied by the external device.  Therefore, if the Tympan receives any bytes that are either (1) not immediately in response to a Tympan message or (2) lack a preamble word, the Tympan can assume that the bytes are data received over the BLE link.  Note that the Tympan cannot send such unformatted data back to through the nRF unit.  Instead, see the "SEND" verb.

* **Message Structure: VERB and DATA**: All messages to the nRF shall consist of a verb followed optionally by additional message data.  The verb and data shall be separated by a space character.  The whole message, of course, shall also be terminated by a carriage return.  Example messages to from the Tympan to the nRF are: "GET VERSION" or "SET NAME=TYMPAN42" (each with a trailing carriage return)

* **nRF Response Format**: As mentioned in the "Message Acknowledgement" section, the nRF shall reply to _every_ message from the Tympan with an acknowledgement message.  Being a "message", this acknowledgement shall have a pre-amble word, optionally some data bytes, and terminate in a carriage return.  The pre-amble word shall be either positive ("OK") or negative ("FAIL").  Any additional message (such as the data being requested by the Tympan), the additional data bytes shall follow the preamble word, with a space in between.  Example response messages from the nRF to the Tympan are: "OK", "FAIL COMMAND UNKNOWN", or "OK VERSION 1.0.1, MAR 3, 2024".

Valid commands from the Tympan to the nRF52840 via the UART link are:

* **GET [parameter]**: This command gets the value associated with the specified configuration parameter

* **SET [parameter]=[value]**: This command sets the specified configuration parameter to the value provided

* **SEND [data bytes]**: This command tells the nRF52840 to send the specified bytes.

Valid parameters to use with GET and SET include:

* **BAUDRATE**: The user can set any baud rate, though the UART link fails to work consistently at rates faster than 57600 bps.  Example: "SET BAUDRATE=9600"

* **NAME**: The user can set or get the BLE name via this parameter value via printable characters up to 11 characters.  Example: "SET NAME=TYMPAN-1234"

* **RFSTATE**: The user can set or get the state of radio operation.  Valid states are "ON" or "OFF".  Example: "SET RFSTATE=OFF".

* **ADVERTISING**: The user can get or set the advertising state.  Valid states are "ON" or "OFF".  Example: "SET ADVERTISING=TRUE".

* **LEDMODE**: Set or the LED behavior mode.  Set value to 0 for no LEDs, set to 1 for auto mode where blue is unconnected and green is connected.

* **CONNECTED** [Get Only]: Returns "TRUE" if there is a BLE connection.  Example response: "OK TRUE"

* **VERSION** [Get Only]: Returns a text string of the current version of the firmware.

Future parameters to use with GET and SET will include:

* **SERVICE_ID1**: The user can get or set the service UUID for the first advertising slot.  Example: "SET SERVICE_ID1=BC2F4CC6AAEF43519034D66268E328F0"

* **SERVICE_ID2**: The user can get or set the service UUID for the second advertising slot.  Example: "SET SERVICE_ID2=BC2F4CC6AAEF43519034D66268E328F0"

* **CHARACTERISTIC_ID1**: The user can get or set the characteristic UUID for the first service.  Example: "SET CHARACTERISTIC_ID1=06D1E5E779AD4A718FAA373789F7D93C"

* **CHARACTERISTIC_ID2**: The user can get or set the UUID for the second service.  Example: "SET ADVERTISING_SERVICE_ID1=06D1E5E779AD4A718FAA373789F7D93C"  







