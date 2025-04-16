## Headless setup
### Install OS and enable SSH
1. Insert a microSD card into your computer. Your card should be 8GB or larger.
2. Download, install and run [Raspberry Pi Imager](https://www.raspberrypi.com/software/). 
3. Choose your device, in our case, Raspberry Pi 5, and Raspberry Pi OS (64-bit) for the OS.
4. Click Next and then the **Edit Settings** button.
5. Fill in all the fields on the General tab: hostname, username / password, wireless LAN (if you plan to use Wi-Fi, and locale settings.
6. On the Services tab, toggle enable SSH to on and select "Use password authentication."  Then click **Save**.
7. Install microSD card in RPI, connect to power.
8. Look up the RPI's IP address in your local WLAN, typically by opening a browser and connecting to https:/192.168.0.1.
7. Connect to the RPI from a terminal, providing the previously chosen credentials:
   
   `$ ssh <ip address>` 

### Install [Raspberry PI Connect](https://www.raspberrypi.com/documentation/services/connect.html)
1. Once connected to the RPI using SSH, enter the following commands:

   `$ sudo apt update`

   `$ sudo apt full-upgrade`

   `$ sudo apt install rpi-connect`

   `$ rpi-connect on`

2. Re-boot your device with `$ sudo reboot`, then open a browser on any machine and connect to https://connect.raspberrypi.com/devices/.

## Network configuration
### WLAN connection of RPI to internet, LAN connection of instruments to RPI
1. Connect to the RPI via **Remote Shell**, then type

   `$ nmtui`

   to bring up the NetworkManager graphical user interface.

   ![image](https://github.com/user-attachments/assets/f6d37f61-e58d-4fbe-a37e-428798e6d011)

2. Click on **Edit a connection**, then Edit an existing Ethernet connection or Add a new one.

   ![image](https://github.com/user-attachments/assets/481817e5-358e-4fe3-bfe3-ad15c60903e3)

3. Provide an IP address in a different subnet (3rd block) from the WLAN, e.g. 192.168.100.1/24.
4. Click "Never use this network for default route" (Important!)

   ![image](https://github.com/user-attachments/assets/f5d3295f-6c9a-4294-a071-27a643ebcfa6)

   Scroll down to the end and click **OK**.

5. Verify the setup in the "Activate connection" submenu. If the option on the right reads "<Activate>", click on it. If it reads "<Deactivate", leave it alone and return to the terminal.

   ![image](https://github.com/user-attachments/assets/16c92e94-2855-46a6-8174-641fe4adc841)

6. Enter

   `$ nmcli device show` and look for 
   
   "GENERAL.DEVICE: eth0      100 (connected)", and

   "IP4.ADDRESS[1]:           <ip address>/24
 

