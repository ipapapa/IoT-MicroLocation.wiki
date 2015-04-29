The iOS application that was developed utilized the iBeacons (Gimbal and Estimote) beacons for micro-location, geofencing and proximity purposes. There are four different tabs, 3 of which are for the fore-mentioned purposes while the fourth tab just contains the information about our group. 
Programming the application for beacons require the use of CoreLocation and CoreBluetooth Framework. The CoreLocation framework, in order to reduce the RSSI fluctuation (Beacon RSSI), averages the RSSI. The RSSI value can be used to provide the approximate distance between the user and the beacons. The beacons are mainly intended for proximity based services i.e. the user can be in any of the four regions a) Immediate b) Near c) Far d) Unknown.  
The code for the application is available on the git-hub account. 
# Micro-location
Micro-location is the process of locating an entity with an accuracy as high as 10cm. We forked the localization application developed by [Andrew Craze](http://blog.andrewcraze.com/2014/03/01/ibeacon-localization-app-v-0-5/). The micro-location implements the particle filtering algorithm to find out the location of the user within a certain space through a number of different beacons. The app can be tuned to accommodate a number of particles, different number of beacons, and noise standard deviation (comes in handy for indoor environments and noisy surroundings). 
The number of beacons can be changed by going to the CDSiBeaconPFViewController.m and adding/removing the beacons. A new beacon can be added by modifying the following part of the code

`#define LANDMARK1COLOR [UIColor greenColor]   // the color of the icon for a particular beacon`
`#define LANDMARK1MINOR 1 // the minor value of the beacon`
`#define LANDMARK1X 0.20  // the x-coordinate of the beacon 1 in the space`
`#define LANDMARK1Y 0.245 // the y-cordinate of the beacon 1 in the space` 

Also, we need to add the following code in the method `- (void)viewWillAppear:(BOOL)animated`
    
`  [CDSBeaconLandmark landmarkWithIdent:[CDSBeaconLandmark identFromMajor:LANDMARKSMAJOR minor:LANDMARK1MINOR]`
                                                              `x:LANDMARK1X`
                                                              `y:LANDMARK1Y`
                                                          `color:LANDMARK1COLOR]`

The number of particle filters can be varied as well by modifying 

`#define PARTICLECOUNT 2000`

The RSSI value is converted into distance in the method 

`- (double)metersFromRssi:(NSInteger)rssi`
 
of CDSBeaconLandmark.m using the equation  

`double ret = 0.0003351 * exp(0.143220*-rssi);`.
 
This equation can be modified as per the environment conditions.  (Note: This is based on log-normal shadowing model)