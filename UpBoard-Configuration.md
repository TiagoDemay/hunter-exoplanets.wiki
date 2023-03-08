**Login ID: ubuntu** 

**PASSWORD:turin**

<aside>
⚠️ **NOTE:** This instruction was tested on Upboard with Ubuntu 20.04

</aside>

# Sistem Operational Installation

1. Download Ubuntu 20.04.4 ISO from the Ubuntu download page, we used server edition

[](https://releases.ubuntu.com/20.04/ubuntu-20.04.5-live-server-amd64.iso)

1. Burn the downloaded image on a USB stick. We suggest using etcher or rufus for doing that. You can download the suggested software from:

[https://etcher.io](https://etcher.io/)

[https://rufus.ie](https://rufus.ie/)

1.  Insert the USB installer disk in an empty USB port and proceed with a normal Ubuntu installation.

## Setup UpBoard kernel

To access the upboard gpios, we need to change the default kernel to UpBoard kernel.

1. Add the upboard repository:

```bash
sudo add-apt-repository ppa:up-division/5.4-upboard
```

1. Update the repository list

```bash
sudo apt update
```

1. Remove all the generic installed kernel

```bash
sudo apt autoremove --purge 'linux-.*generic'
```

1. Install the tested kernel:

```bash
sudo apt-get install linux-generic-hwe-18.04-5.4-upboard
```

1. Install the updates:

```bash
sudo apt dist-upgrade -y
sudo update-grub
```

1. Reboot the system

```bash
sudo reboot
```

1. Test if all is done right:

```bash
uname -a

Linux upxtreme-UP-WHL01 5.4.0-1-generic #2~upboard2-Ubuntu SMP Thu Jul 25 13:35:27 UTC 2019 x86_64 x86_64 x86_64 GNU/Linux
```

## C**onfiguring the drivers**

To be able to use the GPIO, PWM, SPI, I2C and UART functionality with a normal user

1. Install the upboard-extras

```bash
sudo apt install upboard-extras
```

1. Add the user that needs to access the HAT funcionality
    
    GPIO
    
    ```bash
    sudo usermod -a -G gpio $USER
    ```
    
    LEDs
    
    ```bash
    sudo usermod -a -G LEDS $USER
    ```
    
    SPI
    
    ```bash
    sudo usermod -a -G SPI $USER
    ```
    
    I2C
    
    ```bash
    sudo usermod -a -G i2c $USER
    ```
    
    UART
    
    ```bash
    sudo usermod -a -G dialout $USER
    ```
    

1. Reboot the system to apply the permission changes

```bash
sudo reboot
```

## Installing RPi.GPIO library

To have access to GPIO with python, install the RPi.GPIO lib for upboard

1. This package provides a class to control the GPIO on a Raspberry Pi, ported
to work on the UP board hardware, Download the GitHub

```bash
git clone https://github.com/emutex/RPi.GPIO.git
```

1. Install the package 

```bash
sudo python3 RPi.GPIO/setup.py install
```

1. Clone Blinkt repository

```bash
git clone https://github.com/pimoroni/blinkt.git
```

1. Install the blinkt package 

```bash
pip install blinkt
```

1. Run one example

```bash
python3 blinkt/examples/rainbow.py
```

### References:

[Ubuntu_20.04](https://github.com/up-board/up-community/wiki/Ubuntu_20.04)

[https://github.com/pimoroni/blinkt](https://github.com/pimoroni/blinkt)