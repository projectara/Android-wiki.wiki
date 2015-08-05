# **Setting up the Ara Android build environment**
* Please be sure you have completed all of the steps in the [Getting Started with the Jetson reference platform](https://github.com/projectara/Android-wiki/wiki/Getting-Started-with-the-Jetson-reference-platform)
* Then:

	`sudo apt-get install dpkg-dev`
* Next, initialize the Android build environment on your host machine as described [here](http://source.android.com/source/initializing.html).  Project Ara Android uses the repo branch: projectara-5.1 (included in commands below).

	**NOTE: You will need to perform the sections for both 12.04 AND 14.04 if you're on Ubuntu 14.04 or higher.**
* Make sure to set your git user name and email via the following commands:   

	```
	$ git config --global user.email "you@example.com"
	$ git config --global user.name "Your Name"
	$ mkdir mydroid-ara
	$ cd mydroid-ara
	$ repo init -u http://git-ara-mdk.linaro.org/platform/manifest.git -b projectara-5.1
	$ repo sync -j8
	```

# **Building the reference code**
* The following commands should be performed on your host machine:

	```
	$ cd <location where you placed mydroid-ara>
	$ source build/envsetup.sh
	# Select the desired build target and configuration
	$ lunch jetson-eng|ara_pxa1928-eng
	$ make -j16
	```

	At the end of this build, there will fastboot flashable .img files located in the $OUT directory.

	**NOTE: $OUT directory is set by using the "lunch" command.  When starting a new session, $OUT will be undefined until that step is run above.  Unless changed via environment settings, the $OUT location is out/target/product/jetson(or pxa1928) relative to where your Android directory is located.**

# **Entering recovery / Flashing OTA packages [OPTIONAL]**
* Copy the otapackage .zip file to a vfat formatted SD card and insert that card into Jetson
* Make sure you have a USB mouse connected to the [primary USB port](http://releases-ara-mdk.linaro.org/static/wiki-images/Ports.jpg)
* Power on the device normally using the [power button](http://releases-ara-mdk.linaro.org/static/wiki-images/Power-and-Force-Recovery-Buttons.png)
* Immediately *AFTER* pressing the power button, press the [force_recovery button](http://releases-ara-mdk.linaro.org/static/wiki-images/Power-and-Force-Recovery-Buttons.png), this triggers recovery mode. **If your device seems unresponsive: you *may* have pressed force_recovery too early (this causes the device to go into download mode). Try using the "reset" button, and then press force_recovery again (in the first 1-2 second of boot).**
* Once in recovery, use your mouse to navigate and select "Install" button
* Find the gray area for "Storage:" and make sure it says "Micro SDcard", if not click on it and select "Micro SDcard"
* Find the otapackage .zip file you copied to your SD card and click on it.
* Use the mouse to drag the blue arrow across the "Swipe to Confirm Flash" area to start the update
* Once complete, choose "Reboot"

# **How to build and test kernel changes**

This section describes the basic work flow of building the kernel/ramdisk package (boot.img) and then testing it on the Jetson device to see your changes.

* Make sure you have followed the steps in these sections:
	* [[Required packages|Build-and-Boot-Instructions-for-Jetson-reference-platform#required-packages]]
	* [[Instructions for using the NVflash package|Build-and-Boot-Instructions-for-Jetson-reference-platform#instructions-for-using-the-nvflash-package]]
	* [[Setting up your Android build environment|Build-and-Boot-Instructions-for-Jetson-reference-platform#setting-up-your-android-build-environment]]
	* [[Building the reference code|Build-and-Boot-Instructions-for-Jetson-reference-platform#building-the-reference-code]]
* Make your changes to the kernel sources located in kernel/tegra or the greybus modules located in external/greybus
* If this is a new compiling session, you will need to begin with the following 3 commands on your host:

	```
	$ cd <location where you placed mydroid-ara>
	$ source build/envsetup.sh
	$ lunch jetson-eng
	```

* To build only the Android boot image (kernel + initrd) enter the following command on your host:

	`$ make -j16 bootimage`

* Place the device in fastboot mode by following these directions: "[[How to place Jetson in fastboot mode|Build-and-Boot-Instructions-for-Jetson-reference-platform#how-to-place-jetson-in-fastboot-mode]]"
* Once the device is in fastboot mode (serial console will show "Found reboot-mode = bootloader!"), you can "test" boot your custom boot.img by using "fastboot boot" to **load your boot.img directly into memory** and start:

	`$ sudo fastboot boot <location of boot.img>`

* Or if you prefer to flash the device with your new boot.img you can use "fastboot flash boot" to **write the boot.img to the "boot" partition**.  Follow this up with "fastboot reboot" to restart the device and use the newly flashed boot.img:

	```
	$ sudo fastboot flash boot <location of boot.img>
	$ sudo fastboot reboot
	```

	**NOTE: If you are trying to test a newly created boot.img, it will be located in the $OUT directory. The $OUT directory is set by using the "lunch" command.  When starting a new session, $OUT will be undefined until that step is run above.  Unless changed via environment settings, the $OUT location is out/target/product/jetson relative to where your Android directory is located.**


# **How to place Jetson in fastboot mode**
Jetson can be placed into "Fastboot" mode in several ways.  Each method is described below depending on the device's power state and ability to use a serial console.

**NOTE: Fastboot protocol will require a USB connection from your host to the micro USB port on Jetson.**

* [from power off state / using serial console]:
	* Confirm serial connection by following "[[Establish Serial Communications|Build-and-Boot-Instructions-for-Jetson-reference-platform#establish-serial-communications]]" instructions above.
	* Power on the device normally
	* Interrupt the autoboot delay during boot by pressing enter in minicom

		`Hit any key to stop autoboot:  3`

	* Once interrupted you should see a prompt

		`Tegra124 (Jetson TK1) #`

	* Use the "fastboot" u-boot command to place the device into fastboot mode.

		`Tegra124 (Jetson TK1) # fastboot`

* [from powered on state / using serial console]:
	* Confirm serial connection by following "[[Establish Serial Communications|Build-and-Boot-Instructions-for-Jetson-reference-platform#establish-serial-communications]]" instructions above.
	* In the minicom window, press enter a few times to see the console prompt

		`shell@jetson:/ $`

	* Enter the following command on the serial console to reboot into fastboot mode

		`shell@jetson:/ $ reboot bootloader`

* [if device is booted into Android OS / using adb via USB connected to micro USB port on Jetson]
	* Make sure you have a USB cable connected from your host to the micro USB port on Jetson.
	* To reboot into fastboot mode, enter the following command on the host:

		`$ sudo adb reboot bootloader`

# **Flashing partitions to the device using fastboot**
* Confirm serial connection by following "[[Establish Serial Communications|Build-and-Boot-Instructions-for-Jetson-reference-platform#establish-serial-communications]]" instructions above
* Enter fastboot mode by following the instructions in ""[[How to place Jetson in fastboot mode|Build-and-Boot-Instructions-for-Jetson-reference-platform#how-to-place-jetson-in-fastboot-mode]]""
* Use the fastboot host command to flash an image file to a partition on the device:

	`$ sudo fastboot flash <partition name> <path to .img file>`

	Example: `$ fastboot flash boot boot.img`

* After flashing the partitions, make sure to reboot the device using fastboot:

	`$ sudo fastboot reboot`

# **More Information about Jetson TK1**
* Hardware documentation portal: [http://developer.nvidia.com/embedded-computing](http://developer.nvidia.com/embedded-computing) (not Project Ara specific)
* Public / community portal: [http://elinux.org/Jetson_TK1](http://elinux.org/Jetson_TK1)

# **Known Issues**
* Android: None or stuttering HDMI Audio.  Use headphones for best results