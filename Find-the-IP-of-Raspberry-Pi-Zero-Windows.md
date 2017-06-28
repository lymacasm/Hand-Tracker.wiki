# Overview
To connect to the Raspberry Pi Zero over SSH or VNC using Windows, you'll need to know the IP address of your raspberry pi. This article will show you how to find that for a Windows computer. This page is very important if you ever want to [connect to your raspberry pi from a windows computer](https://github.com/lymacasm/Hand-Tracker/wiki/Connecting-to-Raspberry-Pi-from-Computer).
# Steps
1. Download nmap from [here](https://nmap.org/download.html).
2. Note down your router IP information (System Preferences -> Network).
3. Run `nmap -sn 255.255.255.0/24` in command prompt, where you would replace `255.255.255` with your router ip info, e.g., `192.168.1`.
4. After running the command, the IP of your raspberry pi should show up with hostname "raspberrypi".