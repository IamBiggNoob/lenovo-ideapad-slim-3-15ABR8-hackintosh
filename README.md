# lenovo-ideapad-slim-3-15ABR8-hackintosh

Laptop Specs:- 
Ryzen 5 5625U (will also work for ryzen 7 as far as i think with a few changes)
16GB Ram
512GB SSD

For ryzen 5 5625u, this is the exact efi, just use the same efi as is after generating SMBIOS and it should work just fine.
Make sure to install AMD Power Gadget as it gives you useful information of how much power is being consumed.

What doesn't work:- Chromium based applications (known issue in nooted red), discord (surprisingly), wifi and bluetooth (Currently, you can use USB Tethering), sleep and hibernation.
What does work:- everything else including touchpad gestures and other apps not based on chromium or intel math.

How to use?:- Simply generate your SMBIOS and use it in this efi file and it should work right away.

For ryzen 7 versions:- Go to this link ( https://dortania.github.io/OpenCore-Install-Guide/AMD/zen.html#kernel ) and scroll down till you see patches section. Change your core count in the EFI file you just downloaded and rest everything remains same.

Tested MacOS Versions:- Sequoia (works just fine but continuity doesnt work without wifi and bluetooth obviously)
