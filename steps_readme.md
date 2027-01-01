NOTE THIS IS A PSUEDO README ,ONLY MEANT FOR THE DEV. (NOTING HIS STEPS IN HIS  ONGOING PROJECT)


__ create empty 50mb file fill with binary 0

I use nasm to create this 50mb 

times 586000 DB 0


After that install ventoy


open ventoy folder in the terminal 

and (loop) the .img 50MB binary file

lsblk should show loop on that .img file

run on terminal

ventoy2disk -i /dev/loopYOURIMG


after that
my current stage 
trying to boot the ventoy.img using Grub or chainloading it.

apperantly legency   PC are difficult ,so trying to use memdisk from syslinux

{
sudo apt install syslinux-common

sudo cp /usr/lib/syslinux/memdisk / 

} DID NOT WORK

-----------------------------------------------------
ONLY ONE OPTION left : MODIFIYING THE BOOT CODE LOGIC
-----------------------------------------------------
That is the project current stage

i found a new way to run it with grub

in grub menu press c

and 
type something like

set root=(hd0,msdos5)
linux16 /memdisk
initrd16 /ventoy.img
boot


note  root is where the partition of my memdisk  and ventoy file is.



to solve memdisk technical issue you have to modify ventoy.img
assume ventoy.img is at directory /ventoy

run :


sudo bash <<'EOF'
set -e
[ -e /ventoy.img.bak ] || cp /ventoy.img /ventoy.img.bak
m=$(mktemp -d); w=$(mktemp -d)
mount -o loop,offset=$((36864*512)) /ventoy.img $m
trap "umount $m" EXIT

mkdir $w/root $w/hook
cd $w/root && cpio -idm < $m/ventoy/ventoy.cpio
cd $w/hook && xz -dc $w/root/ventoy/hook.cpio.xz | cpio -idm

sed -i 's/^VTOY_VLNK_BOOT=.*/VTOY_VLNK_BOOT=00/' hook/ventoy-hook-lib.sh
grep '^VTOY_VLNK_BOOT' hook/ventoy-hook-lib.sh

find ./hook | cpio -o -H newc --owner=root:root | xz > $w/root/ventoy/hook.cpio.xz
cd $w/root && find . | cpio -o -H newc --owner=root:root > $w/ventoy.cpio
cp $w/ventoy.cpio $m/ventoy/ventoy.cpio
echo DONE
EOF




now after running: 

ventoy.img can now boots only linux isos, window10 and a half displayed HBCD_PE.iso.


now my new goal is to fix win11 not able to boot and (HBCD_PE.iso half displayed bottom showing grub menu)


