## Introduction

The installation guide is an effort to centralize documentation into a single, coherent wiki resource. This page contains the installation instructions for the keypad system.

### Architectures
The keypad software will run on any architecture that wxWidgets runs on, although this guide will concentrate on the Raspberry Pi 3 or 4.

### Hardware Required
* Raspberry Pi 3 or 4.
* Network connection - Either wired or unwired.
* MicroSD card (at least 8 GB)

### How the installation is structured

| Step  | Result                       |
| :---: | ---                          |
| 1     | Base Raspberian Installation |
| 2     | Python Modules Installation  |
| 3     | Keypad Software Installation |

## Step 1 - Base Raspberian Installation

### Obtain the media
You will need to download the compressed image file of Raspberry Pi OS (32-bit) with desktop (not one with recommended software) from the [Raspbian download site](https://www.raspberrypi.org/downloads/raspbian/).

_Note: These steps were tested with the April 2020 image._

### Burning the media
* Extract the compressed image.
* Using Raspberry Pi Imager found [here](https://www.raspberrypi.org/downloads/) burn the image to the MicroSD card.
* Mount the MicroSD card into the computer/laptop and add a blank file called ssh to the boot partition.

### Perform installation
* Mount MicroSD card into Raspberry Pi and turn it on.
* Use default values for the installation, making sure you make a note of the password you use for user 'pi'.

#### Touchscreen Driver
The keypad requires touchscreen drivers to be installed, this is done using the following commands:
* git clone https://github.com/Elecrow-keen/Elecrow-LCD5.git
* cd Elecrow-LCD5/
* chmod u+x Elecrow-LCD5
* sudo ./Elecrow-LCD5

The Raspberry Pi will be rebooted.  After it has rebooted, you should be able to use the touchscreen.

## Step 2 - Python Modules Installation

### wxPython

### The rest
- Twisted: pip3 install twisted
- Jsonschema: pip3 install jsonschema
- service_identity: pip3 install service_identity

## Step 3 - Keypad Software Installation
TBD
