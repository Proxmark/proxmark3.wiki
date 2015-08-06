==Preparing Enironment With MacPorts==
*An apple computer running OSX with an available USB port.
*This guide will most likely work with :  OSX 10.7 (Lion), 10.8 (Mountain Lion), and 10.9 (Mavericks)
*MacPorts installed: http://www.macports.org
*Xcode installed: https://developer.apple.com/technologies/tools/

===Preparing Proxmark3 Software===
1. Open a terminal: (Command-SPACE Terminal)

2. Use MacPorts to download (and install) components essential to build the Proxmark from  source: 
 sudo port install p7zip readline libusb libusb-compat perl5 wget qt4-mac arm-none-eabi-gcc pkgconfig

3. Install Xcode from the AppStore, this will install the compiler and toolchain ; gcc, make, etc.

4. Check out the latest revision of the Proxmark project: 
 git clone https://github.com/Proxmark/proxmark3.git

5. Enter the repository:
 cd proxmark3

===Detect installed bootrom in the Proxmark3===
6. Insert the Proxmark and run
 system_profiler SPUSBDataType
7. in the output, you will find Proxmark3's Vendor ID and Product ID

CDC Proxmark3:
 Product ID: 0x504d
 Vendor ID: 0x2d2d

HID Proxmark3:
 Product ID: 0x4b8f
 Vendor ID: 0x9ac4

If your Proxmark3 is a HID device, you will need to upgrade it to CDC bootrom by continuing to ''Upgrading Proxmark3 from HID to CDC''. If your Proxmark is a CDC device you can to jump to ''Compiling''.

Example of a full USB device from system_profiler output (Proxmark3 with CDC bootrom):
<pre>
        Communication Device:

          Product ID: 0x504d
          Vendor ID: 0x2d2d
          Version:  0.01
          Speed: Up to 12 Mb/sec
          Manufacturer: proxmark.org
          Location ID: 0x14200000 / 21
          Current Available (mA): 500
          Current Required (mA): 0
</pre>

==Upgrading Proxmark3 from HID to CDC==
8. Disconnect the Proxmark3 from USB.

9. Compile the bootrom, OS and software
 make clean; make
10. Compile HID compatible flasher program, in order to flash the newer bootloader image. 
 cd client/hid-flasher;make
("ld: warning: directory not found for option '-L/usr/local/lib'" is benign and can be ignored)

11. Install the dummy kernel driver to disconnect Apple's HID drivers from the Proxmark3 (requires super-user permissions):
 sudo make install_kext
 sudo kextcache -system-caches
(reboot may be required if step 13 fails)

12. Press the button on Proxmark3 and KEEP IT PRESSED while you reconnect the Proxmark3 to USB. After five seconds you can release the button.

13. Use the HID flasher to upgrade the bootrom:
 ./flasher -b ../../bootrom/obj/bootrom.elf
14. Return to the root of the source code:
 cd ../..
15. Disconnect the Proxmark3 from USB. Press the button on Proxmark3 and KEEP IT PRESSED while you reconnect the Proxmark3 to USB. KEEP THE BUTTON PRESSED! You should see orange and red LED lit side by side.

16. While keeping the button pressed, figure out the device name of the Proxmark3:
 ls /dev/cu*
You should see a device named "/dev/cu.usbmodem####" where the #### is a number. If there are more than one usbmodem, you can disconnect the Proxmark3 and see which one disappears.

17. While still keeping the button pressed, use the CDC flasher to update the FPGA and OS:
 ./client/flasher /dev/cu.usbmodem#### armsrc/obj/fullimage.elf 
18. Disconnect the Proxmark3 from the USB and release the button.

Skip to ''Testing'', as your software is compiled and up to date.

==Compiling==
19. Compile the bootrom, OS and software
 make clean; make
20. Disconnect the Proxmark3 from USB. Press the button on Proxmark3 and KEEP IT PRESSED while you reconnect the Proxmark3 to USB. You can release the button when you see orange and red LED lit side by side.

21. Figure out the device name of the Proxmark3:
 ls /dev/cu*
You should see a device named "/dev/cu.usbmodem####" where the #### is a number. If there are more than one usbmodem, you can disconnect the Proxmark3 and see which one disappears.

22. Update the FPGA and OS:
 ./client/flasher /dev/cu.usbmodem#### armsrc/obj/fullimage.elf 
23. Disconnect the Proxmark3 from the USB

==Testing==
24. Connect the Proxmark3 to the USB.

25. Figure out the device name of the Proxmark3:
 ls /dev/cu*
You should see a device named "/dev/cu.usbmodem####" where the #### is a number. If there are more than one usbmodem, you can disconnect the Proxmark3 and see which one disappears.

26. Run the proxmark client and output the versions:
 ./client/proxmark3 /dev/cu.usbmodem####
 hw version

Example output:
<pre>
proxmark3> hw version
Can't open logfile, logging disabled!
#db# Prox/RFID mark3 RFID instrument                 
#db# bootrom: master/v1.1.0-195-g9262311-suspect 2015-01-30 15:02:57                 
#db# os: master/v1.1.0-214-g146c201-suspect 2015-02-05 20:12:15                 
#db# HF FPGA image built on 2015/01/15 at 12:19:06                 
uC: AT91SAM7S256 Rev B          
Embedded Processor: ARM7TDMI          
Nonvolatile Program Memory Size: 256K bytes          
Second Nonvolatile Program Memory Size: None          
Internal SRAM Size: 64K bytes          
Architecture Identifier: AT91SAM7Sxx Series          
Nonvolatile Program Memory Type: Embedded Flash Memory          
</pre>

27. Quit the proxmark client application:
 quit
