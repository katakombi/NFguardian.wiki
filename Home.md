# NFguardian - block the sh*t out of your internet

## Intro
NFguardian let you setup a personal router which blocks out malicious sites from your home.

## Requirements
* Linux x86_64 machine with git installed (just needed for building the firmware image)
* Tp-Link TL WR-1043-ND router hardware (get it 2nd-hand on EBay for ~20$)

## Usage
* Power the device and connect vswitch port 1 with your PC via cable.
* Connect to the stock firmware. Upload and flash the firmware image (factory build).
* Remove cable from PC and connect to 'CrazySSID' with password 'CrazyPwd'.
* Open https://192.168.1.1 in your browser in order to configure the router (first accept the certificate).
* Connect WAN and modem via cable to get internet access.
* Ad- and pornsite-blocking should work out of the box. 