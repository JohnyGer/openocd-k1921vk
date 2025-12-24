# **UPDATE OPENOCD FOR LINUX**

1. Install All Required Dependencies

Run the following command to install the essential tools and every library needed for full adapter support:

```
sudo apt update
sudo apt install -y build-essential git autoconf automake libtool pkg-config \
libusb-1.0-0-dev libftdi1-dev libhidapi-dev libjaylink-dev libgpiod-dev libcapstone-dev

```

-    **libusb-1.0-0-dev:** Required for ST-Link, J-Link, and most USB devices.
-    **libftdi1-dev:** Required for FTDI-based adapters (MPSSE mode).
-    **libhidapi-dev:** Required for CMSIS-DAP adapters.
-    **libgpiod-dev:** Required for Linux GPIO bitbang support.
-    **pkg-config:** Essential for the configuration script to locate these libraries. 

2. Configure with All Drivers Enabled

Once the libraries are installed, navigate to your OpenOCD source directory and run the configuration script with the `--enable-adapters` flag to try and enable everything automatically:

```
./bootstrap
./configure --enable-adapter

```

3. Verify the Summary

After `./configure` finishes, check the "OpenOCD configuration summary" printed at the end of the output. Your desired programmers should now show **"yes"** instead of "no."

4. Build and Install

If the summary looks correct, compile and install:

```
make -j$(nproc)
sudo make install

```

5. First, let's check how OpenOCD works.

Checking the version of the installed Openocd.

```
user@user: openocd --version
Open On-Chip Debugger 0.12.0+dev-00522-g7352db949-dirty (2025-12-24-20:46)
Licensed under GNU GPL v2
For bug reports, read
	http://openocd.org/doc/doxygen/bugs.html

```
We check the availability of the stlink configs we need.

```
openocd -f interface/stlink.cfg -f target/k1921vk028.cfg

```

