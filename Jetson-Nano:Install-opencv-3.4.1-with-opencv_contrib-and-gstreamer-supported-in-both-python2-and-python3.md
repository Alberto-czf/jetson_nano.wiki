After you wrote image(Jetson Nano Development Kit SD Card Image) to the microSD card, you can follow this Wiki to install opencv3.4.1 with opencv-contrib and Gstreamer supported in both python2 and python3.

1. Configure some things.
>$ sudo nvpmodel -m 0

>$ sudo jetson_clocks
   
>$ mkdir -p ${HOME}/project

>$ cd ${HOME}/project

>$ git clone https://github.com/jkjung-avt/jetson_nano.git

>$ cd jetson_nano/

>$ ./install_basics.sh 

2. Configure the swap partition

>$ sudo fallocate -l 8G /mnt/8GB.swap

>$ sudo mkswap /mnt/8GB.swap

>$ sudo swapon /mnt/8GB.swap

Then,open the file ***/etc/fstab***,eg:`sudo vim /etc/fstab`. Add the following line into it.

>/mnt/8GB.swap  none  swap  sw 0  0



