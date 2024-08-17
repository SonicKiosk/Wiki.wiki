# Running The Sonic Kiosk image in QEMU

First obtain the image from [here](https://archive.org/details/SonicSSDImages) (I went with Sonic1.img.gz)

## Install Qemu
Arch: `sudo pacman -S qemu-full`

Debian: `sudo apt install qemu-utils qemu-system-x86 qemu-system-gui -y`

## Running the image
`qemu-system-i386 -hda sonic1.img -m 2G -boot c -vga std -cpu host -accel kvm -M q35 -vga std -usb -device usb-tablet -rtc base=localtime -net nic,model=rtl8139 -net user -monitor stdio`

The image might take a bit to boot up. If you need to press ctrl-alt-delete then enter `sendkey ctrl-alt-delete` in QEMU Monitor

This uses `qemu-system-i386` because the image is 32-bit and 2GB can be substituted with any amount you want.