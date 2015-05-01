# Configuring the Belkin WeMo Smart Switch for IoT
  
The Belkin WeMo switch is a very affordable and convenient way to have an IoT end-to-end solution. The switch communicates over Wi-Fi using SOAP and UPnP by sending HTTP traffic. The scripts sends SOAP commands to the switch that allow it to turn on and off.
  

## Setting it up
The belkin switch needs to be added to the users' local Wi-Fi network through the Belkin iOS or Android app. The app will detect available wireless networks and the user will be prompted to enter their WPA/WPA2 keys. Remote access will also be turned and the switch will receive an IP address via DHCP. Once added, the script can be ran by executing `./wemo.sh IP_ADDR (on/off)` or by modifying the script to use a static IP address without an IP address parameter that is significant in the users network.