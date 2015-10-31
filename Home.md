## Configuration
```bash
$ cat /etc/fedora-release
Fedora release 22 (Twenty Two)
```
```bash
$ sudo lshw -short
H/W path                 Device     Class          Description
==============================================================
                                    system         H97N-WIFI (To be filled by O.E.M.)
/0                                  bus            H97N-WIFI
/0/0                                memory         64KiB BIOS
/0/3d                               processor      Xeon (Fill By OEM)
/0/3d/3e                            memory         256KiB L1 cache
/0/3d/3f                            memory         1MiB L2 cache
/0/3d/40                            memory         8MiB L3 cache
/0/42                               memory         16GiB System Memory
/0/42/0                             memory         8GiB DIMM DDR3 Synchronous 1600 MHz (0.6 ns)
/0/42/1                             memory         DIMM [empty]
/0/42/2                             memory         8GiB DIMM DDR3 Synchronous 1600 MHz (0.6 ns)
/0/42/3                             memory         DIMM [empty]
/0/100                              bridge         Xeon E3-1200 v3 Processor DRAM Controller
/0/100/1                            bridge         Xeon E3-1200 v3/4th Gen Core Processor PCI Express x16 Controlle
/0/100/1/0                          display        GM107 [GeForce GTX 750 Ti]
/0/100/1/0.1                        multimedia     NVIDIA Corporation
/0/100/14                           bus            9 Series Chipset Family USB xHCI Controller
/0/100/14/0              usb2       bus            xHCI Host Controller
/0/100/14/0/6            scsi6      storage        Ultra Fit
/0/100/14/0/6/0.0.0      /dev/sdb   disk           15GB Ultra Fit
/0/100/14/0/6/0.0.0/0    /dev/sdb   disk           15GB 
/0/100/14/0/6/0.0.0/0/2  /dev/sdb2  volume         15EiB Windows FAT volume
/0/100/14/0/6/0.0.0/0/3  /dev/sdb3  volume         24MiB Empty partition
/0/100/14/1              usb1       bus            xHCI Host Controller
/0/100/14/1/4                       input          Lenovo Black Silk USB Keyboard
/0/100/14/1/b                       communication  Bluetooth wireless interface
/0/100/16                           communication  9 Series Chipset Family ME Interface #1
/0/100/19                eno1       network        Ethernet Connection I217-V
/0/100/1a                           bus            9 Series Chipset Family USB EHCI Controller #2
/0/100/1a/1              usb3       bus            EHCI Host Controller
/0/100/1a/1/1                       bus            USB hub
/0/100/1b                           multimedia     9 Series Chipset Family HD Audio Controller
/0/100/1c                           bridge         9 Series Chipset Family PCI Express Root Port 1
/0/100/1c.3                         bridge         9 Series Chipset Family PCI Express Root Port 4
/0/100/1c.3/0            enp3s0     network        AR8161 Gigabit Ethernet
/0/100/1c.4                         bridge         9 Series Chipset Family PCI Express Root Port 5
/0/100/1c.4/0            wlp4s0     network        Wireless 7260
/0/100/1d                           bus            9 Series Chipset Family USB EHCI Controller #1
/0/100/1d/1              usb4       bus            EHCI Host Controller
/0/100/1d/1/1                       bus            USB hub
/0/100/1f                           bridge         9 Series Chipset Family H97 Controller
/0/100/1f.2                         storage        9 Series Chipset Family SATA Controller [AHCI Mode]
/0/100/1f.3                         bus            9 Series Chipset Family SMBus Controller
/0/1                     scsi0      storage        
/0/1/0.0.0               /dev/sda   disk           240GB SanDisk SDSSDXPS
/0/1/0.0.0/1                        volume         199MiB Windows FAT volume
/0/1/0.0.0/2             /dev/sda2  volume         500MiB EXT4 volume
/0/1/0.0.0/3             /dev/sda3  volume         222GiB LVM Physical Volume
/1                                  power          To Be Filled By O.E.M.
```

## Firewall

## Docker
---
Create Docker group and add current user:

```bash
sudo groupadd docker
sudo useradd -G docker ${USER}
```

Start the Docker daemon and enable automatic startup at boot:

```bash
sudo systemctl start docker
sudo systemctl enable docker`
```

[More on service management with systemd](https://fedoraproject.org/wiki/Systemd)