This is a guide for compiling the Proxmark3 firmware on the Linux Distribution: OpenSuse  It has been verified working as of Suse 4.4 aarch64 release.
==Preparing Proxmark3 Software==
Open a terminal:
Download and install the essentials to build Proxmark3 from source:
  sudo zypper install git build-essential libreadline5 libreadline-dev gcc-arm-none-eabi libusb-0.1-4 libusb-dev libqt4-dev ncurses-dev perl pkg-config

Check out the latest revision of the Proxmark project:
  git clone https://github.com/Proxmark/proxmark3.git

Open the recently cloned Proxmark3 repository
  cd proxmark3

Now compile the bootrom, OS and software.
  make clean && make all