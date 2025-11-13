## v0.4.1, Nov 13, 2025 (candidate)

Bug Fix:

* GET NAME: fix bug in getName where it doesn't clear the message from the AT processing buffer.

## v0.4.0, Oct 27, 2025

New Capability: 

* Use the standard BLE communication framework, not just the Serial-like BT service
  * Use these standard BLE services: 
    * Battery Service
    * Button Service
    * LED Service
    * Device Information Service
  * Create your own custom BLE Services
  * See corresponding new examples in the Tympan_Library
    * [Tympan_BLE_BatteryService](https://github.com/Tympan/Tympan_Library/tree/d07bea49d717ae1e554a39b17168f2145c29cc28/examples/02-Utility/Bluetooth/Tympan_BLE_BatteryService)
    * [Tympan_BLE_LedButtonService](https://github.com/Tympan/Tympan_Library/tree/d07bea49d717ae1e554a39b17168f2145c29cc28/examples/02-Utility/Bluetooth/Tympan_BLE_LedButtonService)
    * [Tympan_BLE_CustomService](https://github.com/Tympan/Tympan_Library/tree/d07bea49d717ae1e554a39b17168f2145c29cc28/examples/02-Utility/Bluetooth/Tympan_BLE_CustomService)

Other New Features:
* Set the MAC address of the BLE module

Source Code Tag: [here](https://github.com/Tympan/Tympan_Rev_F_Hardware/releases/tag/BLE_Firmware_v0.4.0_source_revA)

## v0.3.1, Nov 13, 2024

Change format of default BLE name from "Tympan-XXXX" to "TympanF-XXXX".

Source Code Tag: [here](https://github.com/Tympan/Tympan_Rev_F_Hardware/releases/tag/BLE_Firmware_v0.3.1_source)

## v0.3.0

(Add notes)
