# under construction

# Platforms/Devices
[Desktop](#desktop-setup-and-usage-guide)

[Android](#android-setup-and-usage-guide)

[Single-Board-Computer](#single-board-computer-setup-and-usage-guide)

[Web](#web-setup-and-usage-guide)

## Desktop Setup and Usage Guide

**_DigiView is currently using the original proof-of-concept as originally written by [Joonas,](https://fpv.wtf/) and compiled and organized by [tenten8401](https://github.com/tenten8401), belovedly known as [VOC-POC.](https://github.com/fpv-wtf/voc-poc) As such, using this requires some amount of manual effort and minor computer-related knowledge, but is still relatively easy to use. We plan on replacing this solution with a more elegant and user-friendly set up in the very near future. If you find this process difficult, you can always use the web app version at [live.fpvout.com](live.fpvout.com), which will work on nearly any computer. However, the following driver installation steps will still need to be performed. Go down to the [Web](#web-setup-and-usage-guide) section for more details._**

### Driver installation
* Download the following zip file: [https://b3yond.d3vl.com/DJIVideoOut.zip](https://b3yond.d3vl.com/DJIVideoOut.zip). Extract the contents of the zip to place of your choosing. It is recommended to keep everything consolidated in one folder.

* Turn your DJI goggles on and plug them into USB. There's no need to turn on the vista/air unit just yet.

* Go to the folder where you extracted the zip, and locate and run the "Install Drivers.exe" file 

* In the drop down list of connected devices near the top of the program, there should be an entry called "Bulk interface", select it. Click install drivers, and then wait. This may take several minutes depending on your computer, and there may not be an progress indicator. Once finished, close the program.

### Running the program
* Go back to the folder where the extracted files are. Inside, there are four different versions of the DigiView player. The first two are: 

  * **Run VOC.bat** - This is the default playback program and the most stable/compatible.

  * **Run VOC - experimental - Low Latency.bat** - This uses more aggressive encoding settings and typically results in a much lower latency video feed. Video frames may drop depending on system, but for a lot of users this works well.

* If you have 2 different GPUs in your computer (these are typically laptops with a separate dedicated GPU, or desktops that have a CPU with integrated graphics) you can opt to run the program on GPU #2 (this is typically the dedicated GPU and NOT the CPU integrated graphics) by running one of the following: 

  * **Run VOC - Hybrid GPU.bat**

  * **Run VOC - experimental - Low Latency - Hybrid GPU.bat**

_Because we can't account for all the different types of system configurations, you should always try to use the normal, **non-hybrid** files first, and only switch to use using the hybrid files if you experience performance issues._

* After running the chosen file, power on your Airunit/Vista. Video should start playing within a few seconds.

  * PLEASE NOTE: If you are using the Caddx Vista, it is **HIGHLY** recommended you turn OFF ***"auto-temp protection"***. This can be done in the goggles' settings menu after the goggles and Vista connect, found in the "Device" sub-menu. If you do not get video after turning this off, unplug/replug the goggles. If you NEED to run auto-temp protection, then video _should_ play once the craft is armed, though this is not always consistent.

* Lastly, if you see LIBUSB_ERROR_NOT_FOUND, re-run the driver install step above.

<br/><br/>
## Android Setup and Usage Guide
***DigiView Android is currently in active development in preparation for our our Beta and Google Play launch. As such, the UI is still in development. This guide will be completed once the workflow is in a consistent state. For now, please refer to the [README.](https://github.com/fpvout/DigiView-Android/blob/dev/README.md)***

<br/><br/>
## Single-Board-Computer Setup and Usage Guide
_coming soon_

### ***Draft constructions***
### Installation

* Download the latest release from here [https://github.com/fpvout/DigiView-SBC/releases](https://github.com/fpvout/DigiView-SBC/releases)

This image is compatible with Pi2B and better, and can be run on Pi Zero by changing the GPU memory allocation (See README.MD for details).

Unzip and flash to a MicroSD card using a tool like Balena Etcher.

Connect a monitor, then connect power supply to the Pi (The Pi will boot twice the first time you power it up).
The first time you boot, you should expect it to take a while and reboot itself. Be patient and don't interrupt the Pi, this is normal behavior.

When the DigiView logo is on the screen, power your air unit and goggles, then attach your goggles to the Pi.

Your FPV feed should start playing. If it doesn't show up in a few seconds, replug the goggles into the Pi.

When you're done, disconnect the USB and the app will close.

There are two ways to shut down the Pi without a mouse and keyboard. If you have a touch screen, you can long press on the desktop and select Shutdown from the menu that appears. If you don't have a touch screen, the other option is to pull GPIO 26 to ground for 5 seconds (i.e., with a momentary switch between GPIO 26 and the ground pin adjacent to GPIO 26).

username: fpvout
password: fpvout

See the Readme.md file for more information.
Power on our Raspberry Pi and wait for it to boot fully.
You must have a monitor of some kind connected to the SBC before booting the Pi.
Power on your googles.
Power your drone.
Wait for the link to be established.
Plug the USB cable into a USB port your Raspberry Pi.
Streaming is triggered when the Goggles are connected to the Pi via USB, so you should see video shortly after plugging in.
If video latency is poor or image quality is bad, try replugging the USB.
It is strongly recommended that you plug/unplug the Pi end of the cable: you would rather wear out the connector on the Pi than your goggles!

<br/><br/>
## Web Setup and Usage Guide
_coming soon_

_archiving for wiki editors:
record keeping: https://zadig.akeo.ie/
https://github.com/pbatard/libwdi/releases/download/b730/zadig-2.5.exe
zadig from CLI for auto driver install on the desktop version https://github.com/pbatard/libwdi/blob/master/examples/wdi-simple.c_