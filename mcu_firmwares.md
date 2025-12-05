# MCU Firmwares Explained

| **Firmware** | **File Name** | **How to Flash** | **Description** |
|--------------|--------------|------------------|-----------------|
| **Bootloader** | `mynd-bootloader.hex` | JLink device | Standalone bootloader. Enables drag & drop updates. Stays in update mode until firmware is provided. |
| **Application** | `mynd.hex` | JLink device | Standalone app **without** bootloader. For development. No drag & drop updates. <br>**Note:** Use if you need flash space and have a JLink. To restore, flash bootloader and update, or flash **Complete** firmware. |
| **Complete** | `mynd-complete.hex` | JLink device | Unified hex: bootloader + production app. |
| **Factory Complete** | `mynd-factory-complete.hex` | JLink device | Unified hex: bootloader + factory app. |
| **Factory** | `mynd-factory-update-firmware-mcu.bin` | Drag & drop | Factory firmware for color assignment and tests. Has tshell CLI. EQ/features removed for space. |
| **Production** | `mynd-update-firmware-mcu.bin` | Drag & drop | Production firmware. Limited tshell CLI (requires UART access). |
| **RPi Module Complete** | `rpi-mod-complete.hex` | JLink device | Unified hex: bootloader + production app for Raspberry Pi module configuration. |
| **RPi Module** | `rpi-mod-update-firmware-mcu.bin` | Drag & drop | Production firmware for Raspberry Pi module. Limited tshell CLI (requires UART access). |
| **ELF** | `mynd`, `mynd-factory` | Debug tools | ELF format for debugging (no bootloader). Use with `JLinkGDBServer` and VSCode Cortex-Debug. |

---

### Additional Notes

- **Offset Targets:**  
    - Binaries with the `offset` suffix have shifted memory addresses to reserve space for the bootloader.  
    - Use `support/scripts/prepare_update.py` to merge offset binaries with the bootloader (see [Projects/Mynd/CMakeLists.txt](../mynd-firmware/Projects/Mynd/CMakeLists.txt)).

- **Build Workflow:**  
    - Building **Complete** targets in the **Build MYND Firmware** workflow requires `mynd-bootloader.hex` from the `build_bootloader` job.  
    - This is enforced by `needs: build_bootloader` in the workflow, ensuring the bootloader is built first.

---
