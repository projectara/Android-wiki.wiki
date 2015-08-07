# **Setting up the build environment**
* Please be sure you have completed all of the steps in the Getting Started guide for your reference platform:
	* [[Getting Started with the Jetson reference platform|Getting-Started-with-the-Jetson-reference-platform]]
	* [[Getting Started with the Helium reference platform|Getting-Started-with-the-Helium-reference-platform]]
* Then:

	`sudo apt-get install dpkg-dev`
* Next, initialize the Android build environment on your host machine as described [here](http://source.android.com/source/initializing.html).  
Project Ara Android uses the repo branch: projectara-5.1 (included in commands below).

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

* Follow the directions for placing your device in fastboot mode:
	* [[How to place Jetson into fastboot mode|Getting-Started-with-the-Jetson-reference-platform#how-to-place-jetson-in-fastboot-mode]]
	* [[How to place Helium into fastboot mode|Getting-Started-with-the-Helium-reference-platform#how-to-place-helium-in-fastboot-mode]]
* Flash the Android images to your device

	```
	$ sudo fastboot flash boot $OUT/boot.img
	$ sudo fastboot flash cache $OUT/cache.img
	$ sudo fastboot flash system $OUT/system.img
	$ sudo fastboot flash userdata $OUT/userdata.img
	# The "dtb" step below is only required for the Helium platform
	# (skip this for Jetson)
	$ sudo fastboot flash dtb $OUT/pxa1928-helium.dtb
	```

# **How to build and test kernel changes**

This section describes the basic work flow of building the kernel/ramdisk package (boot.img) and then testing it on the device to see your changes.

* Complete all of the steps in the first section of this page:  
[[Setting up the build environment|Build-and-Boot-Instructions-for-Ara-Android#setting-up-the-build-environment]]
* Make your changes to the kernel sources located in kernel/tegra, kernel/mrvl-3.10 or the greybus modules located in external/greybus
* If this is a new compiling session, you will need to begin with the following 3 commands on your host:

	```
	$ cd <location where you placed mydroid-ara>
	$ source build/envsetup.sh
	# Select the desired build target and configuration
	$ lunch jetson-eng|ara_pxa1928-eng
	```

* To build only the Android boot image (kernel + initrd) enter the following command on your host:

	`$ make -j16 bootimage`

* Follow the directions for placing your device in fastboot mode:
	* [[How to place Jetson into fastboot mode|Getting-Started-with-the-Jetson-reference-platform#how-to-place-jetson-in-fastboot-mode]]
	* [[How to place Helium into fastboot mode|Getting-Started-with-the-Helium-reference-platform#how-to-place-helium-in-fastboot-mode]]

* **Note:** Helium platform requires device tree binary to be flashed to the "dtb" partition.  If you have made changes to the device tree for some reason, then you should flash your images to the device (don't this the "test" method below).
* Once the device is in fastboot mode, you can "test" boot your custom boot.img by using "fastboot boot" to **load your boot.img directly into memory** and start:

	`$ sudo fastboot boot $OUT/boot.img`

* Or if you prefer to flash the device with your new boot.img you can use "fastboot flash boot" to **write the boot.img to the "boot" partition**.  Follow this up with "fastboot reboot" to restart the device and use the newly flashed boot.img:

	```
	# The "dtb" step below is only required for the Helium platform
	# (skip the next line for Jetson)
	$ sudo fastboot flash dtb $OUT/pxa1928-helium.dtb
	$ sudo fastboot flash boot $OUT/boot.img
	$ sudo fastboot reboot
	```

	**NOTE: If you are trying to test a newly created boot.img, it will be located in the $OUT directory. The $OUT directory is set by using the "lunch" command.  When starting a new session, $OUT will be undefined until that step is run above.  Unless changed via environment settings, the $OUT location is out/target/product/{device} (jetson or pxa1928) relative to where your Android directory is located.**