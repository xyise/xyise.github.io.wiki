# Setup

Personal application install script [this](https://gist.github.com/xyise/f3f5761da158852f8a6ddadd8e443e8a)


# Gnome
* to restart gnome shell: `killall -3 gnome-shell`
* when bluetooth is hung, do one of the two: 
  * `sudo systemctl restart bluetooth.service`
  * `sudo rmmod btusb && sudo modprobe btusb`
* also did [this](https://itectec.com/ubuntu/ubuntu-bluetooth-mouse-constantly-disconnects-and-reconnects/) not sure it really works. let's see. 
* to disable super (win) key: [here](https://askubuntu.com/questions/1037673/how-to-disable-the-super-key-18-04)
* saving/loading key shortcuts: [here](https://unix.stackexchange.com/questions/119432/save-custom-keyboard-shortcuts-in-gnome/560567#560567)

# Inputs
* To fix broken korean files (e.g. smi): run `iconv -c -f euc-kr -t utf-8 [subtitle-file-name].smi > [subtitle-file-name].smi`
* Mac keyboard function key map: follow [this link](https://help.ubuntu.com/community/AppleKeyboard#Change_Function_Key_behavior)
* k380 keyboard function key map: [this works well](https://github.com/jergusg/k380-function-keys-conf)
* gesture: use [fusuma](https://github.com/iberianpig/fusuma).

# Programs
* Texlive: see [here](https://tug.org/texlive/quickinstall.html) and install locally
* add/remove ppa: [here](https://itsfoss.com/how-to-remove-or-delete-ppas-quick-tip/)
# Auto Lock/Power
* for desktop only
* from [here](http://ubuntuhandbook.org/index.php/2019/01/set-custom-blank-screen-lock-screen-time-ubuntu-18-04/)
  * idle-delay: time until go blank
  * lock-delay: time until go locked after blank
* suspend: [here](https://unix.stackexchange.com/questions/442057/ubuntu-18-04-wont-wake-after-screen-lock-and-blank-suspend-sleep)

# Connntions
* set up ssh/sftp: see [here](https://linuxize.com/post/how-to-enable-ssh-on-ubuntu-18-04/)
* remote desktop:
  * to set up, see [here](https://www.nakivo.com/blog/how-to-use-remote-desktop-connection-ubuntu-linux-walkthrough/)
  * xfreerdp works great: see [here](https://medium.com/analytics-vidhya/linux-remote-desktop-multiple-monitor-support-840974e9eb73) for instruction. For example,\ 
  `e.g.: xfreerdp /monitors:0,1 /multimon /u:[id] /p:[pw] /v:[addr]`
* to download things directly: `wget --no-check-certificate --header="Referer: [website]" "[link]"`

# Hardware
Random collections - no idea.. 
* usb: `https://www.youtube.com/watch?v=_ukoGLMzowM&ab_channel=emptythevoid`
`sudo nano /etc/default/grub`
`GRUB_CMDLINE_LINUX= "acpi=force irqpoll"`
`Ctrl+X`
`sudo update-grub`

# XPS 13 (9310) with 20.04
* bought [this laptop](https://www.dell.com/support/home/en-us/product-support/product/xps-13-9310-laptop/docs) in 2021 March, pre-installed with Win 10 Home
* Installed Ubuntu 20.04 from USB stick. Insert the stick, reboot, F12 to BIOS and select the USB to book from. Select *oem* installation. 
* bios update: `sudo fwupdmgr update`
* battery leak issue resolved with the recent kernel update (e.g. 5.11)

# dual
* after dual-installing windows, can't access additional disk as a read-write. only read-only was possible.  Runs `sudo ntfsfix /dev/sdXY` to fix. 

# stoken
* from [here](https://github.com/cernekee/stoken), download zip (Code), unzip it. 
* follow 'Compile instructions' there. Except that the last command should be `sudo make install`
* try to run `stoken tokencode`. You may get an error of libstoken.so.1. Fix it following [here](https://github.com/cernekee/stoken/issues/45)
  * `sudo vi /etc/ld.so.conf`
  * add a line: `/usr/local/lib` at the end of the file
  * run `sudo ldconfig`. This should fix it. 
* find token and password
  * In my case, I received a QR code. To get the token from QR code, need `zbarimg`. If you don't have, install by running `sudo apt install zbar-tools`. Run `zbarimg [QR code file]`. 
  * Also, need a password that was issued at the time I got the QR code from the company. You need this. 
* Import token. 
  * Need to include `http://....`. For example, 
    * `stoken import --token http://127.0.0.1/securid/ctf?ctfData=20007....`
  * If the token is linked with a specific device (e.g. phone), open your device, and get the ID. 
  * You may set a new password. But, it is optional. So, just enter. 
  * You can store the pin (if required) by `stoken setpin`. 
* run `stoken tokencode` to get the code.
 

applicable with 20.04 (started with 18.04)
# Citrix receiver / workspace
* installation: download from [here](https://www.citrix.com/en-gb/downloads/workspace-app/linux/workspace-app-for-linux-latest.html)
* certificates: run the following after instalation
  * `sudo ln -s /usr/share/ca-certificates/mozilla/* /opt/Citrix/ICAClient/keystore/cacerts/`
  * `sudo c_rehash /opt/Citrix/ICAClient/keystore/cacerts/`
* `ctrl+F2`: While in the remote Windows session, press this to make the Ubuntu shortcut (e.g. change workspace, show overview etc)
* tethering issue: When connecting through my mobile wifi (tethering), received:
  *cannot connect to "0.0.0.2 xxxx" citrix address family not supported by protocol. verify your connection settings and try again ubuntu.*. To solve this issue, open the wifi setting. IPv4. Turn off Automatic for DNS. Enter 8.8.8.8 to DNS. Apply and restart Wifi. 


# Workspace Shortcuts

* Disable `switch applications`. [Here](https://www.reddit.com/r/gnome/comments/n7togl/how_to_disbale_super_key_number_keys_dock/) 
In particular, `/org/gnome/shell/extensions/dash-to-dock/`