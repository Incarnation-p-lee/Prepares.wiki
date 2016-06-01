### How to build kernel image
```shell
make mrproper
make localmodconfig
```
__localmodconfig__ will create a config file based on a on a working kernel configuration of host machine, including all loaded modules by lsmod.

```shell
make menuconfig
make -j4
make modules_install
cp -v arch/x86/boot/bzImage /boot/vmlinuz-3.10.10-lfs-7.4
cp -v System.map /boot/System.map-3.10.10
cp -v .config /boot/config-3.10.10
sudo mkinitrdranfs -o 4.2.0-pli
```
It will depend on /lib/modules/4.2.0-pli and /boot/config-4.2.0

### Grub config with this kernel
```		
menuentry 'LINUX KERNEL VERSION 3.13.0' {
    insmod ext2
    set root=(hd0,1)
    set timeout=5
    linux   /boot/vmlinuz-4.2.0-pli root=/dev/sda1 ro
    initrd  /boot/initrd.img-4.2.0-pli
}
```
Network issue W: Possible missing firmware /lib/firmware/rtl_nic/rtl8107e-2.fw for module r8169
```shell
sudo apt-get install linux-firmware
```		
Finally, document install.
```shell
install -d /usr/share/doc/linux-3.10.10
cp -r Documentation/* /usr/share/doc/linux-3.10.10
```

----------------------------------
