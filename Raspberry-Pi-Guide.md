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

### Other requirements

- [ ] A free domain configured with Dynamic DNS, such as one from [No-IP](https://noip.com)
- [ ] Port 443, 2283, and 32400 must be [forwarded to your machine](https://portforward.com/) from your router
- [ ] To use "Download Managers", a [paid VPN subscription](https://protonvpn.com/) is required
  - Login to your VPN provider and [download a wireguard.conf file](https://protonvpn.com/support/wireguard-configurations/)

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

## Installing klack.cloud
We now need to connect remotely to the Raspberry Pi to type in some commands.

### Connecting to the Raspberry Pi on Windows
- Open **Windows PowerShell** on your PC
- Type `ssh your-username@cloud.local` and press enter  
  ![SSH Host Auth](img/pi/ps-ssh-host-auth.png)
  Type **yes** when prompted "Are you sure you want to continue connecting?"  
  Type in your **password**  
  ![SSH Host Auth](img/pi/ps-ssh-connected.png)

### Install Pre-requisite software
We need to install some base programs, and docker.  
- Copy and paste the following:
```
sudo apt update
```
 - And type in your **password** when prompted
 - Then copy and paste:
```bash
# Add Docker's official GPG key:
sudo apt install ca-certificates curl -y
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update

# Install docker
sudo apt install openssl jq xxd docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin -y
sudo usermod -aG docker $USER
newgrp docker

```
- Now lets test our setup by running:
```
docker run hello-world
```
- We should see a success message
![SSH Host Auth](img/pi/ps-prereq-success.png)
### Install klack.cloud
Paste the follwing commands
```
git clone --recurse-submodules https://github.com/klack/klack.cloud.git
cd klack.cloud
nano vpn.conf
```
- Paste the **contents of the VPN file** you downloaded  
  Press `Ctrl-o`  
  Press `enter`  
  Press `Ctrl-x`  
![SSH Host Auth](img/pi/ps-wgfile.png)
```
./setup.sh
```
- Enter your free no-ip **domain name**
- Create a **username**
- Create a **password**
- Enter it again
- Installation will begin
  ![Setup start](img/pi/ps-setup.png)
  ![Pulling images](img/pi/ps-pulling.png)
  ![Mid setup](img/pi/ps-setup-mid.png)
- You be prompted to enter a Plex claim token.  Visit https://plex.tv/claim to create a token.  Create an account if you do not already have one.
- Paste in your Plex claim token
  ![Plex Token](img/pi/ps-plex.png)
### Finishing Setup
- You'll see a message that says "Finish setup at http://192.168.x.x"
![Setup finished](img/pi/ps-setup-finished.png) 
- Visit this webpage in a browser to finish setup
![Final steps](img/pi/ff-final-steps.png)
- 
- Edit your hosts file located at `C:\Windows\System32\drivers\etc\hosts`
- You may first need to drag it to the desktop before editing and then drag it back
- Paste in the contents from your download
![Hosts File](img/pi/hosts.png)
### Your Home Page
![Home Page](img/pi/home-page.png) 