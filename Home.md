## Building the kernel

First install the GCW Zero toolchain, which you can find on the [development page](http://www.gcw-zero.com/develop) of the GCW Zero web site, including installation instructions and add the toolchain to your `$PATH`.

Then issue the following commands:

    git clone git://github.com/gcwnow/linux.git
    cd linux
    make ARCH=mips gcw0_defconfig
    make ARCH=mips vmlinuz.bin -j4

Use a different `-j<N>` depending on the system you're building on; something near the number of cores you have is typically good.

## Installing the kernel

First make OpenDingux mount the system partition by creating an empty configuration file named `mount_system`:

    touch /etc/local/mount_system

Now reboot and the system partition will be mounted at `/media/system`.

You can copy the kernel to the internal SD card of the Zero using FTP, SFTP or SCP. I recommend SCP since it is just one line on the command prompt. It does require setting up SSH keypair authentication though.

    scp vmlinuz.bin 10.1.1.2:/media/system

Reboot the Zero to activate the new kernel. Don't use the reset button: part of the kernel may not have been flushed from the write cache yet.

## Recovering from a non-working kernel

When you start hacking the kernel, it's almost inevitable that at some point you install a non-working kernel. Here is how you can replace the kernel image if your Zero doesn't boot anymore.

Build the ingenic-boot tool:

    git clone git://github.com/gcwnow/ingenic-boot.git
    cd ingenic-boot
    make

If you want to run ingenic-boot as a non-root user, set up a udev rule as explained in the README. The next time you plug the device in while it is in USB boot mode, your normal user account should have permission to access it.

Create a kernel partition:

    git clone git://github.com/gcwnow/imager.git
    cd imager
    cp <working kernel image> vmlinuz.bin
    ./create_system_image.sh

Finally, put your device in USB boot mode by holding SELECT on power-up or reset and run the tool:

    cd ingenic-boot
    ./ingenic-boot --system=../imager/images/system.bin

After the new kernel partition is written, the Zero will boot and load the kernel that was just written.

TODO: We discussed adding a recovery mode in the boot loader (UBIBoot), there a differently named kernel is loaded if a certain button is pressed, but I forgot whether that was ever implemented and if so, what the name and button were.