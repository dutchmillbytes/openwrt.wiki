# Preparation

## Install TFTP Server
### Windows
You can use any TFTP server software, but a simple and effective example is OpenTFTPServer which can be found on https://sourceforge.net/projects/tftp-server/files/tftp%20server%20multithreaded/. After installing you need to edit the `config.ini` file with the following settings:
```
[LISTEN-ON]
192.168.0.66

[HOME]
c:\...path to folder with firmware...
```
> Allow TFTP through the your Windows firewall or disable the firewall entirely in case of connectivity problems

## Download the OpenWrt firmware
Download the `factory`-version firmware for your hardware version from the Releases page. Copy the file to the path specified in the `config.ini` file and rename it to `M5v1_tp_recovery.bin`

## Your network
After flashing the device has a static IP address `192.168.1.1`. This may interfere with an existing device on your network as this address is a default address for many devices. It is recommended not to use the standard `192.168.1.1` address for any permanent device on your network. Either use a different static address (for a router `192.168.1.254` is a nice one) or use a different network (like 192.168.10.0/24).

# Flashing the firmware

## Flash the OpenWrt firmware
1. Set the IP address of your machine to the static address `192.168.0.66` and netmask `255.255.255.0`
2. Make sure the Deco M5 device is off
3. Connect your PC with the Deco M5 device (either direct or via a switch) using an ethernet cable in the port furthest from the power connector
4. Start the TFTP Server by running `RunStandAloneMT.bat`
5. Press the reset button on the Deco M5 device
6. Connect the power to the Deco M5 device (while keeping the reset pressed)
7. When the TFTP Server is indicating that a file is served, let go of the reset button
8. After flashing the device will reboot and is operational when the led has turned green 
9. Stop the TFTP Server and restore your network settings

## Post-flash configuration
1. Make sure that your machine is in a `192.168.1.0/24` network
2. Connect via a webbrowser using the url `http://192.168.1.1`. No need to enter a password
3. Update the password and set the IP address to an address that suits your network
