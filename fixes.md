# Fixes I found on the Internet

## Wifi drivers in kernel 4.19.x

Thanks to [this](https://unix.stackexchange.com/a/644118) solution

This fix works only for following drivers **RTL8188EE, RTL8192CE, RTL8192CU, RTL8192DE, RTL8192EE, RTL8192SE, RTL8723AE, RTL8723BE, or RTL8821AE**

You'll need `make`, `gcc`, `git`, essential packages for building from source and linux headers. Consult your respective linux
distribution for how to install them. Below commands work for debian based distributions.

```sh
sudo apt-get update
sudo apt-get install make gcc linux-headers-$(uname -r) build-essential git
git clone https://github.com/lwfinger/rtw88.git
cd rtw88
make
sudo make install
sudo modprobe -r rtw_8723de
sudo modprobe rtw_8723de
echo "options rtl8723de ant_sel=2" | sudo tee /etc/modprobe.d/rtl8723de.conf
```

---

## Weird VSCode Terminal fonts when using powerlevel10k

Solution: [Here](https://github.com/romkatv/powerlevel10k/issues/671#issuecomment-621031981)

---

## Screen tearing in Linux (for Intel-HD graphics)

Make sure to install intel video drivers

On Arch Linux based systems it is `xf86-video-intel`

On Debian based systems it is `xserver-xorg-video-intel`

On other distributions consult your distribution forums

Add the following lines in `/etc/X11/xorg.conf.d/20-intel.conf` (create the directory and file if it doesn't exist)

```
Section "Device"
  Identifier "Intel Graphics"
  Driver "intel"
  Option "TearFree" "true"
EndSection
```