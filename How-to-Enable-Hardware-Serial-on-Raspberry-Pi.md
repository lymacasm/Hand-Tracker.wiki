# Overview
By default, the raspberry pi using the UART for linux and kernel commands. To use it with GPIO, you need to disable it for linux/kernel and enable it for hardware.
# Steps
1. Open terminal in raspberry pi
2. Type `sudo raspi-config`
3. Select **Interfacing options** (option 5)
4. Select **Serial** and then select **No** to disable it from linux. 
5. A dialog should then pop up asking if you'd like to enable hardware serial. Select **Yes**.
6. Serial can now be used on port `/dev/ttyS0`