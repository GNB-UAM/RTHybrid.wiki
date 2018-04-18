# RTHybrid Installation Guide

Needed elements:
* Linux operating system (Ubuntu or Debian recommended)
* Real-time operating system patch for Linux (Xenomai or Preempt-RT)
* DAQ boards drivers (Comedi)
* Graphical User Interface (Qt5)
* XML library for C (libxml2)


## Real-time operating system
### Xenomai
Xenomai is a dual-kernel real-time solution for Linux and offers extremely low latency values. RTHybrid works both on **Xenomai 2** and **Xenomai 3**. Detailed instructions for its installation can be found on their [website](https://xenomai.org/installing-xenomai-3-x/), but we recommend using [RTXI live image with an already patched Ubuntu 16.04](http://rtxi.org/install/).

After Xenomai is installed, it is necessary to add the libraries paths to LDCONFIG following these steps:

```  
$ sudo gedit /etc/ld.so.conf.d/xenomai.conf
```  
Write in the file **/usr/xenomai/lib** and save it.
```  
$ sudo ldconfig
```  

### Preempt-RT
Preempt-RT is the Linux Foundation official single-kernel real-time solution. We recommend installing the latest Debian version (currently the 9th one, Stretch) and then patching it with Preempt-RT.

Follow this steps to install and configure Debian:  
* Download Debian from www.debian.org
* Install Debian: 
    * Graphical installer is available, but technical help may be necessary if you want to keep a previous operating system
    * Choose whatever desktop environment. For low-end machines lightweight options are recommended. If you choose Xfce it can be configured following this instructions: www.github.com/manurs/xfce_config/tree/master/config_files/debian_basic
* Configure sudo command: www.github.com/manurs/guides.md/blob/master/sudo.md

Once Debian is installed, an already patched image can be downloaded from its repositories:
* For 64 bits systems: `sudo apt install linux-image-rt-amd64`
* For 32 bits systems:  `sudo apt install linux-image-rt-686-pae`

## DAQ boards drivers
### Analogy (for Xenomai)
Xenomai includes its own drivers for DAQ devices. More information can be found [here](https://xenomai.org/analogy-general-presentation/).

### Comedi
The [Comedi](http://www.comedi.org/) project develops open-source drivers, tools, and libraries for data acquisition.Installation instructions can be found in the official [Github page](https://github.com/Linux-Comedi/comedi/blob/master/INSTALL), or the following instructions can be used (for 64 bits):
```    
$ sudo apt install git build-essential dkms automake linux-headers-rt-amd64
$ git clone https://github.com/Linux-Comedi/comedi.git
$ cd comedi/
$ ./autogen.sh
$ cd ..
$ sudo dkms add ./comedi
$ sudo dkms install comedi/0.7.76.1+20170502git-1.nodist
$ sudo depmod -a
$ sudo apt install libcomedi0 libcomedi-dev
```

## Additional software
### Qt5
RTHybrid graphical user interface has been designed using the open-source framework [Qt5](https://www.qt.io/). To download it from command-line just enter:
```
sudo apt install qt5-default
sudo apt install qtmultimedia5-dev
```

### libxml2
[Libxml2](http://xmlsoft.org/) is a free XML C parser and toolkit used by RTHybrid to read and write data from this kind of files. It can be easily installed from command-line typing:
```
sudo apt install libxml2
```

