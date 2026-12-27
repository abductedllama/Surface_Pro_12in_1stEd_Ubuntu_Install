# Surface Pro 12in 1st Edition Ubuntu 26.10 Install - Snapdragon X1 (8 core)
Working towards a stable, repeatable install process and image. This was done on the 16gb model 


Device fingerprint for matching your hardware: DTB compatible
`microsoft,surface-pro-12in` / `qcom,x1p42100`.

<ins> **THIS IS EXPERIMENTAL. I AM NOT RESPONSIBLE FOR YOUR HARDWARE** </ins>

<ins> **Work in progress , read through entire guide first** </ins>

**AI was used in building the bootable installer image. A local Qwen3.8 Flash Next model, no cloud model used**

Most of this work was done using work from others:  
https://github.com/harrisonvanderbyl/surface-pro-12-inch-linux  
https://github.com/jglathe/linux_ms_dev_kit/wiki/Installing-with-the-new%E2%80%90ish-Resolute-(26.04)-Ubuntu-extended-image

## Image:
Image Download: https://dl.allama.xyz/sp12-ubuntu-v2.img

## What works out of the box

Verified on Surface Pro 12-inch (1st Edition), Snapdragon X1P42100, 16 GB.

| Component | Status | Notes |
|---|---|---|
| Boot / GRUB | ✅ | Plain GPT + FAT32 stick; press Enter at the menu |
| Display / GPU | ✅ | Native panel resolution, no tuning needed |
| Touchscreen | ✅ | Works in GNOME out of the box |
| Pen | ✅/⚠️ | Hover and inking work , Pen battery not reporting (more can be read at harrisonvanderbyl repo)|
| Surface Keyboard/Touchpad | ✅ | Usable from GRUB onward |
| Wi-Fi | ✅ | ath12k/WCN7850; board.bin baked into the image, works after instructions below |
| Battery gauge | ✅ | Percentage shows in GNOME |
| Audio | ⚠️ | Needs the WirePlumber fix at the bottom of this page |

## Prep & initial steps

**DO NOT REBOOT AFTER INSTALLATION**

Download image:
```
curl -sO https://dl.allama.xyz/sp12-ubuntu-v2.img
curl -sO https://dl.allama.xyz/sp12-ubuntu-v2.img.sha256
sha256sum -c sp12-ubuntu-v2.img.sha256    # expect: OK
```

Write IMG to USB stick, I tested with Gnome's Disk Image writer to a 256gb sandisk 3.0 stick

Launch "Ubuntu SP12" from GRUB

Install as normal and wipe drive (unsure if this works with partitioned drive, I do not have windows on the machine)

## Post install, before reboot. Copy DTB and /lib/ and set up for installed system

#check for harrison.dtb, /lib/ and board.bin
```
ls /media/cdrom
```

#copy harrison lib to installed OS
```
cp -aT /media/cdrom/lib/ /target/usr/lib/
```

#copy DTB to boot folder
```
cp /media/cdrom/harrison.dtb /target/boot/dtb
```

#mounts for chroot
```
for i in /dev /dev/pts /proc /sys /run; do sudo mount -B $i /target/$i; done
```

#chroot to installed OS
```
sudo chroot /target/
```

#copy files into initrd so ADSP firmware can load for battery
```
update-initramfs -u
```

#Update grub to insert DTB into grub entries
```
update-grub
```

#validate the dtb was added , looking for "devicetree       /boot/dtb" entries
```
cat /boot/grub/grub.cfg | grep -i -B 10 dtb
```

#leave chroot
```
exit
```

#unmount (may have to run twice, because /dev will fail if /dev/pts still mounted)
```
for i in /dev/pts /dev /proc /sys /run; do sudo umount /target$i; done
```

#fix wifi prior to first boot
```
sudo cp -a /media/cdrom/board.bin /target/lib/firmware/ath12k/WCN7850/hw2.0/board.bin
```
Now reboot the machine and you should be able to connect to wifi

## Audio fix (ran in terminal on Surface, not SSH)

harrisonvanderbyl's fixaudio script SHOULD not be necessary for ubuntu 26.10 and does not fix the issues the audio has. The required video-capture enabled, causes the audio to not work and most things that use audio to freeze, hang or crash. The below should disable it as well as implement a fix for anything that attempts to re-negotiate the sound for a mono output.

Run each block one at a time:
```
sudo apt update
```
```
#upgrades pipewire stack
sudo apt install pipewire pipewire-pulse wireplumber
```
```
sudo cp /usr/share/wireplumber/wireplumber.conf /etc/wireplumber/wireplumber.conf
```
```
sudo sed -i 's/hardware.video-capture = required/hardware.video-capture = disabled/' /etc/wireplumber/wireplumber.conf
```
```
sudo mkdir -p /etc/wireplumber/wireplumber.conf.d
```
```
sudo tee /etc/wireplumber/wireplumber.conf.d/10-surface.conf >/dev/null <<C
monitor.alsa.rules = [
  { matches = [ { device.name = "alsa_card.platform-sound" } ]
    actions = {
      update-props = {
        api.acp.auto-profile = true
        api.acp.auto-port = true
        audio.position = "[ FL FR ]"
      } } }
]
C
```
```
systemctl --user restart pipewire pipewire-pulse wireplumber
```
Test to see "hardware.video-capture" change was written:
```
grep -i video-capture /etc/wireplumber/wireplumber.conf
```

Reboot.

