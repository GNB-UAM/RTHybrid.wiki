# RTBiomanager Installation Guide

Needed elements:
* Real-time operating system (Linux patched with Xenomai or Preempt-RT)
* DAQ boards drivers (Comedi)

Optional elements:
* Graphical User Interface (Qt5)

## Real-time operating system
### Xenomai
Xenomai is a dual-kernel real-time solution for Linux. The latest version is Xenomai 3, but our software is designed for **Xenomai 2**. Detailed instructions for its installation can be found on their [website](https://xenomai.org/installing-xenomai-2-x/), but we recommend using [RTXI live image with an already patched Ubuntu 14.04](http://rtxi.org/install/).

### Preempt-RT

