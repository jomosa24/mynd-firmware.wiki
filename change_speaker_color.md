# How to Change the Color of MYND (Teufel Go App) 

>Changing the color is not trivial. It requires using a spliced USB-C cable in combination with a usb serial communication device to gain access to the MCU via the factory firmware's Command-Line Interface (CLI).
>
>### Requirements
>
>- **An expendable USB-C cable**
>- **A serial communication device** (FTDI TTL-232R-3V3 or similar)
>- **A soldering kit** (with pin headers, circuit board, and M-F jumper wires)
>- **MYND firmware binaries:**
>    - `mynd-update-firmware-mcu.bin`
>    - `mynd-factory-update-firmware-mcu.bin`

---

### 1. Enable CLI on MYND

- Update MYND with the **factory** firmware binary using usb drag & drop  
  - [Perform a Drag & Drop USB Firmware Update](./perform_drag&drop_update)

### 2. Prepare USB-C Cable

- Cut open an expendable USB-C cable to expose **TX**, **RX**, and **GND** data lines
- Twist grounded shield wires together with the GND line

### 3. Connect to FTDI Device

- Solder pin headers to the circuit board  
    ![USB-C Circuit (top side)](./images/usbc_circuit_top.png)
- Solder the exposed **TX**, **RX**, and **GND** USB-C wires to their corresponding pins  
    ![USB-C Circuit (bottom side)](./images/usbc_circuit_bottom.png)
- Use M-F jumper wires to connect:
    - FTDI **TX** → Pin header **RX**
    - FTDI **RX** → Pin header **TX**
    - FTDI **GND** → Pin header **GND**

### 4. Connect and Power On

- Plug USB-C into MYND speaker and power it on

### 5. Enable Serial Communication

- Press and hold **PWR + BT** (medium press) to enable serial via USB-C

### 6. Connect FTDI to Computer

- Plug FTDI device into your computer
- Install drivers if needed
- Identify the assigned **tty** (Linux) or **COM** (Windows) port

### 7. Open Serial Terminal and Access CLI

- Use **PuTTY** or similar application
- Set baud rate to **115200**
- Open the connection and press **Enter**
- You should see the `MYND$` prompt  
    Type `help` for available commands  
    ![Factory CLI Commands](./images/factory_cli_commands.png)

### 8. Use CLI to Change the Speaker Color

- Enter `AZ` to activate test mode
- Enter one of the following to set color:
    - `AT00` — Black
    - `AT01` — White
    - `AT02` — Wild Berry
    - `AT03` — Light Mint
- Enter `AU` to confirm the new color
- Enter `AX` to deactivate test mode  
    ![Read, write color example](./images/rw_color_example.png)

### 9. Restore Production Firmware

- Update MYND with the **production** firmware binary using USB-C drag & drop  
    - [Perform a Drag & Drop USB Firmware Update](./perform_drag&drop_update)

---