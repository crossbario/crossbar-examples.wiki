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

# Update Image

Check your Internet connection:

```console
root@linino:~# ping download.linino.org
PING download.linino.org (88.198.63.58): 56 data bytes
64 bytes from 88.198.63.58: seq=0 ttl=56 time=12.264 ms
64 bytes from 88.198.63.58: seq=1 ttl=56 time=12.033 ms
64 bytes from 88.198.63.58: seq=2 ttl=56 time=11.337 ms
^C
```

[Upgrade the image](http://wiki.linino.org/doku.php?id=wiki:upgradeimage):

```console
cd /tmp
wget http://download.linino.org/linino_distro/master/latest/openwrt-ar71xx-generic-linino-yun-16M-250k-squashfs-sysupgrade.bin
sysupgrade -v -n openwrt-ar71xx-generic-linino-yun-16M-250k-squashfs-sysupgrade.bin
```

**Important: (1) this will scratch all your software and configuration and (2) the root password will be *doghunter***

# SSH Public Key Access

One difference is that to enable public key based authentication for root, the authorized public keys need to be added to the following file (and not the usual `/root/.ssh/authorized_keys`): 

```console
vi /etc/dropbear/authorized_keys
chmod 0600 /etc/dropbear/authorized_keys
```

# Expanding Disk Space

The official way is [this tutorial](http://www.arduino.cc/en/Tutorial/ExpandingYunDiskSpace). Thing is, it is extremely brittle.

Here is how to do via SSH:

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
fdisk /dev/sda

# format the partition to Ext4
#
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

# Install Autobahn

To install [AutobahnPython](http://autobahn.ws/python/) (for [asyncio](https://docs.python.org/3/library/asyncio.html) / [Trollius](http://trollius.readthedocs.org/)):

```console
opkg update

opkg install pyopenssl
opkg install python-openssl

wget --no-check-certificate https://bootstrap.pypa.io/get-pip.py
python get-pip.py

pip install pyserial
pip install autobahn[asyncio]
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