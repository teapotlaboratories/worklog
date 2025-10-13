

# Integrating the Wio-WM6180 Wi-Fi HaLow Module with Luckfox Pico Pro

This guide documents the process of integrating the **Seeed Studio Wio-WM6180 Wi-Fi HaLow for XIAO** module based on the [Morse Micro MM6108](https://www.morsemicro.com/wp-content/uploads/2023/02/Morse-Micro_MM6108_Product-Brief_v03.pdf) chipset with a [Luckfox Pico Pro](https://www.luckfox.com/EN-Luckfox-Pico-Pro). The guide follow closely with the official Morse Micro App Note 24: Linux Porting Guide available [here](https://www.morsemicro.com/resources/appnotes/MM_APPNOTE-24_Linux_Porting_Guide.pdf)

![Luckfox Pico Pro with Seeed Studio Wio-WM6180 Wi-Fi HaLow for XIAO](https://raw.githubusercontent.com/teapotlaboratories/worklog/refs/heads/main/resources/pico-pro_with_wio-wm6180.jpg)

## Hardware Used

- Luckfox Pico Pro (RV1106G2 with 128MB RAM)
	- 32GB SD Card
- Seeed Studio Wio-WM6180 Wi-Fi HaLow for XIAO
	- IPEX to SMA
	- 915MHz SMA Antenna
- Dupont-style jumper ribbon cables. 5cm or as short as possible
- USB-C Cable

## Objective

This document focuses primarily on the **software integration** required to interface the Wio-WM6180 module with the Luckfox Pico Pro. After following this log, the Pico Pro should be able to connect to a 802.11ah access point

The **hardware connection** described here is a **simple prototype setup** intended for testing and demonstration purposes only.  For a production design, a **custom PCB or robust connector solution** should be used to ensure reliability and performance.

## Known Issues

- DTS is still incorrect. Some of the pin can't be controlled by the morse driver
- Cannot join secured access point. Authentication issues that might be caused by wrong DTS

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


At this point, we can now follow the MorseMicro guide under **Applying Kernel Modifications** section.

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
    
At this point, you've been successfully build an Image with the kernel changes. You can flash it to the board by following the guide [here](https://wiki.luckfox.com/Luckfox-Pico-Pro-Max/Flash-image)