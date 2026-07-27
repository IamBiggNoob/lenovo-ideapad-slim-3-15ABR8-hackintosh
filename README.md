For ryzen 5 5625u, this is the exact efi, just use the same efi as is after generating SMBIOS and it should work just fine.
Make sure to install AMD Power Gadget as it gives you useful information of how much power is being consumed.

## Important Note

For macOS 26, refer to the audio solutions at bottom of this page.

## About this Laptop

### Original Hardware Info 💻

| Type         | Spec                                                            | Status  | Link                                                                         |
| :----------- | :-------------------------------------------------------------- | :------ | :--------------------------------------------------------------------------- |
| Computer     | Lenovo IdeaPad 3 15ABR8                                     | Working | -                                                                            |
| CPU          | Ryzen 5 5625U 6-Core,12-Threads             | Working | -                                                                            |
| Graphics     | Integrated GPU                                           | Working |      |
| Audio        | Realtek ALC 230, Codec ID:10EC0230 / 17AA383A                   | Working |  |
| Ethernet     | Not Present                                                     | N/A     | -                                                                            |
| WiFi         | RTL8852BE                                       | Not Working | -                                                                            |
| Bluetooth    | Same wireless card | Working | -                                                                            |
| Touchpad     | Integrated                                   | Working | -                                                                            |
| Keyboard     | Integrated                                          | Working | -                                                                            |
| Webcam       | Integrated Camera        | Working | -                                                                            |
| Battery      | Integrated               | Working | -                                                                            |


### Software Status 👨‍💻

| Type                            | Spec | Status                    |
| :------------------------------ | :--- | :------------------------ |
| Battery Status                  | -    | Working                   |
| Brightness With keys(F11 - F12) | -    | Working Except at Lower Levels                   |
| Sleep                           | -    | Not Working               |
| Trackpad                        | -    | All Gestures Work |


### Important Details

Audio:- Use VOODOOHDA by Chris1111 for solving audio on Mac OS Tahoe specifically (https://github.com/chris1111/VoodooHDA-Tahoe)

Bluetooth:- Bluetooth does work and it connects to audio peripherals but wifi is still not working

USB Tethering:- You can use your android phone via USB to tether networking. You can use it while installing MacOS also.

App Compatibility:- You can expect some apps to run very choppy and even make whole system unresponsive (such as discord) because many use intel's MKL library. I have included a kext but i dont know if it solves all issues.

### Additional Tweaks and Information
- You can install Chris's wireless usb adapter kexts (kext is already included, only install app) if you want to use a usb wifi dongle. (https://github.com/chris1111/Wireless-USB-OC-Big-Sur-Adapter)

### App Recommendations (not sponsored ofcourse)

1. AMD Power Gadget - to monitor CPU temps and control Core Boost

### How to use?
- Simply generate your SMBIOS and use it in this efi file and it should work right away.

- For ryzen 7 versions:- Go to this link ( https://dortania.github.io/OpenCore-Install-Guide/AMD/zen.html#kernel ) and scroll down till you see patches section. Change your core count in the EFI file you just downloaded and rest everything remains same.

### Warning
Im not responsible for bricking your system. Dont use this efi if you have MODIFIED system in any way (installed a new wifi card, ram module, etc). My system runs fine with this but i am not using it on a daily basis. For a fun project, it did work. 
Thanks!

