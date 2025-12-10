# How to Perform a Drag & Drop Firmware Update

>Follow these steps to flash new firmware to the MYND Speaker.

---

### 1. Power On the Unit
- Turn on the device.
- Wait for the power-on sound icon.

---

### 2. Enter Update Mode
- Press and hold **Power** + **Volume Minus** for **8-10** seconds.
- Release when the Power LED flashes red periodically.
- The unit stays in update mode until the update is complete or a hardware reset is performed.<br>
    <sub>To reset: Hold Plus + Minus for 10 seconds. This is a hardware last-resort which will slowly charge up a capacitor if plus and minus are pressed at the same time. After the capacitor is charged, the MCU reset line gets pulled low.</sub>

---

### 3. Connect to Computer
- Use a **USB-C cable with data transfer capability** (not just charging).
- Plug the unit into your computer.

---

### 4. Access the TEUFEL Volume
- The computer will recognize the device as a USB drive named **TEUFEL**.
- Open this volume in your file explorer or on your desktop.

---

### 5. Prepare the Firmware File
- Download and unzip the firmware build artifacts.
- Choose the correct firmware binary (see "MCU Firmwares" for details).

---

### 6. Drag & Drop the Update
- Open both the **TEUFEL** volume and the folder with the firmware file.
- Drag the firmware file into the **TEUFEL** volume window and drop it.

---

### 7. Complete the Update
- The device will automatically:
    - Consume the file,
    - Apply the firmware update,
    - Reboot when finished.

---

**Tip:**  
- If the TEUFEL volume does not appear, check your USB cable and try a different port.
