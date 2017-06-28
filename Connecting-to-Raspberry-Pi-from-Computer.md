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
1. Enable SSH on the raspberry pi. Sorry, you'll need a monitor and stuff for this. If I've given you the pi, then it should already be enabled.
2. Look to [this page](https://github.com/lymacasm/Hand-Tracker/wiki/Find-the-IP-of-Raspberry-Pi-Zero-Windows) to find the IP of your raspberry pi. 
3. Download/Open your favourite serial console that supports SSH, such as [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) or [MobaXTerm](http://mobaxterm.mobatek.net/download.html). 
4. Start an SSH session using the IP of the raspberry pi to connect. For a username, enter pi. The password can be retrieved from our google drive folder.
5. There you go! You're now connected over SSH to your raspberry pi zero!

# Windows - VNC
Use this one if you would like to stream the pi desktop to your computer over the network.
1. Download **_VNC Viewer_** from [here](https://www.realvnc.com/download/viewer/).
2. Enable VNC on the raspberry pi (may need a monitor, keyboard & mouse anyways unless you know someone with Mac or Linux)  
3. Look to [this page](https://github.com/lymacasm/Hand-Tracker/wiki/Find-the-IP-of-Raspberry-Pi-Zero-Windows) to find the IP of your raspberry pi. 
4. Open VNC Viewer, and create a new session by inputing the IP address of the raspberry pi.
5. Enter username: **pi** with password: **raspberry** (look in documentary in google docs for our internal password for all the pis I've gotten my hands on)
6. You're now connected to desktop on the pi!