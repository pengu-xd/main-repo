# pengu_xd's custom made scripts
A quick explanation to each of them.
#
### biggest
#### Summary:
This Bash script searches for the **biggest file** in a directory.
#### Usage:
bash biggest {directory}
#
### cleansys
#### Summary:
This Bash script clears apt-cache, old system logs, files older than 7 days in /tmp and it empties the recycle bin.
#### Usage:
bash cleansys
#
### debinstall
#### Summary:
This Bash script unpacks and installs **.deb** installation files on non-debian systems.
#### Usage:
bash debinstall
(if the .deb file is in a **different** directory than your current one, use the full file path for the user input)
#
### fatch
#### Summary:
This Bash script prints my profile picture as ascii-art.
#### Usage:
./fatch
#
### flash
#### Summary:
This Bash script **flashes** a bootable iso/img file onto a user-specified **disk**. This file is only executable with sudo and has safety locks.
#### Usage:
bash flash
#
### sysrep
#### Summary:
This Bash script creates a small system report in the terminal and shows system stats like **memory usage**, **disk usage** and the **active user**.
#### Usage:
bash sysrep
#
### webcheck
#### Summary:
This Bash script sends network packets to different URLs and displays the network status between your device and the URLs. You can add or remove any URLs in the **"URLS"** variable.
#### Usage:
bash webcheck
#
### wipe
#### Summary:
This Bash script wipes a user-specified disk and formats it in exFat. This script has some safety locks like sudo and it can't wipe /dev/sda or /dev/nvme0.
### Usage:
./wipe /path/to/disk "Name of disk"
