## Welcome to the MeC_python wiki!
Here is a more detailed description of the MeC project.
### The beginning


### Where are we going?


FLIR FlyCapture Camera Setup Steps:
1. Requires Ubuntu 18.04 Bionic
2. Go to https://flir.app.box.com/s/433et5x1lvwqu5jki446g2ejhkg1xyyx and download all the files
3. Extract the 18.04 tgz with ~$ tar zxvf filename.tgz
4. Follow the README inside the extraction
5. Extract the 18.04 gz PyCapture folder
6. Follow the README_Linux in the PyCapture folder
7. run command ~ $ sudo apt install libcanberra-gtk-module libcanberra-gtk3-module to prevent canberra-gtk-module error
8. I had to run ~ $ sudo sh -c 'echo 1024 > /sys/module/usbcore/parameters/usbfs_memory_mb' to get rid of the isochronous error
   To make the change permenant:  add: options usbcore usbfs_memory_mb=1024 to /etc/modprobe.d/usbcore.conf   (sometimes have to create the config)
9. https://www.flir.com/support-center/iis/machine-vision/application-note/understanding-usbfs-on-linux/
   if link doesn't work use the following commands:
   sudo touch /etc/rc.local
   sudo chmod 744 /etc/rc.local
   sudo nano /etc/rc.local
   sh -c 'echo 1000 > /sys/module/usbcore/parameters/usbfs_memory_mb'
   Then check with:
   cat /sys/module/usbcore/parameters/usbfs_memory_mb
   ******************************************************************
   If it fails to set to 1000 can manually one time set it with:
   ~$ sudo sh -c 'echo 1000 > /sys/module/usbcore/parameters/usbfs_memory_mb'  THIS IS WHAT I USED EVERYTIME I SIGNED IN AS THE ABOVE FAILED FOR ME