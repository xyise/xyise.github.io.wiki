Using Asus C302ca

# crouton
* install: [here](https://github.com/dnschneid/crouton), follow 'the easy way'
* to add xiwi: at the 'shell' (before 'enter-chroot'), run with the '-u' option
  * note: chrootname='xenial'
* using: 
  * ctrl+alt+T. then, enter 'shell'
  * either 'sudo enter-chroot' or 'sudo startxfce4'
  * to run a program via xiwi: xiwi xterm &

# GalliumOS
* install: direction [here](https://wiki.galliumos.org/Installing)
* fix audio: rm /lib/firmware/9d70-CORE-COREBOOT-0-tplg.bin ln -s dfw_sst.bin.sklnau8825max 9d70-CORE-COREBOOT-0-tplg.bin
* Korean support:
  * Start -> Language Support: add Korean fonts. After a while, it hangs. But, it is ok. Wait about 2 - 3 mins and restart. Seems like working.
  * Left bottom -> Keyboard -> right click -> Input Method Configuration -> unclick 'Only Show Current Langauge' -> type 'Hangul' -> Log out and long in -> Left bottom -> Keyboard -> Input Method -> Select Hangul
  * add Korean via Langauge Support
* Touchpad: reverse it
* Keyboard: Layout -> Chromebook (most models)|Search overlay