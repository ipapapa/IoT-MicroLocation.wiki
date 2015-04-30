sh into the .pem file (that needs to be changed from a .txt to a .pem file)
response: 
(yes) 
chmod 600 iotpurdue.pem

### Tools
* An AWS Account
* Mac 

## Installation for Windows
* Log into you account and from the list of Amazon Web Service select EC2.
* Time to create an instance to install: click the button Launch Instance.
* Select the Quick Launch Wizard option and the Amazon Linux AMI 2013.03.01 64 bit instance. Click "Continue"
* Pop up with a PEM file download will be created. Download and in a Finder window, and rename the file from ".pem.txt" and remove the ".txt". Resume on page.
* Create a new key pair. Enter a name for your key pair (i.e. christophe) and download your key pair (i.e. iotpurdue.pem).
  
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