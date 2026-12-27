# Surface_Pro_12in_1stEd_Ubuntu_Install
Working towards a stable, repeatable install process and image

THIS IS EXPERIMENTAL. I AM NOT RESPONSIBLE FOR YOUR HARDWARE

Work in progress 

Flash IMG to USB stick

Install as normal and wipe drive (unsure if this works with partitioned drive, I do not have windows on the machine)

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

#copy files into intird so ADSP firmware can load for battery
```
update-initramfs -u
```

#Update grub to insert DTB into grub entries
```
update-grub
```

#validate the dtb was added 
```
cat /boot/grub/grub.cfg | grep -i -B 10 dtb
```

#leave chroot
```
exit
```

#unmount (may have to run twice, because /dev will fail if /dev/pts still mounted)
```
for i in /dev /dev/pts /proc /sys /run; do sudo umount /target$i; done
```

#fix wifi prior to first boot
```
sudo cp -a /media/cdrom/board.bin /target/lib/firmware/ath12k/WCN7850/hw2.0/board.bin
```

