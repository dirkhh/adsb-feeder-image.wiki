<!-----

You have some errors, warnings, or alerts. If you are using reckless mode, turn it off to see inline alerts.
* ERRORs: 0
* WARNINGs: 0
* ALERTS: 5

Conversion time: 3.193 seconds.


Using this Markdown file:

1. Paste this output into your source file.
2. See the notes and action items below regarding this conversion run.
3. Check the rendered output (headings, lists, code blocks, tables) for proper
   formatting and use a linkchecker before you publish this page.

Conversion notes:

* Docs to Markdown version 1.0β34
* Sat Jun 17 2023 12:00:44 GMT-0700 (PDT)
* Source doc: Copy of IDIOTS GUIDE TO BUILDING YOUR OWN AIRCRAFT DATA RECEIVER
* This document has images: check for >>>>>  gd2md-html alert:  inline image link in generated source and store images to your server. NOTE: Images in exported zip file from Google Docs may not appear in  the same order as they do in your doc. Please check the images!

----->

# QUICKEST WAY TO BUILD YOUR AIRCRAFT RECEPTION STATION

This document was created by @kx1t and slightly edited by @dirkhh

## Introduction

This quick-start guide allows you to build a receiver and start seeing what aircraft fly above your location in no time, and at minimum expense. Each step has “minimum configuration” steps, and discusses some ideas on how to make it better at an additional cost or effort.


## Hardware needs

For a minimal configuration, you need:

* A small single board computer (“SBC”): Raspberry Pi 3B+, or Orange Pi, or Libre Computer Le Potato
* A power supply for your SBC. The ones listed above use 2.4 Amps micro-USB, but make sure you use one with the correct connector and recommended power for your SBC.
* A (good quality) SD card of at least 32 Gb. The SBC will write to it often, so high quality is important. SanDisk Ultra or Samsung High Endurance are good brands
* If your SBC doesn’t have on-board Wifi (for example, Le Potato), a Wifi dongle or an Ethernet cable **NOTE - right now WiFi only works with RaspberryPi boards**
* A RTL2832 SDR dongle. This can be a “cheap” one
* An antenna for the SDR dongle

You also should have access to a computer (Windows, Mac, Linux) and an SD card writer. This will be used for the initial setup; once everything is running, you can access the flight map from your phone or other device.

If you want to upgrade your hardware parts to something better, then consider this:

* A better/faster SBC. This will help with faster processing and it will enable running more things in parallel. For example, a Raspberry Pi 4 (with 2Gb or more memory). The list of supported SBC can be found at the [ADSB Feeder Image site](https://github.com/dirkhh/adsb-feeder-image#adsb-feeder-image). Even better would be an Intel NUC, or an old Laptop on which you can put Ubuntu Server Linux instead of Windows, but please be aware that the instructions below won’t work for these. Instead, you can look [here](https://sdr-enthusiasts.gitbook.io/ads-b/) to set up your Linux x86 system manually.
* An enclosure (case) with cooling for your SBC. Cooling is important - things will get hot!
* A better quality SDR dongle, preferably one with built-in LNA and filter. For example: FlightAware Pro+ (blue), RadarBox SDR (red), ADSBExchange Blue. My personal preference is the FA Pro+ dongle
* A better antenna that is mounted outside. For example, ADSBExchange vertical, FlightAware vertical, Radarbox vertical
* A larger SD card: 64 Gb or 128 Gb. You won’t need the space, but because of the way SD cards work and how Linux writes to them, larger SD cards will have a lot longer usable life than small ones

For our setup we will use this minimal configuration. Feel free to use different components as per the list above: the setup instructions will be the same:

<img align="left" width="276" alt="Components" src="https://github.com/dirkhh/adsb-feeder-image/assets/237471/9e5fcbb8-3c6b-45fe-b989-102e1c4d985c">
                         
* Libre Computer Le Potato SBC
* SanDisk Ultra 32 Gb SD card
* CanaKit micro-USB power supply
* No-name SDR
* No-name 1090 MHz “rubber duck” antenna

<br clear="left">

## Setup


### Step 1: Download and write the ADSB Feeder Image to the SD card

The following steps are all performed using your PC or Mac machine. The photos/images will show how it’s done on a Mac, and it’s very similar in Windows:


1. Place the micro-SD into the SD card writer and connect it to the computer. Verify that your computer can “see” the SD card


<img width="140" alt="SD card in card reader" src="https://github.com/dirkhh/adsb-feeder-image/assets/237471/79d70462-1b86-458b-b1f6-9b07b5ce817c">
<img width="116" alt="Screenshot showing an unnamed card" src="https://github.com/dirkhh/adsb-feeder-image/assets/237471/7e0dd1f6-abf0-4b59-b6de-a14ecb86b541">

2. We will use **Raspberry Pi Imager** to write the OS to the SD card, you can download it to your computer from here: [https://www.raspberrypi.com/software/](https://www.raspberrypi.com/software/)
3. Download the appropriate ADSB Feeder Image to your PC - pick the version that is appropriate for your SBC here: [https://github.com/dirkhh/adsb-feeder-image/releases/latest](https://github.com/dirkhh/adsb-feeder-image/releases/latest)

	
<img align="left" width="224" alt="Screenshot 2023-06-17 at 12 18 45" src="https://github.com/dirkhh/adsb-feeder-image/assets/237471/2f3bd758-c130-47bc-8ee3-d45cfec28593">

In my case, I’ll pick the `adsb-feeder-lepotato-...img.xz` file

<br clear="left">

4. Start **Raspberry Pi Imager** and:
    1. Click **Choose OS**, scroll to the bottom and click **Use custom**. Then select the `adsb-feeder….img.xz` file you downloaded in step 3. 
<img width="349" alt="Screenshot 2023-06-17 at 12 18 56" src="https://github.com/dirkhh/adsb-feeder-image/assets/237471/c08cc7c8-2509-4d81-8c8b-b22a4a235d75"><br clear="left">
    2. Back on the initial screen, click **Choose Storage** and select the SD card you inserted. **DOUBLE CHECK THAT YOU SELECTED THE CORRECT VOLUME AS IT WILL BE ERASED/OVERWRITTEN IN THE NEXT STEPS.**
    3. Click the **cogwheel icon** and set the following options. (**Don’t set the hostname**). Use Username “pi” for consistency and pick your own password. If needed, enable “Configure Wireless LAN”, and preset your SSID and Wifi password (**only supported on Raspberry Pi images**)
<img align="center" width="237" alt="Screenshot 2023-06-17 at 12 19 06" src="https://github.com/dirkhh/adsb-feeder-image/assets/237471/a9de4a42-5d7f-44d4-887e-bf187d7a9f4f">
<br clear="left">
    4. Now click **Write** and read/follow the subsequent dialog. The image will be written to the SD card, and it will verify that it was written error-free.
    5. If all was written correctly, a dialog box will show that you can remove the SD card. Please do so


### Step 2: Hardware Setup of your SBC



1. First place the SD card into the slot of the SBC. Note - for most SBCs, insert the SD card upside down:
<img align="left" width="172" alt="SD card inserted with the label facing down" src="https://github.com/dirkhh/adsb-feeder-image/assets/237471/b274b5a0-fcc6-49d8-ac92-ee89dbd331ea">
SD card inserted with the label facing down
<br clear="left">
2. Connect the antenna to the SDR and insert the SDR into any of the open USB slots
3. Finally, connect the power supply to the micro-USB slot and power up your SBC. The LED lights should be on now.
4. Wait a few minutes for the SBC to complete it’s initial boot cycle

   
<img width="214" alt="running hardware" src="https://github.com/dirkhh/adsb-feeder-image/assets/237471/a7aa6d58-9770-41c2-a056-4a872a26ce73">
<br clear="left">

### Step 3: software setup of your SBC



1. A few minutes after initially powering up your SBC, browse to this address: [http://adsb-feeder.local:5000/](http://adsb-feeder.local:5000/). If this doesn’t work, then go here: [http://my.adsb.im/](http://my.adsb.im/) 
2. Follow the instructions on that website