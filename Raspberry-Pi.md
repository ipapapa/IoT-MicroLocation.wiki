# Raspberry Pi Configuration
  
The IoT end-to-end solution provided uses the Raspberry Pi's ability to interact with HDMI via a technology called HDMI-CEC. This solution is often used for media devices such as HTPCs or smart devices such as LG's bluray players. Some manufacturers call it "Simple-link". Any Raspberry Pi has support for the technology as long as the proper packages are installed in the OS. In this example, the OS is Raspbian.  
## Requirements for Raspbian
* 4GB SD Card
* PC or Mac 
* [Raspbian Image](https://www.raspberrypi.org/downloads/) - Not to be confused with NOOBS

### Installation for MAC
* Use the [Raspberry Pi SD Card Builder](http://alltheware.wordpress.com/2012/12/11/easiest-way-sd-card-setup/) SD card builder and follow the prompts.

### Installation for Windows
* Use [Win32 Disk Imager](https://launchpad.net/win32-image-writer) and follow the prompts.
  
Once installed on the SD card Raspbian can be installed following another guide or just running through the prompts.
  
## Installing HDMI-CEC on Raspberry Pi
* Clone the open-source CEC library `git clone https://github.com/Pulse-Eight/libcec `
* Install extra packages for building `sudo apt-get install gcc liblockdev1-dev autoconf automake libtool `
* Build the actual package `cd libcec
./bootstrap
./configure --with-rpi-include-path="/opt/vc/include" --with-rpi-lib-path="/opt/vc/lib/" --enable-rpi
make
sudo checkinstall
sudo ldconfig`
  
## Using the Raspberry Pi script
* Copy the tv.sh script to the raspberry pi and use `chmod a+x` to set to execute permissions.
* To run the script simply execute as follows `./tv.sh (on/off/input)`. Your mileage way very due to varying HDMI-CEC support between different manufacturers.