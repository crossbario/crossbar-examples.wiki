The [Arduino Yun](http://arduino.cc/en/Main/ArduinoBoardYun) actually is 2 devices in one:

* an Arduino microcontroller
* a Linux/MIPS based computer

To get the Yun hooked up to Crossbar.io, these are the necessary steps:

1. hook up the Yun to your network and SSH access
2. expand the disk space via SD card
3. install Autobahn
4. disable the (default) serial bridge

# Reset Buttons

![](https://raw.githubusercontent.com/wiki/crossbario/crossbarexamples/images/yunResetButtons.jpg)

# Networking

Check current network interface configuration:

```console
root@linino:~# ifconfig
eth1      Link encap:Ethernet  HWaddr 90:A2:DA:FB:09:19
          inet addr:192.168.1.141  Bcast:192.168.1.255  Mask:255.255.255.0
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:49781 errors:0 dropped:5285 overruns:0 frame:0
          TX packets:10768 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000
          RX bytes:6916577 (6.5 MiB)  TX bytes:776163 (757.9 KiB)
          Interrupt:4

lo        Link encap:Local Loopback
          inet addr:127.0.0.1  Mask:255.0.0.0
          UP LOOPBACK RUNNING  MTU:16436  Metric:1
          RX packets:54 errors:0 dropped:0 overruns:0 frame:0
          TX packets:54 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:0
          RX bytes:4440 (4.3 KiB)  TX bytes:4440 (4.3 KiB)

wlan0     Link encap:Ethernet  HWaddr 90:A2:DA:F3:09:19
          inet addr:192.168.240.1  Bcast:192.168.240.255  Mask:255.255.255.0
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:0 errors:0 dropped:0 overruns:0 frame:0
          TX packets:19 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000
          RX bytes:0 (0.0 B)  TX bytes:3633 (3.5 KiB)
```

Add default route

```console
root@linino:~# route add default gw 192.168.1.1 eth1
root@linino:~# netstat -lr
Kernel IP routing table
Destination     Gateway         Genmask         Flags   MSS Window  irtt Iface
default         192.168.1.1     0.0.0.0         UG        0 0          0 eth1
192.168.1.0     *               255.255.255.0   U         0 0          0 eth1
192.168.240.0   *               255.255.255.0   U         0 0          0 wlan0
root@linino:~# ping download.linino.org
PING download.linino.org (88.198.63.58): 56 data bytes
64 bytes from 88.198.63.58: seq=0 ttl=56 time=18.869 ms
64 bytes from 88.198.63.58: seq=1 ttl=56 time=18.430 ms
...
```

Check for listening daemons:

```console
root@linino:~# netstat -plnt
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name
tcp        0      0 0.0.0.0:9955            0.0.0.0:*               LISTEN      1544/alljoyn-daemon
tcp        0      0 0.0.0.0:80              0.0.0.0:*               LISTEN      1431/uhttpd
tcp        0      0 0.0.0.0:53              0.0.0.0:*               LISTEN      1520/dnsmasq
tcp        0      0 0.0.0.0:22              0.0.0.0:*               LISTEN      1422/dropbear
tcp        0      0 0.0.0.0:443             0.0.0.0:*               LISTEN      1431/uhttpd
netstat: /proc/net/tcp6: No such file or directory
root@linino:~#
```

# Update latest Yun firmware

```console
root@linino:~# run-sysupgrade openwrt-ar71xx-generic-yun-16M-squashfs-sysupgrade.bin 
Sending TERM to remaining processes ... uSDaemon uhttpd dbus-daemon dnsmasq avahi-daemon alljoyn-daemon thd ntpd syslogd klogd hotplug2 ubusd netifd 
Sending KILL to remaining processes ... uhttpd 
Switching to ramdisk...
Performing system upgrade...
Unlocking firmware ...
Writing from <stdin> to firmware ...  [w]
Upgrade completed
Rebooting system...
```
# Update Image to Linino firmware

Check your Internet connection:

```console
root@linino:~# ping download.linino.org
PING download.linino.org (88.198.63.58): 56 data bytes
64 bytes from 88.198.63.58: seq=0 ttl=56 time=12.264 ms
64 bytes from 88.198.63.58: seq=1 ttl=56 time=12.033 ms
64 bytes from 88.198.63.58: seq=2 ttl=56 time=11.337 ms
^C
```

http://www.arduino.cc/en/Tutorial/YunSysupgrade

[Upgrade the image](http://wiki.linino.org/doku.php?id=wiki:upgradeimage):

```console
cd /tmp
wget http://download.linino.org/linino_distro/master/latest/openwrt-ar71xx-generic-linino-yun-16M-250k-squashfs-sysupgrade.bin
sysupgrade -v -n openwrt-ar71xx-generic-linino-yun-16M-250k-squashfs-sysupgrade.bin
```

**Important: (1) this will scratch all your software and configuration and (2) the root password will be *doghunter***

After you have upgraded the image, you will see the following when logging in:

```console
BusyBox v1.19.4 (2015-03-04 21:53:53 CET) built-in shell (ash)
Enter 'help' for a list of built-in commands.

      ___                   ___                       ___           ___
     /\__\      ___        /\__\          ___        /\__\         /\  \
    /:/  /     /\  \      /::|  |        /\  \      /::|  |       /::\  \
   /:/  /      \:\  \    /:|:|  |        \:\  \    /:|:|  |      /:/\:\  \
  /:/  /       /::\__\  /:/|:|  |__      /::\__\  /:/|:|  |__   /:/  \:\  \
 /:/__/     __/:/\/__/ /:/ |:| /\__\  __/:/\/__/ /:/ |:| /\__\ /:/__/ \:\__\
 \:\  \    /\/:/  /    \/__|:|/:/  / /\/:/  /    \/__|:|/:/  / \:\  \ /:/  /
  \:\  \   \::/__/         |:/:/  /  \::/__/         |:/:/  /   \:\  /:/  /
   \:\  \   \:\__\         |::/  /    \:\__\         |::/  /     \:\/:/  /
    \:\__\   \/__/         /:/  /      \/__/         /:/  /       \::/  /
     \/__/                 \/__/                     \/__/         \/__/
                                                                                
            _______                     ________        __
           |       |.-----.-----.-----.|  |  |  |.----.|  |_
           |   -   ||  _  |  -__|     ||  |  |  ||   _||   _|
           |_______||   __|_____|__|__||________||__|  |____|
                    |__| W I R E L E S S   F R E E D O M

root@linino:~#
```

# Git

To install Git:

```console
opkg update
opkg install git
```

You might need to apply

```console
ln -s $(which git) /usr/libexec/git-core/git
```

due to [this](https://dev.openwrt.org/ticket/11930) bug.

# SSH Public Key Access

One difference is that to enable public key based authentication for root, the authorized public keys need to be added to the following file (and not the usual `/root/.ssh/authorized_keys`): 

```console
vi /etc/dropbear/authorized_keys
chmod 0600 /etc/dropbear/authorized_keys
```

# Expanding Disk Space

The official way is [this tutorial](http://www.arduino.cc/en/Tutorial/ExpandingYunDiskSpace). Thing is, it is extremely brittle. Here is how to do via SSH.

Before expansion, free flash will look like this:

```console
root@Arduino:~# df -h /
Filesystem                Size      Used Available Use% Mounted on
rootfs                    6.9M      1.0M      5.9M  15% /
root@Arduino:~# mount
rootfs on / type rootfs (rw)
/dev/root on /rom type squashfs (ro,relatime)
proc on /proc type proc (rw,noatime)
sysfs on /sys type sysfs (rw,noatime)
tmpfs on /tmp type tmpfs (rw,nosuid,nodev,noatime,size=30560k)
tmpfs on /dev type tmpfs (rw,noatime,size=512k,mode=755)
devpts on /dev/pts type devpts (rw,noatime,mode=600)
/dev/mtdblock3 on /overlay type jffs2 (rw,noatime)
overlayfs:/overlay on / type overlayfs (rw,relatime,lowerdir=/,upperdir=/overlay)
debugfs on /sys/kernel/debug type debugfs (rw,relatime)
none on /proc/bus/usb type usbfs (rw,relatime)
```

To expand:

```console
# Update and install required tools
#
opkg update
opkg install e2fsprogs mkdosfs fdisk rsync

# Erase partition table
#
dd if=/dev/zero of=/dev/sda bs=4096 count=10

# create a Ext4 partition
#
(echo o; echo n; echo p; echo 1; echo ; echo; echo w) | fdisk /dev/sda

# format the partition to Ext4
#
umount /dev/sda1
mkfs.ext4 /dev/sda1

# Copying files from Arduino Yun flash to micro SD card
#
mkdir -p /mnt/sda1
mount /dev/sda1 /mnt/sda1
rsync -a --exclude=/mnt/ --exclude=/www/sd /overlay/ /mnt/sda1/
umount /dev/sda1
rm -rf /mnt/sda1

# Enabling micro SD as additional disk space
#
uci add fstab mount
uci set fstab.@mount[0].target=/overlay
uci set fstab.@mount[0].device=/dev/sda1
uci set fstab.@mount[0].fstype=ext4
uci set fstab.@mount[0].enabled=1
uci set fstab.@mount[0].enabled_fsck=0
uci set fstab.@mount[0].options=rw,sync,noatime,nodiratime
uci commit
```

Now reboot your Yun:

```console
reboot
```

After rebooting, you should have a large amount of free space:

```console
root@linino:~# df -h /
Filesystem                Size      Used Available Use% Mounted on
rootfs                   14.8G    355.1M     13.7G   2% /
```

This is what's got mounted:

```console
root@linino:~# mount
rootfs on / type rootfs (rw)
/dev/root on /rom type squashfs (ro,relatime)
proc on /proc type proc (rw,noatime)
sysfs on /sys type sysfs (rw,noatime)
tmpfs on /tmp type tmpfs (rw,nosuid,nodev,noatime)
tmpfs on /dev type tmpfs (rw,noatime,size=512k,mode=755)
devpts on /dev/pts type devpts (rw,noatime,mode=600)
/dev/sda1 on /overlay type ext4 (rw,sync,noatime,nodiratime,user_xattr,barrier=1,data=ordered)
overlayfs:/overlay on / type overlayfs (rw,relatime,lowerdir=/,upperdir=/overlay)
debugfs on /sys/kernel/debug type debugfs (rw,relatime)
none on /proc/bus/usb type usbfs (rw,relatime)
```

# Install Autobahn

To install [AutobahnPython](http://autobahn.ws/python/) (for [asyncio](https://docs.python.org/3/library/asyncio.html) / [Trollius](http://trollius.readthedocs.org/)):

```console
opkg update
opkg install pyopenssl
opkg install python-openssl
```

Install Pip

```console
wget --no-check-certificate https://bootstrap.pypa.io/get-pip.py
python get-pip.py
```

You should now have both Python and Pip avaible:

```console
root@linino:~# which python
/usr/bin/python
root@linino:~# python -V
Python 2.7.3
root@linino:~# which pip
/usr/bin/pip
root@linino:~# pip --version
pip 6.1.1 from /usr/lib/python2.7/site-packages (python 2.7)
```

Now install Python support for serial ports and Autobahn for asyncio:

```
pip install --upgrade pyserial
pip install --upgrade autobahn[asyncio]
```

To test, save the following to a new file `client.py` on the Yun:

```python
from autobahn.asyncio.wamp import ApplicationSession
from autobahn.asyncio.wamp import ApplicationRunner

class MyComponent(ApplicationSession):

    def onJoin(self, details):
        print("session ready")

runner = ApplicationRunner(url=u"ws://192.168.1.141:8080/ws", realm=u"realm1")
runner.run(MyComponent)
```

and run

```console
root@Arduino:~# python client.py
session ready
```

This means, the WAMP client has connected to Crossbar.io!


# Resources

* [Getting started with Arduino Yun and Autobahn](http://tavendo.com/blog/post/arduino-yun-with-autobahn/)