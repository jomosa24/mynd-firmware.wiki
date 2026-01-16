# Set Up MYND Speaker with Moode OS for I2S Playback

>This guide explains how to update the MYND speaker firmware, connect it to a Raspberry Pi, and configure Moode OS to enable I2S audio playback.

>**WARNING:** At this time, performing this modification will disable audio playback via the AUX and USB-C ports. Only bluetooth connections will be available via the Raspberry Pi's Moode OS after proper configuration of the Moode Renderers. 

---

> **Disclaimer:** This guide is a community-driven project and does not represent an official feature. It is intended for experienced hobbyists with basic knowledge of electronics. The steps described for installing a Raspberry Pi into the MYND speaker are fully reversible and do not require any soldering. While we have not encountered any issues during our own tests, we cannot provide any warranty or accept liability for any damage that may result from following these instructions—whether to the MYND speaker itself or to external components such as the Raspberry Pi. Please check all connections carefully. Incorrectly connected cables may cause hardware damage. You undertake this modification at your own risk. We also cannot guarantee that the modification will work in every case.

---

### 0. Read the Release Notes and Download the Required Artifacts
- https://github.com/jomosa24/mynd-firmware/releases/tag/v0.1.0

---

### 1. Set up the SD Card with Moode OS

- Use the Raspberry Pi Imager to configure and write the Moode OS image to your SD card  
  - Follow the [Pi Imager Tutorial](https://github.com/moode-player/docs/blob/main/setup_guide.md#5-pi-imager-tutorial) for step-by-step instructions

---

### 2. Update MYND Firmware

- Update MYND with the **RPi Module** firmware binary (`mynd-rpi-mod-update-firmware-mcu.bin`) using USB drag & drop  
  - [Perform a Drag & Drop USB Firmware Update](./perform_drag&drop_update)

---

### 3. Physical Connection

- Gently remove the bluetooth module from the MYND PCB and refer to the [mynd-hardware Mynd_BT_SCH.PDF](https://github.com/teufelaudio/mynd-hardware/blob/main/PCB_Schematics/PDF/Mynd_BT_SCH.PDF) schematic to physically connect the Raspberry Pi to the MYND speaker  
  ![Raspberry Pi to MYND connection](./images/mynd_rpi_connect.png)

---

### 4. Install the RPi Link Daemon

- Follow the instructions in the [Mynd RPi Link Daemon README](https://github.com/jomosa24/mynd-firmware/tree/mynd-rpi-moode-os/Projects/Mynd/src/rpi_link/daemon_install) to install the daemon on the Raspberry Pi  
  - The daemon enables bidirectional communication between the MYND speaker MCU and the Raspberry Pi

---

### 5. Open Moode OS Web Interface

- Open the Moode OS web client and select **Configure** from the dropdown menu by clicking the **'m'** in the top right corner  
  ![Moode dropdown menu](./images/moode_m_drop_down_menu.png)

---

### 6. Navigate to Audio Settings

- Select **Audio** from the configuration menu  
  ![Moode config sub menu](./images/moode_config_sub_menu.png)

---

### 7. Select Generic-I2S Device

- Select **Generic-I2S** from the **"Named I2S device"** dropdown menu and reboot the Raspberry Pi  
  ![Moode audio config I2S 2](./images/moode_audio_config_i2s_2.png)

---

### 8. Configure Output Device

- After reboot, select **Generic-I2S** from the **"Output device"** dropdown menu  
  ![Moode audio config I2S 1](./images/moode_audio_config_i2s_1.png)

---

### 9. Configure MPD Sample Rate

- Set the following settings for **MPD sample rate**  
  ![Moode MPD config sample rate](./images/moode_mpd_config_sample_rate.png)

---

### 10. Setup Moode Hotspot

- Setup the Moode hotspot in order to easily access the Raspberry Pi when no configured network is available  
  ![Moode network config hotspot](./images/moode_network_config_hotspot.png)

---

### 11. Add Radio Stations to Playlist

- Add radio stations to the default playlist and add the playlist to the queue in order for the station to play automatically after the ready chime (if autoplay is enabled, see step 13)  
  ![Moode dropdown menu](./images/moode_m_drop_down_menu.png)

---

## Optional Configuration

### 12. Enable Ready Chime Script

- Enable the Moode **"Ready Script"** to have Moode OS play a sound icon when it has fully booted up  
  ![Moode audio config ready chime](./images/moode_audio_config_ready_chime.png)

---

### 13. Enable Autoplay

- Under **"MPD Options"**, within Audio Settings, enable **"Autoplay after start"**  
  ![Moode audio config MPD](./images/moode_audio_config_mpd.png)

---

### 14. Enable Moode Renderers

- Enable Moode **"Renderers"** streaming capability  
  ![Moode renderers config Bluetooth](./images/moode_renderers_config_bt.png) 

---
