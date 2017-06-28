# Overview
The raspberry pi zero is a computer by its own right. You'll need a mouse, keyboard and hdmi monitor to interact with it. Because it uses micro usb with a single usb port, as well as a mini-hdmi connector, this can be challenging. That's why it's important to establish a method to connect to the pi from your PC!

Fair warning, it's much more challenging to connect to the pi from Windows blind than with OSX or Linux. However, the method for Windows I've presented will also allow you to see the Raspbian GUI (Desktop of the pi), while Linux and OSX only show terminal (SSH).

# Mac / Linux
1. Enable SSH on the raspberry pi. Sorry, you'll need a monitor and stuff for this. If I've given you the pi, then it should already be enabled.
2. Open terminal/command prompt
3. If you've already connected to a different raspberry pi, run `ssh-keygen -R raspberrypi.local`. This will remove errors in the next step.
4. Run `ssh pi@raspberrypi.local`
5. You might get a warning about verification, so ignore it and say "yes"
6. Enter the password from Google Docs to connect to the pi!
7. You're now connected to command line on the pi!

# Windows - SSH
Use this one if you just need command line.
1. Download nmap from [here](https://nmap.org/download.html).
2. Note down your router IP information (System Preferences -> Network).
3. Run `nmap -sn 255.255.255.0/24` in command prompt, where you would replace `255.255.255` with your router ip info, e.g., `192.168.1`.
4. After running the command, the IP of your raspberry pi should show up with hostname "raspberrypi".
5. Open your favourite serial console that supports SSH, such as PuTTY or MobaXTerm, and start an SSH session. Use the IP of the raspberry pi to connect, and use username=pi, and the password from the google drive folder.
6. There you go! You're now connected over SSH to your raspberry pi zero!

# Windows - VNC
Use this one if you would like to stream the pi desktop to your computer over the network.
1. Download **_VNC Viewer_** from [here](https://www.realvnc.com/download/viewer/).
2. Enable VNC on the raspberry pi (may need a monitor, keyboard & mouse anyways unless you know someone with Mac or Linux)  
_Skip the following steps if you don't know your raspberry pi's IP address_  
3. Download nmap from [here](https://nmap.org/download.html).
4. Note down your router IP information (System Preferences -> Network).
5. Run `nmap -sn 255.255.255.0/24` in command prompt, where you would replace `255.255.255` with your router ip info, e.g., `192.168.1`.
6. After running the command, the IP of your raspberry pi should show up with hostname "raspberrypi".  
_Skip the above steps if you don't know your raspberry pi's IP address_  
7. Open VNC Viewer, and create a new session by inputing the IP address of the raspberry pi.
8. Enter username: **pi** with password: **raspberry** (look in documentary in google docs for our internal password for all the pis I've gotten my hands on)
9. You're now connected to desktop on the pi!