


# Integrating the Wio-WM6180 Wi-Fi HaLow Module with Luckfox Pico Pro

![Luckfox Pico Pro with Seeed Studio Wio-WM6180 Wi-Fi HaLow for XIAO](https://raw.githubusercontent.com/teapotlaboratories/worklog/refs/heads/main/resources/pico-pro_with_wio-wm6180.jpg)

This guide documents the process of integrating the **Seeed Studio Wio-WM6180 Wi-Fi HaLow for XIAO** module based on the [Morse Micro MM6108](https://www.morsemicro.com/wp-content/uploads/2023/02/Morse-Micro_MM6108_Product-Brief_v03.pdf) chipset with a [Luckfox Pico Pro](https://www.luckfox.com/EN-Luckfox-Pico-Pro). The guide follow closely with the official Morse Micro App Note 24: Linux Porting Guide available [here](https://www.morsemicro.com/resources/appnotes/MM_APPNOTE-24_Linux_Porting_Guide.pdf)

## 📘 Table of Contents
1. [Objective](#objective)
2. [Known Issues](#known-issues)
3. [Hardware Used](#hardware-used)
4. [Wiring](#wiring)
5. [Step-by-Step Integration](#step-by-step)
   - [1. Prepare Luckfox SDK & Kernel Source](#1-get-luckfox-sdk-and-prepare-the-kernel-source)
   - [2. Apply Kernel Patch from Morse Micro](#2-apply-kernel-patch-from-morsemicro)
   - [3. Modify Kernel Configuration](#3-additional-kernel-modification)
   - [4. Verify Kernel Changes](#4-verify-kernel-changes)
   - [5. Compile the Morse Micro Driver](#5-compiling-morse-micro-driver)
   - [6. Get Firmware Binaries](#6-get-firmware-binaries)
   - [7. Build User-Space Applications](#7-compiling-the-user-space-application)
   - [8. Prepare RootFS Overlay (Final Integration)](#8-preparing-rootfs-for-pico-pro)
   - [9. Building and Flashing to the Device](#9-building-and-flashing-to-the-device)
   - [10. Test the Driver](#10-test-the-driver)
   - [11. Connecting to a 802.11ah Access Point](#11-connecting-to-a-80211ah-access-point)

## Objective

This document focuses primarily on the **software integration** required to interface the Wio-WM6180 module with the Luckfox Pico Pro. After following this log, the Pico Pro should be able to connect to a 802.11ah access point

The **hardware connection** described here is a **simple prototype setup** intended for testing and demonstration purposes only.  For a production design, a **custom PCB or robust connector solution** should be used to ensure reliability and performance.

## Known Issues

- DTS is still incorrect. Some of the pin can't be controlled by the morse driver
- Cannot join secured access point. Authentication issues that might be caused by wrong DTS

## Hardware Used

- Luckfox Pico Pro (RV1106G2 with 128MB RAM)
	- 32GB SD Card
- Seeed Studio Wio-WM6180 Wi-Fi HaLow for XIAO
	- IPEX to SMA
	- 915MHz SMA Antenna
- Dupont-style jumper ribbon cables. 5cm or as short as possible
- USB-C Cable

## Wiring

Wire the **Luckfox Pico Pro** to the **Wio-WM6180** as shown the table below

|    Luckfox Pico Pro Pin   |     Signal Name     |    Wio-WM6180 Pin   |   Signal Name   |
|---------------------------|---------------------|---------------------|-----------------|
| 39                        | VSYS                | 5V                  | 5V Power        |
| 38                        | GND                 | GND                 | Ground          |
| 36                        | 3V3                 | 3V3                 | 3.3V Power      |
| 15                        | SPI0_MOSI_M0        | D10                 | MOSI            |
| 16                        | SPI0_MISO_M0        | D9                  | MISO            |
| 14                        | SPI0_CLK_M0         | D8                  | SCK             |
| 27                        | GPIO2_A3            | D0                  | RESET           |
| 26                        | GPIO2_A2            | D1                  | WAKE-UP         |
| 25                        | GPIO2_A1            | D2                  | SPI_INT         |
| 12                        | SPI0_CS0_M0         | D3                  | CS              |
| 24                        | GPIO2_A0            | D4                  | BUSY            |

## Step-by-step

### 1. Get Luckfox SDK and Prepare the Kernel source

Install dependencies

    sudo apt update
    sudo apt install -y git ssh make gcc gcc-multilib g++-multilib module-assistant expect g++ gawk texinfo libssl-dev bison flex fakeroot cmake unzip gperf autoconf device-tree-compiler libncurses5-dev pkg-config bc python-is-python3 passwd openssl openssh-server openssh-client vim file cpio rsync curl

Get the SDK by cloning from [luckfox-pico](https://github.com/LuckfoxTECH/luckfox-pico.git) repository and checkout `994243753789e1b40ef91122e8b3688aae8f01b8` (current commit this documents is working on)

    git clone https://github.com/LuckfoxTECH/luckfox-pico.git
    cd luckfox-pico
    git checkout 994243753789e1b40ef91122e8b3688aae8f01b8

Once downloaded go to the kernel source located under **luckfox-pico/sysdrv/source/kernel** and make it as a local git repository

    cd luckfox-pico/sysdrv/source/kernel
    git init
    git add .
    git commit -m "Import vendor Android kernel source"

Verify that the local repository has been created. It should show something like the following:

    luckfox-pico/sysdrv/source/kernel$ git status
    On branch master
    nothing to commit, working tree clean

    luckfox-pico/sysdrv/source/kernel$ git log
    commit ed8e6f62d3803fd3bbc5cf05c399e6130d4cff01 (HEAD -> master)
    Author: Aldwin Hermanudin <aldwin@hermanudin.com>
    Date:   Sun Oct 12 22:08:10 2025 -0700

	    Import vendor Android kernel source

### 2. Apply Kernel Patch from MorseMicro

> **Note:** For those in a hurry, you can skip step 2 to 3, and just clone my kernel repo [here](https://github.com/teapotlaboratories/lfpico-mm-linux) and checkout commit `bf1cf639801d06d195ad24884f1c5df71c8cee08`

> This process follow the steps in [Morse Micro's Linux Porting App Note 24](https://www.morsemicro.com/resources/appnotes/MM_APPNOTE-24_Linux_Porting_Guide.pdf) under the `Applying Kernel Modifications*` section.

Add MorseMicro linux kernel source as a remote to our local repository

    git remote add mmlinux https://github.com/MorseMicro/linux.git

Fetch the remote branches, tags, etc to our local repository

    git fetch mmlinux

Once done, the local repository should have the remote branches and tags but not merged yet. It should show something like the following:

    luckfox-pico/sysdrv/source/kernel$ git fetch mmlinux
    remote: Enumerating objects: 11949316, done.
    remote: Counting objects: 100% (9/9), done.
    remote: Compressing objects: 100% (9/9), done.
    remote: Total 11949316 (delta 0), reused 9 (delta 0), pack-reused 11949307 (from 1)
    Receiving objects: 100% (11949316/11949316), 3.39 GiB | 41.33 MiB/s, done.
    Resolving deltas: 100% (10022380/10022380), done.
    From https://github.com/MorseMicro/linux
     ...
     * [new branch]                mm/linux-5.10.11/1.14.x -> mmlinux/mm/linux-5.10.11/1.14.x
     * [new branch]                mm/linux-5.10.11/1.15.x -> mmlinux/mm/linux-5.10.11/1.15.x
     * [new branch]                mm/linux-5.10.11/1.16.x -> mmlinux/mm/linux-5.10.11/1.16.x
     ...
     * [new tag]                   v4.14.98                -> v4.14.98
     * [new tag]                   v4.19.66                -> v4.19.66
     * [new tag]                   v4.9.80                 -> v4.9.80
     * [new tag]                   v5.10.11                -> v5.10.11
     ...

**Note:** I omit some console output above to have a cleaner docs. The `...` is the line I removed.

Before cherry-picking the commits to our kernel source we need to know the kernel version that we currently have.  Reading the first 4 line of the Makefile should shows you that. 

    luckfox-pico/sysdrv/source/kernel$ head -n 4 Makefile
        
    # SPDX-License-Identifier: GPL-2.0
    VERSION = 5
    PATCHLEVEL = 10
    SUBLEVEL = 160

From there we know that the kernel version we have is based on 5.10.160. Luckily, MorseMicro have a kernel patches for kernel version 5.10.11 which is close-enough to our version and hopefully there will be no issue when merging.

#### Brief explanation detour
Next step is to merge the patches to our kernel. Normally, if we have a upstream linux kernel we can just do the following

    git cherry-pick v5.10.11..mmlinux/mm/linux-5.10.11/1.15.x

What this means is basically, take all commits that are in `mmlinux` repo; branch `mm/linux-5.10.11/1.15.x` but **not** in branch `v5.10.11`, and cherry-pick them onto the current branch. 

Unfortunately, since our kernel is not-upstream and is actually an Android kernel, there's few conflicting changes. Some conflicts are more complex than others, and after some testing I found that there are some patches that we can omit. 

For this effort, we will going to do 2 cherry-picks, which will cherry-picks:
 1. Commit `a6bea41f419a8d7522bd5d8b0ce6c9197c8290be` up-to  `86b291f0918df63c5e40e7795a39abe0d9823318`
 2. Commit `93b7cbf0a360fe3f7a1d6d8005eb5ac8661a77f9` up-to `f6eb6d0cedbdf7dda0cbce18dae21b47a1afdc16`

These cherry-picks basically does the same as `git cherry-pick v5.10.11..mmlinux/mm/linux-5.10.11/1.15.x` but it skips `22967c15a1fe4595eaaa32090c199fa9d6dbf3aa`. This specific commit, titled **xhci: refactor out TRBS_PER_SEGMENT define in runtime code**, causes some API interface mismatch in the kernel when merged. It seems to be just a refactor and doesn't seem to touch the 802.11ah code. So, omitting this should be fine. See commit history [here](https://github.com/MorseMicro/linux/commits/mm/linux-5.10.11/1.15.x) for a better understanding.

#### Cherry-pick commits to our kernel source
Once that explanation out of the way, run the following to do the first cherry-pick

    git cherry-pick v5.10.11..86b291f0918df63c5e40e7795a39abe0d9823318

It will start merging the commit, but at some point it will stop and complain that there's a conflict. You can manually solve the conflict, or just open the folder with Visual Code and use their Merge Editor to visually solve the conflicts. For the conflicts in `include/linux/mmc/card.h` accept both incoming and current. 

Once the conflicts resolved and committed, you can continue to the next cherry-pick

    git cherry-pick 22967c15a1fe4595eaaa32090c199fa9d6dbf3aa..f6eb6d0cedbdf7dda0cbce18dae21b47a1afdc16

Same as before, it will stop at some point and complaint that `net/mac80211/agg-tx.c` have conflicts. For this one, accept just the incoming. After solved and commit. You need to do the following to finish the cherry-pick

    git cherry-pick --continue

Congrats! You now have a patched kernel for the Luckfox Pico.

### 3. Additional Kernel Modification

In this step there will be 3 changes needed in the kernel:

 1. Add required kernel modules in config
 2. Add SPI wiring configuration under Device Tree Source (DTS)
 3. Fix breaking code when building with Luckfox SDK

#### Add required kernel modules in config

The current kernel configuration is missing some kernel module which the Morse Micro driver and user applications needs. Those are:
 - CRC7 
 - Cryptographic API: CCM
 - Cryptographic API: GCM

To enable those modules, add the following line to `arch/arm/configs/luckfox_rv1106_linux_defconfig`:

    CONFIG_CRC7=y
    CONFIG_CRYPTO_CCM=y
    CONFIG_CRYPTO_GCM=y


#### Add SPI wiring configuration under Device Tree Source (DTS)

> **Note**: The DTS here is still incorrect, but you should be able to use this for an open connection to a 802.11ah access point.

Modify file `arch/arm/boot/dts/rv1106g-luckfox-pico-pro-max.dts`, look for `&spi0` section and change the whole section to the following:

    &spi0 {
        status = "okay";
        pinctrl-0 = <&spi0m0_clk &spi0m0_mosi &spi0m0_miso &spi0m0_cs0>;
        spidev@0 {
            status = "disabled";
        };
        fbtft@0 {
            status = "disabled";
        };
        
        mm6108@0 {
            compatible = "morse,mm610x-spi";
    		/* use CS0 */
            reg = <0>;
    		/* set pin defintion */
            reset-gpios = <&gpio2 RK_PA3 GPIO_ACTIVE_HIGH>;	/* RESET */
            power-gpios = <&gpio2 RK_PA2 GPIO_ACTIVE_HIGH>,	/* WAKE */
                          <&gpio2 RK_PA0 GPIO_ACTIVE_HIGH>;	/* BUSY */
            spi-irq-gpios = <&gpio2 RK_PA1 GPIO_ACTIVE_HIGH>; /* INT */
    		/* set max SPI freq */
            spi-max-frequency = <50000000>;
    		/* enable */
            status = "okay";
        };
    };

#### Fix breaking code when building with Luckfox SDK

At this point, those changes should be good and you'll be able to compile the kernel with no issue.
Unfortunately when you try to build an image with the SDK, it will complain about a warning that it's treating as an error. The following is the warning and how you can solve it:

 - Unused variable under`net/mac80211/rx.c`
	 - The line is `struct ieee80211_mgmt *back = (struct ieee80211_mgmt *)skb->data;`
	 - **Solution**: You can comment it out or removed it
 - Unhandled enum value in switch under `net/wireless/util.c`
	 - The warning comes from the **last switch case** under the `cfg80211_change_iface()` function
	 - **Solution**: Add `NL80211_IFTYPE_ADHOC` at the end of the case. It should looks like something like the following.

Snippets of the switch case

    if (!err) {
    	dev->priv_flags &= ~IFF_DONT_BRIDGE;
    	switch (ntype) {
    	... 
    	case NL80211_IFTYPE_ADHOC: // <--- newly added case
    	case NL80211_IFTYPE_P2P_DEVICE:
    	case NL80211_IFTYPE_NAN:
    		WARN_ON(1);
    		break;
    	}
    }

### 4. Verify Kernel Changes

At this point, all the necessary changes should be there. We can verify it by compiling the kernel and building the image using the SDK.  

#### Setup Toolchain for Cross-compile

Before compiling the kernel, we need to setup our environment to have the correct toolchain for cross-compilation to RV1106 Arch. The toolchain is available under `luckfox-pico/tools/linux/toolchain/arm-rockchip830-linux-uclibcgnueabihf/bin` we just need to add this to our $PATH

    export PATH=/<PATH_TO_SDK>/luckfox-pico/tools/linux/toolchain/arm-rockchip830-linux-uclibcgnueabihf/bin:$PATH

#### Compile the Kernel

Go to `luckfox-pico/sysdrv/source/kernel` and run the following

    make  ARCH=arm CROSS_COMPILE=arm-rockchip830-linux-uclibcgnueabihf- clean
    make  ARCH=arm CROSS_COMPILE=arm-rockchip830-linux-uclibcgnueabihf- luckfox_rv1106_linux_defconfig
    make  ARCH=arm CROSS_COMPILE=arm-rockchip830-linux-uclibcgnueabihf- zImage modules dtbs

The last command will take a long time, and you can add `-j <NUMBER_OF_CPU>`  to enable parallisation.
If successful, the command should be done without showing any error.

#### Building an Image with the SDK

We can finally create an image with the SDK. Go to the root of the SDK and run `.build.sh` . When asked, select `Pico Pro`, `SD Card` and `Buildroot`. This docs assume we use SD Card but selecting `SPI_NAND`, should be okay. The process will take sometime compiling and download packages for the buildroot. At the end, it should show something like the following with the output images located under `luckfox-pico/output/image` 

    luckfox-pico$ ./build.sh
    You're building on Linux
      Lunch menu...pick the Luckfox Pico hardware version:
      选择 Luckfox Pico 硬件版本:
                    [0] RV1103_Luckfox_Pico
                    [1] RV1103_Luckfox_Pico_Mini
                    [2] RV1103_Luckfox_Pico_Plus
                    [3] RV1103_Luckfox_Pico_WebBee
                    [4] RV1106_Luckfox_Pico_Pro_Max
                    [5] RV1106_Luckfox_Pico_Ultra
                    [6] RV1106_Luckfox_Pico_Ultra_W
                    [7] RV1106_Luckfox_Pico_Pi
                    [8] RV1106_Luckfox_Pico_Pi_W
                    [9] RV1106_Luckfox_Pico_86Panel
                    [10] RV1106_Luckfox_Pico_86Panel_W
                    [11] RV1106_Luckfox_Pico_Zero
                    [12] custom
    Which would you like? [0~12][default:0]: 4
      Lunch menu...pick the boot medium:
      选择启动媒介:
                    [0] SD_CARD
                    [1] SPI_NAND
    Which would you like? [0~1][default:0]: 0
      Lunch menu...pick the system version:
      选择系统版本:
                    [0] Buildroot
    Which would you like? [0][default:0]: 0
    ...
    ...
    ...
    luckfox-pico$ $ ls output/image/
    boot.img      env.img      oem.img     sd_update.txt    uboot.img   userdata.img
    download.bin  idblock.img  rootfs.img  tftp_update.txt  update.img
    
At this point, you've successfully build an Image with the kernel changes. You can try the build by flashing to the board by following the guide [here](https://wiki.luckfox.com/Luckfox-Pico-Pro-Max/Flash-image)

### 5. Compiling Morse Micro Driver

> This process follow the steps in [Morse Micro's Linux Porting App Note 24](https://www.morsemicro.com/resources/appnotes/MM_APPNOTE-24_Linux_Porting_Guide.pdf) under the `Compiling the Driver` section.

#### Fetch the driver and prepare the driver

Pull the Morse Micro driver from their github and checkout tag `1.15.3`

    git clone https://github.com/MorseMicro/morse_driver.git
    cd morse_driver
    git checkout 1.15.3
    git submodule update --init --recursive

For some reason, when compiling the driver for a Android Linux kernel the `make` build can't find `mmrc/mmrc_osal.h`. To fix this, simply copy that file to `mmrc-submodule/src/core/`

    cp mmrc/mmrc_osal.h mmrc-submodule/src/core/

#### Compile the driver

Before we start, you might need to re-compile the kernel since sometimes building the SDK will clean the kernel build. Go to `luckfox-pico/sysdrv/source/kernel` and run the following

    make ARCH=arm CROSS_COMPILE=arm-rockchip830-linux-uclibcgnueabihf- clean
    make ARCH=arm CROSS_COMPILE=arm-rockchip830-linux-uclibcgnueabihf- luckfox_rv1106_linux_defconfig
    make ARCH=arm CROSS_COMPILE=arm-rockchip830-linux-uclibcgnueabihf- zImage modules dtbs

> **Note**: Don't forget to add arm-rockchip830-linux-uclibcgnueabihf toolchain to $PATH

At this point, you should be able to compile the driver. Don't forget to set SPI as the communication protocol when compiling

    make clean
    make ARCH=arm CROSS_COMPILE=arm-rockchip830-linux-uclibcgnueabihf- KERNEL_SRC=<PATH_TO_SDK>/luckfox-pico/sysdrv/source/kernel CONFIG_WLAN_VENDOR_MORSE=m CONFIG_MORSE_USER_ACCESS=y CONFIG_MORSE_VENDOR_COMMAND=y CONFIG_MORSE_SPI=y

Once done, you should have the following files:
 - dot11ah/dot11ah.ko
 - morse.ko

Save this file somewhere safe, we will need that later.

### 6. Get Firmware Binaries

> This process follow the steps in [Morse Micro's Linux Porting App Note 24](https://www.morsemicro.com/resources/appnotes/MM_APPNOTE-24_Linux_Porting_Guide.pdf) under the `Firmware Binaries` section.

There's 2 binary files you need to operate the module:
- Chip Firmware
- BCF file for the module

Clone the repo from Morse Micro and copy the binary somewhere safe

    git clone git@github.com:MorseMicro/morse-firmware.git
    cd morse-firmware
    git checkout 1.15

    # Get the chip firmware
    cp firmware/mm6108.bin </PATH/TO/TEMPORARY/STORAGE>

    # Get the BCF file for Seeed Studio Wio-WM6180
    cp bcf/quectel/bcf_fgh100mhaamd.bin </PATH/TO/TEMPORARY/STORAGE/>

Store the file some where for later use.

### 7. Compiling the User-space Application

> This process follow the steps in [Morse Micro's Linux Porting App Note 24](https://www.morsemicro.com/resources/appnotes/MM_APPNOTE-24_Linux_Porting_Guide.pdf) under the `User Space Software` section.

To actually connect to a access points, create hotspot or create/join mesh you'll need the following 3 application.

 - **wpa_supplicant**: user space wireless client, including 802.11s mesh points
 - **hostapd**: user space daemon for access points 
 - **morse_cli**: Morse Micro’s user space control utility. It is required that this is installed on the target system for the correct function of hostapd and wpa_supplicant provided by Morse Micro.

#### Compiling dependecies for wpa_supplicant, hostapd, and morse_cli

wpa_supplicant and hostapd depedens on some library, those are:
 - **openssl** (tested with 3.5.0)
 - **libnl-3** (tested with 3.11.0), including libnl-route-3 and libnl-genl-3
 - **libusb** (tested with 1.0.28)

Create a directory somewhere to compile the **openssl**

    mkdir libopenssl
    cd libopenssl

Download and compile the openssl

    wget -qO- https://www.openssl.org/source/openssl-3.5.0.tar.gz | tar xz && \
    cd openssl-3.5.0 && \
    export TOOLCHAIN=arm-rockchip830-linux-uclibcgnueabihf && \
    export CC=$TOOLCHAIN-gcc AR=$TOOLCHAIN-ar RANLIB=$TOOLCHAIN-ranlib LD=$TOOLCHAIN-ld \
          NM=$TOOLCHAIN-nm STRIP=$TOOLCHAIN-strip AS=$TOOLCHAIN-as && \
    ./Configure linux-armv4 no-shared no-asm --prefix="$PWD/openssl-arm" && \
    make -j$(nproc) && make install

Once done, you should have the compiled openssl library under `libopenssl/openssl-3.5.0/openssl-arm`

Next is the `libnl`. Create a directory somewhere to compile the **libnl**

    mkdir libnl
    cd libnl

Download and compile the libnl

    wget -q https://github.com/thom311/libnl/releases/download/libnl3_11_0/libnl-3.11.0.tar.gz && \
    tar xzf libnl-3.11.0.tar.gz && cd libnl-3.11.0 && \
    CC=arm-rockchip830-linux-uclibcgnueabihf-gcc \
    CXX=arm-rockchip830-linux-uclibcgnueabihf-g++ \
    AR=arm-rockchip830-linux-uclibcgnueabihf-ar \
    AS=arm-rockchip830-linux-uclibcgnueabihf-as \
    LD=arm-rockchip830-linux-uclibcgnueabihf-ld \
    RANLIB=arm-rockchip830-linux-uclibcgnueabihf-ranlib \
    ./configure --host=arm-rockchip830-linux-uclibcgnueabihf --prefix="$PWD/libnl-arm" --disable-shared --enable-static && \
    make -j$(nproc) && make install

Once done, you should have the compiled openssl library under `libnl/libnl-3.11.0/libnl-arm`

Next is the `libusb`. Create a directory somewhere to compile the **libusb**

    mkdir libusb
    cd libusb

Download and compile the libnl.

    wget -qO- https://github.com/libusb/libusb/releases/download/v1.0.28/libusb-1.0.28.tar.bz2 | tar xj && \
    cd libusb-1.0.28 && \
    CC=arm-rockchip830-linux-uclibcgnueabihf-gcc \
    AR=arm-rockchip830-linux-uclibcgnueabihf-ar \
    RANLIB=arm-rockchip830-linux-uclibcgnueabihf-ranlib \
    LD=arm-rockchip830-linux-uclibcgnueabihf-ld \
    ./configure --host=arm-rockchip830-linux-uclibcgnueabihf \
	    --prefix="$PWD/libusb-arm" \
	    --disable-shared --enable-static --disable-udev && \
    make -j$(nproc) && make install

Once done, you should have the compiled libusb library under `libusb/libusb-1.0.28/libusb-arm`

#### Compiling wpa_supplicant and hostapd

Clone the repository and checkout the appropriate branch using git: 

    git clone https://github.com/MorseMicro/hostap.git 
    cd hostap 
    git checkout 1.15.3

Copy the default configuration for both application

    cp wpa_supplicant/defconfig wpa_supplicant/.config 
    cp hostapd/defconfig hostapd/.config

Compile the `wpa_supplicant` . Change the `LIBNL` and `LIBOPENSSL` to the path of the compiled library from the previous step:

    LIBNL=/<ABSOLUTE_PATH_TO>/libnl/libnl-3.11.0/libnl-arm \
    LIBOPENSSL=/<ABSOLUTE_PATH_TO>/libopenssl/openssl-3.5.0/openssl-arm \
    CFLAGS="-Wno-error=sign-compare -Wno-error=deprecated-declarations -I ${LIBNL}/include/libnl3 -I ${LIBOPENSSL}/include" \
    LDFLAGS="-L ${LIBNL}/lib/ -L ${LIBOPENSSL}/lib/" \
    CC=arm-rockchip830-linux-uclibcgnueabihf-gcc \
    CXX=arm-rockchip830-linux-uclibcgnueabihf-g++ \
    AR=arm-rockchip830-linux-uclibcgnueabihf-ar \
    AS=arm-rockchip830-linux-uclibcgnueabihf-as \
    LD=arm-rockchip830-linux-uclibcgnueabihf-ld \
    RANLIB=arm-rockchip830-linux-uclibcgnueabihf-ranlib \
    make MORSE_VERSION=rel_1_15_3_2025_Apr_16 -C wpa_supplicant/

Once done, you should see the following binary under `hostap/wpa_supplicant`:
 - wpa_cli_s1g
 - wpa_passphrase_s1g
 - wpa_supplicant_s1g

Compile the `hostapd` . Change the `LIBNL` and `LIBOPENSSL` to the path of the compiled library from the previous step:

    LIBNL=/<ABSOLUTE_PATH_TO>/libnl/libnl-3.11.0/libnl-arm \
    LIBOPENSSL=/<ABSOLUTE_PATH_TO>/libopenssl/openssl-3.5.0/openssl-arm \
    CFLAGS="-Wno-error=sign-compare -Wno-error=deprecated-declarations -I ${LIBNL}/include/libnl3 -I ${LIBOPENSSL}/include" \
    LDFLAGS="-L ${LIBNL}/lib/ -L ${LIBOPENSSL}/lib/" \
    CC=arm-rockchip830-linux-uclibcgnueabihf-gcc \
    CXX=arm-rockchip830-linux-uclibcgnueabihf-g++ \
    AR=arm-rockchip830-linux-uclibcgnueabihf-ar \
    AS=arm-rockchip830-linux-uclibcgnueabihf-as \
    LD=arm-rockchip830-linux-uclibcgnueabihf-ld \
    RANLIB=arm-rockchip830-linux-uclibcgnueabihf-ranlib \
    make MORSE_VERSION=rel_1_15_3_2025_Apr_16 -C hostapd/

Once done, you should see the following binary under `hostap/hostapd`:
 - hostapd_cli_s1g
 - hostapd_s1g

#### Compiling morse_cli

Clone the repository and checkout the appropriate branch using git: 

    git clone https://github.com/MorseMicro/morse_cli.git
    cd morse_cli
    git checkout 1.15.3

Compile the `morse_cli` . Change the `LIBNL` and `LIBUSB` to the path of the compiled library from the previous step:

    LIBUSB=/<ABSOLUTE_PATH_TO>/libusb/libusb-1.0.28/libusb-arm \
    LIBNL=/<ABSOLUTE_PATH_TO>/libnl/libnl-3.11.0/libnl-arm \
    PKG_CONFIG_PATH="${LIBUSB}/lib/pkgconfig:$PKG_CONFIG_PATH" \
    CFLAGS="-I ${LIBNL}/include/libnl3 -I ${LIBUSB}/include/libusb-1.0" \
    LDFLAGS="-L ${LIBNL}/lib/ -L ${LIBUSB}/lib/" \
    CC=arm-rockchip830-linux-uclibcgnueabihf-gcc \
    CXX=arm-rockchip830-linux-uclibcgnueabihf-g++ \
    AR=arm-rockchip830-linux-uclibcgnueabihf-ar \
    AS=arm-rockchip830-linux-uclibcgnueabihf-as \
    LD=arm-rockchip830-linux-uclibcgnueabihf-ld \
    RANLIB=arm-rockchip830-linux-uclibcgnueabihf-ranlib \
    make CONFIG_MORSE_TRANS_NL80211=1

Once done, you should see the following binary under `morse_cli`:
 - morse_cli

### 8. Preparing rootfs for Pico Pro

At this point, all the kernel changes and binary are ready and compiled. Next is to deploy the compiled binaries to the image when the SDK build it. 

First step is to create the overlay directory where the SDK source these binaries and copies it to the final rootfs. In our case, the rootfs overlay is called `overlay-luckfox-unyil`

    cd luckfox-pico/project/cfg/BoardConfig_IPC/overlay
    mkdir overlay-luckfox-unyil
    
Next is to get the linux kernel modules to the overlay directory

    cd luckfox-pico/sysdrv/source/kernel
    make ARCH=arm CROSS_COMPILE=arm-rockchip830-linux-uclibcgnueabihf- modules_install INSTALL_MOD_PATH="</ABSOLUTE_PATH_TO/ROOTFS/OVERLAY>"

Once done, you should see several linux kernel under `luckfox-pico/project/cfg/BoardConfig_IPC/overlay/overlay-luckfox-unyil/lib/modules/5.10.160/kernel`

Next is to copy the compile binaries from previous steps. The following are the files we need and where to copy it:

From **Step 5: Compiling Morse Micro Drive**
 1. dot11ah/dot11ah.ko 
 2. morse.ko

Create the directory and copy it to `overlay-luckfox-unyil/lib/modules/5.10.160/kernel/morse`

From **Step 6: Get Firmware Binaries**
 1. mm6108.bin
 2. bcf_fgh100mhaamd.bin

Create the directory and copy it to `overlay-luckfox-unyil/lib/firmware`
> **Note**: Because this is an Android Kernel the firmware path changes from **/lib/firmware/morse** to **/lib/firmware**

From **Step 7: Compiling the User-space Application**
 1. wpa_cli_s1g
 2. wpa_passphrase_s1g
 3. wpa_supplicant_s1g
 4. hostapd_cli_s1g
 5. hostapd_s1g
 6. morse_cli

Create the directory and copy it to `ove	rlay-luckfox-unyil/usr/bin`

Once done, you should have something like the following

    luckfox-pico/project/cfg/BoardConfig_IPC/overlay/overlay-luckfox-unyil
    ├── lib
    │   ├── firmware
    │   │   ├── bcf_fgh100mhaamd.bin
    │   │   └── mm6108.bin
    │   └── modules
    │       └── 5.10.160
    │           ├── kernel
    │           │   ├── crypto
    │           │   │   ├── aes_generic.ko
    │           │   │   ├── cmac.ko
    │           │   │   └── sha256_generic.ko
    │           │   ├── drivers
    │           │   │   ├── media
    │           │   │   ├── phy
    │           │   │   ├── rknpu
    │           │   │   ├── staging
    │           │   │   └── video
    │           │   ├── lib
    │           │   │   └── crypto
    │           │   ├── morse
    │           │   │   ├── dot11ah.ko
    │           │   │   └── morse.ko
    │           │   └── net
    │           │       ├── ipv6
    │           │       ├── mac80211
    │           │       └── wireless
    │           ├── ...
    └── usr
        └── bin
            ├── hostapd_cli_s1g
            ├── hostapd_s1g
            ├── morse_cli
            ├── wpa_cli_s1g
            ├── wpa_passphrase_s1g
            └── wpa_supplicant_s1g

Finally, we need to tell the SDK to use the overlay.  Since we're using SD Card, modify the following file `luckfox-pico/project/cfg/BoardConfig_IPC/BoardConfig-SD_CARD-Buildroot-RV1106_Luckfox_Pico_Pro_Max-IPC.mk`

Go to the last line and find the line as follow

    # declare overlay directory
    export RK_POST_OVERLAY="overlay-luckfox-config overlay-luckfox-buildroot-init overlay-luckfox-buildroot-shadow"

Add our `overlay-luckfox-unyil` overlay to that line and save the file

    export RK_POST_OVERLAY="overlay-luckfox-unyil overlay-luckfox-config overlay-luckfox-buildroot-init overlay-luckfox-buildroot-shadow"

### 9. Building and Flashing to the Device

We now have all the necessary file in our SDK. Build an image and flash it to the device by following the official guide [here](https://wiki.luckfox.com/Luckfox-Pico-Pro-Max/Flash-image).

Build the image

    luckfox-pico$ ./build.sh
    ...
    ...
    ...
    Generating new image, please wait...
    Writing head info...
    Writing boot file...
    Writing firmware...
    Generating MD5 data...
    MD5 data generated successfully!
    New image generated successfully!
    [mk-update_pack.sh:info] Making -RK1106 update.img OK.
    [build.sh:info] Running build_updateimg succeeded.
    [build.sh:info] Running build_firmware succeeded.
    [build.sh:info] Running build_all succeeded.
    'uboot.debug.tar.bz2' -> 'luckfox-pico/IMAGE/IPC_SD_CARD_BUILDROOT_RV1106_LUCKFOX_PICO_PRO_MAX_20251013.2122_RELEASE_TEST/DEBUG_FILES/uboot/uboot.debug.tar.bz2'
    save to luckfox-pico/IMAGE/IPC_SD_CARD_BUILDROOT_RV1106_LUCKFOX_PICO_PRO_MAX_20251013.2122_RELEASE_TEST
    [build.sh:info] Running build_save succeeded.
    [build.sh:info] Running build_allsave succeeded.
        
Flash by following the guide [here](https://wiki.luckfox.com/Luckfox-Pico-Pro-Max/Flash-image).

### 10. Test the Driver

Login to the board with any method SSH over Ethernet, ADB, or Serial.
Enable all the modules up-to `dot11ah`

    insmod /lib/modules/5.10.160/kernel/lib/crypto/libarc4.ko \
    && insmod /lib/modules/5.10.160/kernel/net/wireless/cfg80211.ko \
    && insmod /lib/modules/5.10.160/kernel/net/mac80211/mac80211.ko \
    && insmod /lib/modules/5.10.160/kernel/morse/dot11ah.ko

Manually toggle Reset Pin and enable Morse driver. For testing, we set the SPI speed to 10MHz.

    (echo 67 > /sys/class/gpio/export \
    ; echo "out" > /sys/class/gpio/gpio67/direction; echo 0 > /sys/class/gpio/gpio67/value \
    ; sleep 0.1 \
    ; echo 1 > /sys/class/gpio/gpio67/value \
    ; sleep 1 \
    ; insmod /lib/modules/5.10.160/kernel/morse/morse.ko bcf=bcf_fgh100mhaamd.bin spi_clock_speed=10000000 country=US)

Once done, do a `dmesg` and it should show something like the following

    [   44.130719] Morse Micro Dot11ah driver registration. Version 0-rel_1_15_3_2025_Apr_16
    [  101.726819] morse micro driver registration. Version 0-rel_1_15_3_2025_Apr_16
    [  101.727415] morse_spi spi0.0: morse_of_probe: Reading gpio pins configuration from device tree
    [  101.727613] uaccess char driver major number is 242
    [  101.728980] morse_io: Device node '/dev/morse_io' created successfully
    [  101.753689] morse_spi spi0.0: Loaded firmware from mm6108.bin, size 444304, crc32 0x1c6a0f92
    [  101.754434] morse_spi spi0.0: Loaded BCF from bcf_fgh100mhaamd.bin, size 1251, crc32 0x941b2a82
    [  102.722633] morse_spi spi0.0: Driver loaded with kernel module parameters
    [  102.722664] morse_spi spi0.0:     slow_clock_mode                         : 0
    [  102.722676] morse_spi spi0.0:     enable_1mhz_probes                      : Y
    [  102.722684] morse_spi spi0.0:     enable_sched_scan                       : Y
    [  102.722692] morse_spi spi0.0:     enable_hw_scan                          : Y
    [  102.722701] morse_spi spi0.0:     enable_pv1                              : N
    [  102.722711] morse_spi spi0.0:     enable_page_slicing                     : N
    [  102.722719] morse_spi spi0.0:     log_modparams_on_boot                   : Y
    [  102.722728] morse_spi spi0.0:     enable_mcast_rate_control               : N
    [  102.722737] morse_spi spi0.0:     enable_mcast_whitelist                  : Y
    [  102.722745] morse_spi spi0.0:     ocs_type                                : 1
    [  102.722754] morse_spi spi0.0:     enable_wiphy                            : 0
    [  102.722762] morse_spi spi0.0:     enable_auto_mpsw                        : Y
    [  102.722770] morse_spi spi0.0:     duty_cycle_probe_retry_threshold        : 2500
    [  102.722780] morse_spi spi0.0:     duty_cycle_mode                         : 0
    [  102.722790] morse_spi spi0.0:     enable_auto_duty_cycle                  : Y
    [  102.722799] morse_spi spi0.0:     dhcpc_lease_update_script               : /morse/scripts/dhcpc_update.sh
    [  102.722809] morse_spi spi0.0:     enable_ibss_probe_filtering             : Y
    [  102.722818] morse_spi spi0.0:     enable_dhcpc_offload                    : N
    [  102.722827] morse_spi spi0.0:     enable_arp_offload                      : N
    [  102.722835] morse_spi spi0.0:     enable_bcn_change_seq_monitor           : 0
    [  102.722844] morse_spi spi0.0:     enable_cac                              : 0
    [  102.722852] morse_spi spi0.0:     max_mc_frames                           : 10
    [  102.722861] morse_spi spi0.0:     tx_max_power_mbm                        : 2200
    [  102.722870] morse_spi spi0.0:     enable_twt                              : Y
    [  102.722879] morse_spi spi0.0:     enable_mac80211_connection_monitor      : N
    [  102.722887] morse_spi spi0.0:     enable_airtime_fairness                 : N
    [  102.722895] morse_spi spi0.0:     enable_raw                              : Y
    [  102.722905] morse_spi spi0.0:     max_aggregation_count                   : 0
    [  102.722913] morse_spi spi0.0:     max_rate_tries                          : 1
    [  102.722921] morse_spi spi0.0:     max_rates                               : 4
    [  102.722931] morse_spi spi0.0:     enable_watchdog_reset                   : N
    [  102.722939] morse_spi spi0.0:     watchdog_interval_secs                  : 30
    [  102.722948] morse_spi spi0.0:     enable_watchdog                         : Y
    [  102.722957] morse_spi spi0.0:     country                                 : US
    [  102.722966] morse_spi spi0.0:     enable_cts_to_self                      : N
    [  102.722974] morse_spi spi0.0:     enable_rts_8mhz                         : N
    [  102.722983] morse_spi spi0.0:     enable_trav_pilot                       : Y
    [  102.722991] morse_spi spi0.0:     enable_sgi_rc                           : Y
    [  102.723000] morse_spi spi0.0:     enable_mbssid_ie                        : N
    [  102.723008] morse_spi spi0.0:     virtual_sta_max                         : 0
    [  102.723016] morse_spi spi0.0:     thin_lmac                               : 0
    [  102.723025] morse_spi spi0.0:     enable_dynamic_ps_offload               : Y
    [  102.723034] morse_spi spi0.0:     enable_ps                               : 2
    [  102.723042] morse_spi spi0.0:     enable_subbands                         : 2
    [  102.723050] morse_spi spi0.0:     enable_survey                           : Y
    [  102.723058] morse_spi spi0.0:     mcs10_mode                              : 0
    [  102.723069] morse_spi spi0.0:     mcs_mask                                : 1023
    [  102.723077] morse_spi spi0.0:     no_hwcrypt                              : 0
    [  102.723085] morse_spi spi0.0:     enable_ext_xtal_init                    : N
    [  102.723094] morse_spi spi0.0:     enable_otp_check                        : 1
    [  102.723103] morse_spi spi0.0:     bcf                                     : bcf_fgh100mhaamd.bin
    [  102.723112] morse_spi spi0.0:     serial                                  : default
    [  102.723120] morse_spi spi0.0:     debug_mask                              : 8
    [  102.723129] morse_spi spi0.0:     tx_status_lifetime_ms                   : 15000
    [  102.723139] morse_spi spi0.0:     tx_queued_lifetime_ms                   : 1000
    [  102.723147] morse_spi spi0.0:     max_txq_len                             : 32
    [  102.723156] morse_spi spi0.0:     default_cmd_timeout_ms                  : 600
    [  102.723165] morse_spi spi0.0:     hw_reload_after_stop                    : 5
    [  102.723174] morse_spi spi0.0:     enable_short_bcn_as_dtim_override       : -1
    [  102.723183] morse_spi spi0.0:     fw_bin_file                             :
    [  102.723192] morse_spi spi0.0:     sdio_reset_time                         : 400
    [  102.723201] morse_spi spi0.0:     macaddr_suffix                          : 00:00:00
    [  102.723210] morse_spi spi0.0:     macaddr_octet                           : 255
    [  102.723219] morse_spi spi0.0:     max_total_vendor_ie_bytes               : 514
    [  102.723228] morse_spi spi0.0:     coredump_include                        : 1
    [  102.723237] morse_spi spi0.0:     coredump_method                         : 1
    [  102.723246] morse_spi spi0.0:     enable_coredump                         : Y
    [  102.723255] morse_spi spi0.0:     spi_use_edge_irq                        : N
    [  102.723264] morse_spi spi0.0:     spi_clock_speed                         : 10000000
    [  102.723274] morse_spi spi0.0:     enable_mm_vendor_ie                     : Y
    [  102.723283] morse_spi spi0.0:     fixed_guard                             : 0
    [  102.723292] morse_spi spi0.0:     fixed_ss                                : 1
    [  102.723302] morse_spi spi0.0:     fixed_bw                                : 2
    [  102.723311] morse_spi spi0.0:     fixed_mcs                               : 4
    [  102.723320] morse_spi spi0.0:     enable_fixed_rate                       : N

Running `ip address` should show you a new `wlan0` interface

    [root@luckfox ]# ip a
    1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue qlen 1000
        link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
        inet 127.0.0.1/8 scope host lo
           valid_lft forever preferred_lft forever
        inet6 ::1/128 scope host
           valid_lft forever preferred_lft forever
    2: eth0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc mq qlen 1000
        link/ether 26:57:9e:5b:c7:86 brd ff:ff:ff:ff:ff:ff
    3: usb0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast qlen 1000
        link/ether 5a:74:6f:1e:c8:c4 brd ff:ff:ff:ff:ff:ff
        inet 172.32.0.93/16 brd 172.32.255.255 scope global usb0
           valid_lft forever preferred_lft forever
        inet6 fe80::5874:6fff:fe1e:c8c4/64 scope link
           valid_lft forever preferred_lft forever
    4: wlan0: <BROADCAST,MULTICAST> mtu 1500 qdisc noop qlen 1000
        link/ether 68:24:99:44:6b:80 brd ff:ff:ff:ff:ff:ff

Congrats! You now have successfully integrate the module to your Pico Pro.

### 11. Connecting to a 802.11ah Access Point

Here we assume that we have a simple open 802.11ah Access Point without any password with SSID `MorseMicro` and no DHCP server.

First we need to set an IP address to our `wlan0` interface

    ip addr add 192.168.1.10/24 dev wlan0
    ip link set wlan0 up

Create a file, for example, `connect_open.conf` and add the following line:

    ctrl_interface=/var/run/wpa_supplicant_s1g
    #update_config=1
    network={
	    ssid="MorseMicro"
	    key_mgmt=NONE
	    ieee80211w=0
	    priority=1
    }

Run `wpa_supplicant_s1g` with nohup so it'll run in the background

    nohup wpa_supplicant_s1g -D nl80211 -i wlan0 -c connect_open.conf &

And assuming the access point IP is `192.168.1.1` you can ping it, as show below

    [root@luckfox ~]# ping 192.168.1.1 -c 7
    PING 192.168.1.1 (192.168.1.1): 56 data bytes
    64 bytes from 192.168.1.1: seq=0 ttl=64 time=13.784 ms
    64 bytes from 192.168.1.1: seq=1 ttl=64 time=13.667 ms
    64 bytes from 192.168.1.1: seq=2 ttl=64 time=13.753 ms
    64 bytes from 192.168.1.1: seq=3 ttl=64 time=20.206 ms
    64 bytes from 192.168.1.1: seq=4 ttl=64 time=13.996 ms
    64 bytes from 192.168.1.1: seq=5 ttl=64 time=13.685 ms
    64 bytes from 192.168.1.1: seq=6 ttl=64 time=13.593 ms
    
    --- 192.168.1.1 ping statistics ---
    7 packets transmitted, 7 packets received, 0% packet loss
    round-trip min/avg/max = 13.593/14.669/20.206 ms

and if the server has `iperf3` running, you can test `iperf3` as well

    [root@luckfox ~]# iperf3 -c 192.168.1.1
    Connecting to host 192.168.1.1, port 5201
    [  5] local 192.168.1.10 port 50508 connected to 192.168.1.1 port 5201
    [ ID] Interval           Transfer     Bitrate         Retr  Cwnd
    [  5]   0.00-1.00   sec  1.37 MBytes  11.5 Mbits/sec    0    105 KBytes
    [  5]   1.00-2.00   sec  1.12 MBytes  9.38 Mbits/sec    0    164 KBytes
    [  5]   2.00-3.00   sec  1.30 MBytes  10.9 Mbits/sec    0    222 KBytes
    [  5]   3.00-4.00   sec  1.07 MBytes  8.97 Mbits/sec    0    281 KBytes
    [  5]   4.00-5.00   sec  1.27 MBytes  10.7 Mbits/sec    0    342 KBytes
    [  5]   5.00-6.00   sec  1.07 MBytes  8.99 Mbits/sec    0    386 KBytes
    [  5]   6.00-7.00   sec  1.12 MBytes  9.36 Mbits/sec    0    428 KBytes
    [  5]   7.00-8.00   sec  1.30 MBytes  10.9 Mbits/sec    0    454 KBytes
    [  5]   8.00-9.00   sec  1.12 MBytes  9.38 Mbits/sec    0    454 KBytes
    [  5]   9.00-10.00  sec  1.12 MBytes  9.38 Mbits/sec    0    454 KBytes
    - - - - - - - - - - - - - - - - - - - - - - - - -
    [ ID] Interval           Transfer     Bitrate         Retr
    [  5]   0.00-10.00  sec  11.9 MBytes  9.95 Mbits/sec    0             sender
    [  5]   0.00-10.23  sec  11.8 MBytes  9.68 Mbits/sec                  receiver


Interestingly, ping from the access point to the Pico Pro has a very high latency and only works when Pico Pro is pinging (perhaps the interrupt pin is also incorrect?)

    ping 192.168.1.10 -c 7
    PING 192.168.1.10 (192.168.1.10) 56(84) bytes of data.
    64 bytes from 192.168.1.10: icmp_seq=1 ttl=64 time=268 ms
    64 bytes from 192.168.1.10: icmp_seq=2 ttl=64 time=267 ms
    64 bytes from 192.168.1.10: icmp_seq=3 ttl=64 time=266 ms
    64 bytes from 192.168.1.10: icmp_seq=4 ttl=64 time=267 ms
    64 bytes from 192.168.1.10: icmp_seq=5 ttl=64 time=267 ms
    64 bytes from 192.168.1.10: icmp_seq=6 ttl=64 time=267 ms
    64 bytes from 192.168.1.10: icmp_seq=7 ttl=64 time=268 ms
    
    --- 192.168.1.10 ping statistics ---
    7 packets transmitted, 7 received, 0% packet loss, time 6002ms
    rtt min/avg/max/mdev = 266.182/267.290/268.091/0.551 ms
