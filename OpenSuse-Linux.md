==Preparing Proxmark3 Software==
Open a terminal:
Download (and install) Git, p7zip, and components essential to build the Proxmark from  source: 
 sudo zypper install git p7zip make gcc readline dev-libs/libusb perl wget dev-qt/qt-meta:4
==Plug in the Proxmark3==
Insert the Proxmark and check “dmesg”, you will get one of the following outputs that will affect the next few steps.