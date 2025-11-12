The Tympan is an open source device for audio processing.  At the heart of the Tympan is a Teensy 4.1, which the user can program with their own audio processing algorithms by building upon the [Tympan_Library](https://github.com/Tympan/Tympan_Library).  In addition to the Teensy 4.1, the Tympan also includes a Bluetooth module so that the user can control their Tympan using their phone or tablet.

![Tympan_nRF52840](https://github.com/user-attachments/assets/54c7d915-e041-4175-bbb1-a1b1fcf30132)

In the Tympan Rev F, the Bluetooth module is an nRF52840.  The Teensy 4.1 and the nRF52840 communicate with each other over a serial (UART) connection.  The nRF52840 has its own firmware, which can be changed to allow for new or improved capabilities.  We wrote the Tympan nRF52840 firmware by building upon the [nRF52 library from Adafruit](https://github.com/adafruit/Adafruit_nRF52_Arduino).

This document was written by the Tympan team to capture the requirements that it set for the nRF52840 firmware in the Tympan Rev F.

# Requirements for BLE Firmware (for nRF52840)

## Overview

The nRF52840 must act as a data bridge between an external device (like a smartphone) and the main processor in the Teensy 4.1 that is at the heart of the Tympan Rev F.  The nRF52840, therefore, must have firmware that addresses these interfaces:

* **BLE Link to External Device:**  Obviously, the link between the nRF52840 and the external device is via BLE.  Therefore, the nRF52840 needs firmware to execute all of the relevant BLE functions.

* **UART Link to Tympan Processor:** The link between he nRF52840 and the Tympan processor is via serial UART.  Therefore, the nRF52840 needs firmware to send and receive messages via the UART link and to have those messages interact with the BLE setup or BLE communication functions.

* **GPIO Pins:**  In addition to these primary interfaces, the nRF unit is connected to the Tympan process through a number of GPIO pins.  The nRF hardware and our nRF firmware can interact with these GPIO pins to achieve a wide variety of functions including: setting up a secondary serial communication interface, reading nRF state, commanding nRF state.

The sections below describe the implementation of these three interfaces.

## BLE Functions

The following functions are required for the nRF52840 to manage and use its connections via BLE to an external device (like a phone):

- [x] **Support the Tympan-Specific Service**: To appear in the Tympan Remote App, the Tympan's bluetooth module (ie, the nRF52840) must offer _and advertise_ the service UUID that the Tympan Remote app expects.

- [x] **Present a Custom Name**: When advertising, the nRF52840 firmware must allow us to set what name is shown for the device.

- [x] **Connect to Remote Device**: The nRF52840 must handle the full connection process.

- [x] **Transmit out to BLE**: The nRF52840 must be able to transmit bytes out via BLE to the remote device

- [x] **Receive in from BLE**: The nRF52840 must be able to receive bytes via BLE in from the remote device

The following functions are desired (but not required) for BLE for the Tympan:

- [x] **Over-the-Air Firmware Updating**: To enable the nRF firmware to be updated without the physical programming nest, it is desired that the nRF58240 continue to offer the service that allows firmware to be updated over-the-air (OTA).

- [ ] **Turn Off BLE**: It is desirable to be able to power off or silence the radio emissions from the nRF52840. (Note, by having the Tympan processor command the nRF_RESET pin to a certain state, it may be possible to achieve this same goal.)

- [x] **Support the nRF UART Service**: To enable the Tympan to also be usable from the Adafruit Bluefruit Connect app as well as the Nordic nRF Connect app, it is desired to have the nRF52840 also offers the nRF UART service.  Ideally, it would also advertise this service, but it is not known whether it is technically feasible to simultaneously advertise both the Tympan-specific service as well as the nRF UART service. (Note, as of April 2024, the system supports the nRF UART service but is not able to include it in the BLE advertising.  Because we do support the service (we just don't advertise it), The Adafruit App still easily connects to our device.)

- [x] **Support Pre-Defined BLE Services, Invoked as Presets**: Perhaps a Tympan user would like employ other BLE services besides UART, the BLE support for Tympan should allow access to selected BLE services as presets that can be invoked.  

- [ ] **Support Arbitrary, Custom BLE Services, Definable From Tympan**: Perhaps a Tympan user would like employ other BLE services besides the presets described above, the BLE support for Tympan should allow the Tympan user to define their own BLE services and BLE characteristics.  (As of Feb 2025, this has been partially implemented...see SVCSETUP and Generic1 and Generic2)

## UART Functions

The following functions are required for the nRF52840 to manage and use its UART connection back to the Tympan processor:

- [x] **Serial Format**: All communication over the UART link will be in 8-bits, no parity bit, and 1 stop bit ("8-N-1").

- [x] **Baud Rate**: Communication over the UART link shall start at a documented baud rate.  The baseline value is 115200bps unless documented elsewhere.

- [x] **Consistent Starting State**: All configurable parameters of the nRF UART link (such as the baud rate) shall always start at the same values, regardless of any changes to the baud rate that might have been commanded in a previous session.  As a result, no "factory reset" function should be necessary as the nRF unit should always start at its "factory" (ie, Tympan/Creare) pre-defined configuration.

- [x] **Messages vs Data Payload**: There are two types of communication that might occur over the UART link.  The first type of communication are "messages" that are intended to be between the Tympan and the nRF unit itself.  The second type of communication are "Data Payload" that is intended to be conveyed between the Tympan and the remote device _through_ the nRF unit.

- [x] **A Message**: A message to or from the nRF52840 is defined as a string of bytes (up to 255 bytes) preceded by a preamble string (ex: "OK" or "FAIL") optionally followed by additional message bytes, and finally terminated by a carriage return ('\r').  Most bytes are expected to be characters that are human-readable in a serial monitor (assumed ASCII).

- [x] **Message Acknowledgement**: Every message from the Tympan to the nRF shall be acknowledged with a responding message from the nRF.  At minimum, the acknowledgement will consist of a preamble word ("OK" or "FAIL") and be terminated by a carriage return.  In contrast, the nRF unit expects no acknowledgement from the Tympan.  (_Note as of Feb 2025, it appears that the basic "SEND" and "QUEUE" messages from the Tympan does not induce any acknowledgement from the nRF module.  So, "SEND" and "QUEUE" are exceptions to the acknowledgement requirement?_)

- [x] **A Data Payload**: All communication from the Tympan will be in the form of messages (ie, start with a preamble word and end in a carriage return). Most messages from the nRF unti will also be in the form of messages.  But, in the case of data coming to the nRF from its BLE link to an external device, any such bytes will be conveyed to the Tympan via UART with no additional formatting.  This "data payload" will have no preamble nor any terminating carriage return, unless that is part of the message supplied by the external device.  Therefore, if the Tympan receives any bytes that are either (1) not immediately in response to a Tympan message or (2) lack a preamble word, the Tympan can assume that the bytes are data received over the BLE link.  Note that the Tympan cannot send such unformatted data back to through the nRF unit.  Instead, see the "SEND" and "QUEUE" verbs.

- [x] **Message Structure: VERB and DATA**: All messages to the nRF shall consist of a verb followed optionally by additional message data.  The verb and data shall be separated by a space character.  The whole message, of course, shall also be terminated by a carriage return.  Example messages to from the Tympan to the nRF are: "GET VERSION" or "SET NAME=TYMPAN42" (each with a trailing carriage return)

- [x] **nRF Response Format**: As mentioned in the "Message Acknowledgement" section, the nRF shall reply to _every_ message from the Tympan with an acknowledgement message.  Being a "message", this acknowledgement shall have a pre-amble word, optionally some data bytes, and terminate in a carriage return.  The pre-amble word shall be either positive ("OK") or negative ("FAIL").  Any additional message (such as the data being requested by the Tympan), the additional data bytes shall follow the preamble word, with a space in between.  Example response messages from the nRF to the Tympan are: "OK", "FAIL COMMAND UNKNOWN", or "OK VERSION 1.0.1, MAR 3, 2024".

## Commands (Verbs)

Valid commands from the Tympan to the nRF52840 via the UART link are:

- [x] **BEGIN [value]**: This command starts all of the BLE services enabled by default and/or by the user.  Any change to the MAC address or BLE services must occur prior to sending this command.  One may provide an optional value, which is currently ignored, but might be used in he future.

- [x] **GET [parameter]**: This command gets the value associated with the specified configuration parameter

- [x] **SET [parameter]=[value]**: This command sets the specified configuration parameter to the value provided

- [x] **SEND [data bytes]**: This command tells the nRF52840 to send the specified bytes.  Data bytes must exclude the '\r' byte.  Message must end with a carriage return.

- [x] **QUEUE [data bytes]**: This command tells the nRF52840 to send the specified bytes (added in 0.5.0).  Data bytes must exclude the '\r' byte.  Message must end with a carriage return.  This is the same as `SEND` except a delay is added between each message to help ensure that the receiving device has time to receive the message.  The default delay is 16msec, though this can be changed with the appropriate `SET` command.

- [x] **CLEAR_TX_QUEUE**: This command tells the nRF52840 to clear any messages that are in its transmission queue (added in 0.5.0).  The main effect is that this will stop all data transmissions until another QUEUE command (or SEND command) is received from the Tympan.  An example reply is "OK 0 150000", which says that zero messages are now in the TX queue and that 150000 bytes are free in the TX queue's byte buffer.

- [x] **SVCSETUP [SERVICE_ID] [CHAR_ID] [parameter]=[value]**: This command tells the nRF52840 to reconfigure some aspect of one of its BLE services.  This command is only valid for altering the "Generic" services (see Pre-Defined BLE Services table further down).  As with all commands, must end with '\r'.  Examples of valid commands are:
    - SVCSETUP 7 0 SERVICEUUID=00112233445566778899AABBCCDDEEFF  (for service preset 7, sets the service UUID. CHAR_ID is ignored.)
    - SVCSETUP 7 0 SERVICENAME=My Service  (for service preset 7, sets the human-readable service name.  CHAR_ID is ignored.  )
    - SVCSETUP 7 0 ADDCHAR=00112233445566778899AABBCCDDEEFE  (adds a characteristic with the given UUID.  CHAR_ID is ignored.  This automatically is char 0.)
    - SVCSETUP 7 0 CHARPROPS=00010010  (for characteristic 0, sets as READ (bit 1) and NOTIFY (bit 4)...see CHR_PROPS in Adafruit nRF52)
    - SVCSETUP 7 0 CHARNAME=MyReadChar  (for characteristic 0, sets the human-readable name for the characteristic)
    - SVCSETUP 7 0 CHARNBYTES=1  (for characteristic 0, sets the number of bytes that the characteristic will transfer)
    - SVCSETUP 7 1 ADDCHAR=00112233445566778899AABBCCDDEEFD  (adds a characteristic with the given UUID.  CHAR_ID is ignored.  This automatically is char 1.)
    - SVCSETUP 7 1 CHARPROPS=00001010  (for characteristic 1, sets as READ (bit 1) and WRITE (bit 3)...see CHR_PROPS in Adafruit nRF52)
    - SVCSETUP 7 1 CHARNAME=MyWriteChar  (for characteristic 1, sets the human-readable name for the characteristic)
    - SVCSETUP 7 1 CHARNBYTES=4  (for characteristic 1, sets the number of bytes that the characteristic will transfer)

- [x] **BLEWRITE [SERVICE_ID] [CHAR_ID] [NBYTES] [data bytes]**: This command tells the nRF52840 to send the specified data bytes via a BLE "write" command to the specified BLE service and characteristic ID.  The SERVICE_ID, CHAR_ID, and NBYTES are single characters holding the ID number.  The data bytes can include any bytes (including '\r').  Finally, as with any message, it must be terminated in a carriage return (which is excluded from the NBYTES used to describe the length of the data bytes).  An example would be "WRITE 2 0 4 xxxx", which specifies that we're sending to the 2th service and the 0th characteristic, that we're sending 4 bytes, and which is followed by the 4 bytes (such as representing a 32-bit integer).  Don't forget that the whole message must include a trailing carriage return.

- [x] **BLENOTIFY [SERVICE_ID] [CHAR_ID] [NBYTES] [data bytes]**: This command tells the nRF52840 to send the specified data bytes via a BLE "notify" command to the specified BLE service and characteristic ID.  The format is the same as the WRITE command above. An example would be "NOTIFY 0 0 1 x", which specifies that we're sending to the 0th service and the 0th characteristic, that we're sending 1 byte, and which is followed by the 1 byte.  Don't forget that the whole message must include a trailing carriage return.

## GET/SET Parameters

Valid parameters to use with GET and SET include:

- [x] **BEGIN** [Set Only]: Commands the BLE module to begin operation.  Any change to the MAC address or BLE services must occur prior to sending this command.  Example "SET BEGIN=1".  Currently, this does the same action as the verb form of the same command: "BEGIN 1"

- [x] **MAC** [Set Only]: The user can set the MAC address used for the BLE advertising.  Example: "SET MAC=DD6060BAE52B"

- [ ] **BAUDRATE**: The user can set any baud rate.  Example: "SET BAUDRATE=9600"

- [x] **NAME**: The user can set or get the BLE name via this parameter value via printable characters up to 11 characters.  Example: "SET NAME=TYMPAN-1234"

- [ ] **RFSTATE**: The user can set or get the state of radio operation.  Valid states are "ON" or "OFF".  Example: "SET RFSTATE=OFF".

- [x] **ADVERTISING**: The user can get or set the advertising state.  Valid states are "ON" or "OFF".  Example: "SET ADVERTISING=TRUE".

- [x] **ADVERT_SERVICE_ID**: The user can get or set the service preset that is included in the advertising status.  Example: "SET ADV_SERVICE_ID=2".

- [x] **ENABLE_SERVICE_IDx** [Set Only]: The user can enable or disable a specific service preset using its ID.  Example "SET ENABLE_SERVICE_ID3=TRUE"

- [x] **LEDMODE**: Set or the LED behavior mode.  Set value to 0 for no LEDs, set to 1 for auto mode where blue is unconnected and green is connected.

- [x] **CONNECTED** [Get Only]: Returns "TRUE" if there is a BLE connection.  Example response: "OK TRUE"

- [x] **CONN_INTERVAL**: When there is a Bluetooth connection, returns the connection interval in milliseconds (added in 0.5.0).  Example response is: "OK 16" indicating a 16 msec connection interval.  A zero or negative value indicates no connection.  Setting this value commands the module to request the given interval for all connections, including the current connection.

- [x] **VERSION** [Get Only]: Returns a text string of the current version of the firmware.

- [x] **LOG_OF_LAST_TX** [Get Only]: Returns info about the most recent packet transmitted by the BLE module in response to previous SEND or QUEUE commands from the Tympan (added in 0.5.0).  An example response is: "OK 231 24 24", which says that it last sent its 231st packet (since booting), that 24 bytes given by the Tympan to be sent, and that 24 bytes were eventually sent.  In normal operation, the two byte values should be the same.

- [x] **BUFF_OVERFLOWS**: Returns the number of times each buffer has overflowed (added in 0.5.0).  Example reply is "OK 0 1", which says that the RX UART buffer has not overflowed and that the RX buffer for the AT Processor has had 1 overflow.  Send "SET BUFF_OVERFLOWS 0" to reset all of the overflow counters.  Be aware that the RX UART buffer value is simply true (1) or false (0), not a counter.

- [x] **DELAY_MSEC**: Change the amount of delay between every data packet when using the QUEUE command (added in 0.5.0).  The given value should be in milliseconds.  Valid values are 0 to 99 msec.  

- [x] **TX_QUEUE_N_MSGS** [Get Only]: Ask the module how many messages are currently in the transmit queue (added in 0.5.0).   This is the queue used by the QUEUE command for holding payloads while that wait for their time slot to get transmitted via BLE.

- [x] **TX_QUEUE_FREEBYTES** [Get Only]: Ask the module how many bytes are free in transmit queue (added in 0.5.0).  This is the queue used by the QUEUE command for holding payloads while that wait for their time slot to get transmitted via BLE.

## GPIO Functions

The nRF unit is connected to the Tympan processor through a number of GPIO pins.  The table below describes the functionality of the pins.

| Net Name | Teensy Pin | nRF Pin | Function(s) | Implemented? |
| --- | --- | --- | --- | --- |
| BT_nRESET | 9 | P0.18 | Pull LOW to reset nRF unit| Yes |
| BT_RX | 28 | D1 | UART Serial Data | Yes |
| BT_TX | 29 | D0 | UART Serial Data | Yes |
| BT_RTS| 0  | D9 | UART Flow Control (or GPIO) | No |
| BT_CTS| 1  | D10 | UART Flow Control (or GPIO) | No |
| LRCLK2| 3  | D18 | I2S Interface (or GPIO) | No |
| BCLK2 | 4  | D17 | I2S Interface (or GPIO) | No |
| MISO1 | 12 | D25 | SPI Interface (or GPIO) | nRF Out: HIGH = Connected |
| MOSI1 | 13 | D26 | SPI Interface (or GPIO) | No |
| SCK1  | 19 | D24 | SPI Interface (or GPIO) | No |
| BT_CS | 38 | D8  | SPI Interface (or GPIO) | No |
| LED_0 | N/A| D14 | nRF-Controlled LED (Red) | Yes |
| LED_1 | N/A| D12 | nRF-Controlled LED (Blue) | Yes | 
| LED_2 | N/A| D15 | nRF-Controlled LED (Green) | Yes |

## Pre-Defined BLE Services

The services below have been pre-defined by us within the nRF52840 firmware.  They can be invoked as "presets" using its given ID number.  Each "preset" defines the BLE service and its associated characteristics (including whether the characteristic is read/write/notify and how many bytes of data).

| ID | Name | Name | Description |
| --- | --- | --- | --- |
| 0 | DFU | BLE_nRF52::BLESVC_DFU | Service for over-the-air update of the BLE firmware.  Active by default. |
| 1 | DIS | BLE_nRF52::BLESVC_DIS| Service for describing the BLE device, such as showing the firmware revision and manufacturer. Active by default. |
| 2 | UART Tympan | BLE_nRF52::BLESVC_UART_TYMPAN| UART-like service for interacting with the TympanRemote mobile app. Active by default. Advertised by default. |
| 3 | UART Adafruit | BLE_nRF52::BLESVC_UART_ADAFRUIT| UART-like service using the proprietary Adafruit nRF proprietary standard. Active by default. |
| 4 |  Battery | BLE_nRF52::BLESVC_BATT| Standard BLE Battery status service.  Use it to send your battery charge status (ex: 75%). The value is sent as a 8-bit unsigned int, with the value 0 representing 0% and the value 100 representing 100%.  |
| 5 | LED Button | BLE_nRF52::BLESVC_LEDBUTTON| nRF proprietary standard for communicating with an LED button.  Characteristic 0 is for sending out one byte (yes, no) indicating that a button has been pressed.  Characteristic 1 is for receiving one byte indicating LED color(?).  Try using the "nRF Blinky" app from the app store. Characteristic 0 is the "button" message (which uses "notify" to send a byte from the Tympan to the phone) and Characteristic 1 is the "LED" message (which sends a byte from the phone to the Tympan). |
| 6 | LED Button 4-Byte | BLE_nRF52::BLESVC_LEDBUTTON_4BYTE| An extension of the LED button service.  Uses the same service UUID and characteristic UUIDs as LED Button.  But, in this extended version, both BLE characteristics are for sending out data.  Also, both characteristics are for 4 bytes, not 1 byte. |
| 7 | Generic1 | BLE_nRF52::BLESVC_GENERIC_1 | Generic service where you can set your own service UUID and create your own characteristics. |
| 8 | Generic2 | BLE_nRF52::BLESVC_GENERIC_2 | Generic service where you can set your own service UUID and create your own characteristics.  |

## BLE Transfer Speed in UART mode

**Need for Delay**: When using the UART-style BLE service to a remote tablet/phone, we have found that we need to artificially slow down the transfer of packets or else the remote device (the table/phone) does not seem to get all of the packets.  Historically, for our older bluetooth units, the Tympan's BLE library included 24 msec of delay for every 24-byte packet, though the origin of that 24 msec value is not known.  Here for Tympan RevF (nRF52840 BLE module), anecdotal testing suggests that we could lower the delay to 12 msec and it might still work OK.  Regardless of the specific value, we have found that we always need some sort of delay.  We don't know why.

**Was in Tympan Library**: Prior to BLE Firmware 0.5.0 (and for all of Tympan RevE and earlier), we included this delay in the Tympan's Bluetooth library.  We used Arduino delay() statements, which are blocking.  As a result, these delay() statements could prevent other main loop() operations such as servicing the SD card play/record.  Because 24 milliseconds (or even 12 msec) is a long time, one might get skips in SD play/record.  To avoid this problem, we would like to move the wait period off the Tympan and into the BLE module, thereby freeing up the Tympan processor.

**Moving to BLE Firmware**: To maintain backward compatibility, `SEND` still exists and does add any delay.  As of BLE Firmware 0.5.0, you can use the `QUEUE` verb for your transmission.  This will put your data into a queue and send it as soon as is allowed, given the delay settings.  The default delay is 16 msec, which is believed to be longer than the Connection Interval of iOS devices (15 msec?).  The Android Connection interval is believed to be shorter, so this default value should still work, though might not be as fast as possible. If you wish to change the delay amount, send the command `SET DELAY_MSEC=6` using whatever delay value you would like.

**Check Queue Status**: By putting the delay in the BLE firmware, it means that the BLE firmware must have a buffer to hold data from the Tympan until the delay requirements have been met and the data can be sent.  If the user wants to send a lot of data, they should check to make sure that the buffer has enough space.  The user can ask the module how much space is free in the buffer.  Use the `GET TX_QUEUE_FREEBYTES` command.













