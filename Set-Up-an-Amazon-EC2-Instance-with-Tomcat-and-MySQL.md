log in to the AWS account using the link
click the ec2 tab
launch instance (we named oitpurdue)
choose an ami
launch 
create 
oitpurdue

sh into the .pem file (that needs to be changed from a .txt to a .pem file)
response: 
(yes) 
chmod 600 iotpurdue.pem


## Tools
* An AWS Account
* Mac 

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