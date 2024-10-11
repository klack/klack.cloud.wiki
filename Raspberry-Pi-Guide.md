# Raspberry Pi Guide

Follow the guide below for step by step directions from a fresh Raspberry Pi.

### Minimal requirements

- Raspberry Pi 5
- 8GB RAM
- 256GB SD card
- Case
- Power Plug
- Heat-sinks

Look for a kit that includes all of these for about $129. You probably will need to buy a separate, larger SD card.

- [ ] Assemble your Raspberry Pi Kit

## Raspberry Pi Setup

We first need to prepare our SD card with the Raspberry Pi Operating System, Wifi settings, and login information.

### Raspberry Pi Imager
- Download and install the Raspberry Pi Imager from the [official website](https://www.raspberrypi.com/software/).
- Insert your SD card into your PC
- Open Raspberry Pi Imager
  ![Raspberry Pi Imager](img/pi/rpii.png)
- For "Raspberry Pi Device" select **Raspberry Pi 5**
- For "Operating System" select **Raspberry Pi OS (64-bit)**
- For "Storage", _carefully_ select the correct SD card
- Click **Next**
- A screen will popup asking "Would you like to apply OS customization settings?"
- Click **Edit Settings**
- View the **General** tab  
  ![OS Customization - General](img/pi/rpii-os-customization.png)
- Check the box for "Set hostname" and type in **cloud**
- Check the box for "Set username and password"  
  Create a **Username** and **Password**
- Check the box for "Configure wireless LAN"  
  Enter the name of your wireless **SSID** and **Password**  
  Change the "Wireless LAN country" to your country
- Click the button that says "Set locale settings"  
  Select your **Time zone**
- Click the "Services" tab
  ![OS Customization - Services](img/pi/rpii-os-customization-services.png)
- Check the box for **Enable SSH**
- Leave the option selected for **Use password authentication**
- Click **Save**
- Click **Yes** on the "Use OS customization" screen
- You will a see a warning screen
  ![Warning](img/pi/rpii-warning.png)
- Verify you have selected the correct storage device  
  Click **Yes**
- Our configuration and OS will now be written to the SD card
  ![Success](img/pi/rpii-success.png)
- Remove the SD card and close the Raspberry Pi Imager program

### Booting
- Insert the SD card into your Raspberry Pi
- Connect the power
- Wait about 5 minutes

