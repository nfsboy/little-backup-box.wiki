感谢开发者们给了这么好的一个例子，这一版本安装方式更适合中国朋友们.
2020.2.15
Little Backup Box
以下是我更新的安装方法


Installation
Create a bootable SD card with the latest version of Raspberry Pi OS Lite (32 or 64 bit) for use with Little Backup Box.
An easy way is to use Raspberry Pi Imager. Please select "Raspberry Pi OS (other)" > "Raspberry Pi OS Lite (32-bit)". If you need, you can enable ssh by Raspberry Pi Imager: Shift+Ctrl+x opens an options-dialog, where you can activate ssh. Write ...
If you couldn't activate ssh in the previous step, just add an empty (text-)file "ssh" to the new boot-partition to enable ssh.
Do not change any more settings (language!).
Make sure that your Raspberry Pi is connected to the internet.

Run the following command on the Raspberry Pi:

curl -sSL https://raw.githubusercontent.com/nfsboy/little-backup-box/main/install-little-backup-box.sh | bash

or to save the error-messages during installation to disk:

curl -sSL https://raw.githubusercontent.com/nfsboy/little-backup-box/main/install-little-backup-box.sh | bash 2> install-error.log

You will be asked if you want to install mejiro and comitup.
Mejiro is an easy-to-use PHP web app for instant photo publishing.
The comitup service establishes wifi connectivity for a headless Linux system, using wifi as the only access mechanism to the system. Access the box by its own wifi hotspot or connect it to a local wifi access point.