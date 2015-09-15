# Xenomai setup (2.6.4) on Ubuntu 14.04

> Notes: Nvidia Drivers are NOT supported (creates a lot of interruptions that breaks the real-time). Please consider removing the dedicated graphic card and use the integrated graphics (Intel HD graphics).

Download the latest stable.
```bash
wget http://xenomai.org/downloads/xenomai/stable/latest/xenomai-2.6.4.tar.bz2
tar xfvj xenomai-2.6.4.tar.bz2
```

### Get Linux kernel 3.14.17

```bash
wget https://www.kernel.org/pub/linux/kernel/v3.x/linux-3.14.17.tar.gz
tar xfv linux-3.14.17.tar.gz
```

### Configure Xenomai Kernel 
#### Prepare kernel
Prerequisites.
```bash
sudo apt-get install kernel-package
```
Patch the Linux kernel with Xenomai ipipe patch.
```bash
cd linux-3.14.17
../xenomai-2.6.4/scripts/prepare-kernel.sh
```
Press Enter to use the default options.

Now it's time to configure : 
```bash
make xconfig
```

Some guidelines to configure the linux kernel : 
```
* Power management and ACPI options --> Run-time PM core functionality (Disable)
* Power management and ACPI options --> ACPI (Advanced Configuration and Power Interface) Support --> Processor (Disable)
* Power management and ACPI options --> CPU Frequency scaling --> CPU Frequency scaling (Disable)
* Power management and ACPI options --> CPU idle --> CPU idle PM support (Disable)


* (RECOMMENDED) General setup --> Local version - append to kernel release: -xenomai-2.6.4
* Verify you have HRT ON :  General setup --> Timers subsystem --> High Resolution Timer Support
* (RECOMMENDED) Pocessor type and features --> Processor family --> Core 2/newer Xeon (if cat /proc/cpuinfo | grep family returns 6, Generic otherwise)
* (OPTIONAL) Pocessor type and features --> Processor family --> SMT (Hyperthreading) scheduler support (Disable)
* (OPTIONAL) Pocessor type and features --> Processor family --> Preemption Model --> Volontary Kernel Preemption (Desktop)
* (OPTIONAL) Power management and ACPI options --> Memory power savings --> Intel chipset idle memory power saving driver

Now we need to increase the amount of ressources available for Xenomai tasks, otherwise we might hit the limits quickly as we add multiples components/ports etc. http://www.orocos.org/forum/orocos/orocos-users/orocos-limits-under-xenomai

* Real-time sub-system --> Number of registry slots --> 4096
* Real-time sub-system --> Size of the system heap --> 2048 Kb
* Real-time sub-system --> Size of the private stack pool --> 1024 Kb
* Real-time sub-system --> Size of private semaphores heap --> 48 Kb
* Real-time sub-system --> Size of global semaphores heap --> 48 Kb
```
Save the config and close the gui.

#### Compile the kernel (make debians)
Now it's time to compile. 
```bash
CONCURRENCY_LEVEL=$(nproc) make-kpkg --rootcmd fakeroot --initrd kernel_image kernel_headers
```
Take a coffee and come back in 20min.

### Install the kernel
```
cd ..
sudo dpkg -i linux-headers-3.14.17-xenomai-2.6.4_3.14.17-xenomai-2.6.4-10.00.Custom_amd64.deb linux-image-3.14.17-xenomai-2.6.4_3.14.17-xenomai-2.6.4-10.00.Custom_amd64.deb
```

#### Configure GRUB
Minimal config : 
```
GRUB_DEFAULT=saved
GRUB_SAVEDEFAULT=true
#GRUB_HIDDEN_TIMEOUT=0
GRUB_HIDDEN_TIMEOUT_QUIET=true
GRUB_TIMEOUT=5
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash xeno_nucleus.xenomai_gid=128 xenomai.allowed_group=128"
GRUB_CMDLINE_LINUX=""
```

> Note : the noapic option might be added if the screen goes black

If you have an Intel HD Graphics integrated GPU : 
```
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash i915.i915_enable_rc6=0 i915.powersave=0 noapic xeno_nucleus.xenomai_gid=128 xenomai.allowed_group=128"
# This removes powersavings from the graphics, that creates disturbing interruptions.
```

Update GRUB and reboot
```
sudo update-grub
sudo reboot
```

### Allow non-root users
```
sudo addgroup xenomai
sudo addgroup root xenomai
sudo usermod -a -G xenomai $USER
```

### Install Xenomai libraries
```
cd xenomai-2.6.4/
./configure
make -j$(nproc)
sudo make install
```

### Update your bashrc
```
echo '
#### Xenomai
export XENOMAI_ROOT_DIR=/usr/xenomai
export XENOMAI_PATH=/usr/xenomai
export PATH=$PATH:$XENOMAI_PATH/bin
export PKG_CONFIG_PATH=$PKG_CONFIG_PATH:$XENOMAI_PATH/lib/pkgconfig
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$XENOMAI_PATH/lib
export OROCOS_TARGET=xenomai
' >> ~/.bashrc
```

### Test your installation
```
xeno latency
```
```
== Sampling period: 100 us
== Test mode: periodic user-mode task
== All results in microseconds
warming up...
RTT|  00:00:01  (periodic user-mode task, 100 us period, priority 99)
RTH|----lat min|----lat avg|----lat max|-overrun|---msw|---lat best|--lat worst
RTD|      0.174|      0.464|      1.780|       0|     0|      0.174|      1.780
RTD|      0.088|      0.464|      1.357|       0|     0|      0.088|      1.780
RTD|      0.336|      0.464|      1.822|       0|     0|      0.088|      1.822
RTD|      0.342|      0.464|      1.360|       0|     0|      0.088|      1.822
RTD|      0.327|      0.462|      2.297|       0|     0|      0.088|      2.297
RTD|      0.347|      0.463|      1.313|       0|     0|      0.088|      2.297
RTD|      0.314|      0.464|      1.465|       0|     0|      0.088|      2.297
RTD|      0.190|      0.464|      1.311|       0|     0|      0.088|      2.297
```
