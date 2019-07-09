  After you wrote image(Jetson Nano Development Kit SD Card Image) to the microSD card, you can follow this Wiki to install opencv3.4.6 with opencv-contrib and Gstreamer supported in both python2 and python3.

1. Configure some things.
>$ sudo nvpmodel -m 0

>$ sudo jetson_clocks
   
>$ mkdir -p ${HOME}/project

>$ cd ${HOME}/project

>$ git clone https://github.com/Alberto-czf/jetson_nano.git

>$ cd jetson_nano/

>$ ./install_basics.sh 

2. Configure the swap partition

>$ sudo fallocate -l 8G /mnt/8GB.swap

>$ sudo mkswap /mnt/8GB.swap

>$ sudo swapon /mnt/8GB.swap

Then,open the file ***/etc/fstab***,eg:`sudo vim /etc/fstab`. Add the following line into it.

>/mnt/8GB.swap  none  swap  sw 0  0

3. reboot the system to take these effect.

> $ sudo reboot

4. install all things using the shell script.

>$ cd ${HOME}/project/jetson_nano

>$ sudo ./install_opencv-3.4.6.sh

Waiting...
Finished.

If you are unfortunate(You get errors when you run the cmake),you can remove ***build*** file and recreate it and do the cmake again! 
