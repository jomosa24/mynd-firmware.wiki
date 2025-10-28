# Using the MYND Command-Line Interface (CLI)

>This guide explains two ways to access the MYND speaker's CLI for diagnostics and testing.

---

## Method 1: UART Access via Disassembly

**Requirements:**
- FTDI TTL-232R-3V3 serial device (not included)
- Disassembly of the MYND speaker

**Steps:**

1. **Update Firmware:**  
    Use USB-C drag & drop to flash your preferred firmware binary (factory or production).
2. **Disassemble Speaker:**  
    Open the MYND case and remove the speaker to access the PCB.
3. **Connect FTDI Device:**  
    - Plug FTDI into your computer and install drivers.
    - Identify the assigned serial port (`tty` on Linux, `COM` on Windows).
4. **Wire Connections:**  
    - FTDI TX → MYND RX  
    - FTDI RX → MYND TX  
    - FTDI GND → MYND GND  
    - See [mynd-hardware](https://github.com/teufelaudio/mynd-hardware) for pinout.
5. **Enable Power:**  
    **Short pins 4 and 5** of the amp connector (P1S CJL008DH250197) or the unit won't power on.  
    [See schematic (PDF)](https://github.com/teufelaudio/mynd-hardware/blob/main/schematic/PDF/Mynd_AMP_CONN_SCH.PDF)
6. **Power On:**  
    Turn on the MYND speaker.
7. **Open Serial Terminal:**  
    Use PuTTY or similar. Set baud rate to `115200`.
8. **Connect:**  
    Open the connection and press `Enter`.
9. **Access CLI:**  
    - The `MYND$` prompt appears.
    - Type `help` for available commands.
    - To use factory firmware test commands:  
      - First, type `AZ` to enter test mode  
      - Then, type `AX` to exit test mode and return to normal operation
10. **Restore Production Firmware:**  
     When done, reassemble and update with the production firmware.

---

## Method 2: UART via USB-C (No Disassembly, Factory Firmware Only)

**Requirements:**
- Factory firmware installed
- FTDI TTL-232R-3V3 serial device (not included)
- Spliced USB-C cable

**Steps:**

1. **Update Firmware:**  
    Flash the factory firmware via USB-C drag & drop.
2. **Prepare USB-C Cable:**  
    - Cut open a USB-C cable to expose TX, RX, and GND lines.
    - Twist all shield wires with GND.
3. **Connect to FTDI:**  
    Match the cable's TX, RX, and GND to the FTDI device.
4. **Power On:**  
    Turn on the MYND speaker.
5. **Enable UART Redirection:**  
    - Press and hold **PWR + BT** (medium press) to enable serial over USB-C.
        >**Note:** On production firmware, this combo instead announces firmware versions.
    - For more info, search the codebase for `INCLUDE_PRODUCTION_TESTS`.
6. **Connect FTDI to Computer:**  
    Install drivers and identify the serial port.
7. **Open Serial Terminal:**  
    Use PuTTY or similar. Set baud rate to `115200`.
8. **Connect:**  
    Open the connection and press `Enter`.
9. **Access CLI:**  
    - The `MYND$` prompt appears.
    - Type `help` for available commands.
    - For factory test commands:  
      - Type `AZ` to enter test mode  
      - Type `AX` to exit test mode
10. **Restore Production Firmware:**  
     When done, update with the production firmware.

---

**Tip:**  
Always restore the production firmware after using factory/test features to return the MYND speaker to normal operation.