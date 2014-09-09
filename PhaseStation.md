PhaseStation is an bootable iso file. You put it on an usb stick or on a CD, or run it inside a virtual environment. The file contains a running version of phase on top of a complete linux sytem. You boot your pc from the usb stick and run phase. No installation of software is required, it does not touch your hard disk. Data exchange can be done with an additional usb stick. 

Do as root a command similar to 

`dd if=/path/phasestation.iso of=/dev/sdxx bs=10000000`

change path and device name to you environment **!! be careful it overwrites the disk  `of=/dev/sdxx` check twice with `dmesg` to be sure about the correct name !!**

Log in as phaseuser with identical password, phaseqt starts automatically. The iso file has been generated with [kiwi](http://en.opensuse.org/Portal:KIWI)