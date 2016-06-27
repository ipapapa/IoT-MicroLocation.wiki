# Configuring the Belkin WeMo Smart Switch for IoT
  
The Belkin WeMo switch is a very affordable and convenient way to have an IoT end-to-end solution. The switch communicates over Wi-Fi using SOAP and UPnP by sending HTTP traffic. The scripts sends SOAP commands to the switch that allow it to turn on and off.
  

## Setting it up
The belkin switch needs to be added to the users' local Wi-Fi network through the Belkin iOS or Android app. The app will detect available wireless networks and the user will be prompted to enter their WPA/WPA2 keys. Remote access will also be turned and the switch will receive an IP address via DHCP. Once added, the script can be ran by executing `./wemo.sh IP_ADDR (on/off)` or by modifying the script to use a static IP address without an IP address parameter that is significant in the users network.


## Java application 

### Getting Started (WemoController3 & interactiveRoom) 

After successfully importing the Java project and running it on a local TomCat server or in the cloud on a BlueMix server, there are only a few parts of of the Java application that will change based on your environment. These will basically be how you always initialize your server to a new environment. 

#### WemoController3:

Open in the project in an IDE or open WemoController3.java in a text editor and scroll to line 105. Here we change the points of our landmarks (“beacons”). Insert the meter locations of the beacons within the room. On line 116, also change the array size of array variable ‘re’ to the amount of beacons the user has within the room. In lines 374, 378, 382, 386 also change the minor values of the beacons you are working with.

For example: (B1 is a beacon minor value of 1)



<img src="images/beaconplacement.png" alt="alt text" width="" height="400">



```java
    final Point[] landmarks = new Point[]{new Point(0.00d, 0.00d), new Point(3.00d,0.00d), 
    new Point(0.00d,3.00d), new Point(3.00d,3.00d)};
```




Note: Feel free to use the provided FeetToMeter function within the Java functions if necessary


```java
    private iBeacon[] re = new iBeacon[4];
```




For lines 374, 378, 382, 386 change the location of where the rssi value is stored within the iBeacon array to index of the landmarks array.

So since B1 is at location ‘0’ within “landmarks” array, makes sure the rssi value of B1 is at location ‘0’ within “re” array.

#### interactiveRoom:

Starting at line 93, change the “landmark” locations as shown in the WemoController3 instructions.

Since we are interacting with Things based on proximity rather than the microlocation algorithm, the minor values of the iBeacons on lines 401 and 407 need to be changed. We created an array for each “Thing” we wanted to interact with. Within this array are RSSI values that come from the iBeacon that is near a “Thing”. Depending on the array size from lines 101 and 102, we took that many samples from the beacon and placed them into the array. Next we took the average – if it is within the threshold value we would turn the “Thing” on, otherwise we would turn the “Thing” off. Please see lines 433-507. 

To interact with CloudantDB, there are two changes that have to be made. In interactiveRoom.java you must change line 89 to your current revision number within your database. Secondly, in PostToDatabase.java, edit lines 40 and 46 to your username and password.



