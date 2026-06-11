# SuperSee Monitoring Agent

Welcome to the SuperSee Monitoring Agent release repository! 

SuperSee is a lightweight, secure, and robust device management application designed to seamlessly connect your devices to your centralized Admin Panel. It runs quietly in the background, ensuring your devices are always connected, managed, and monitored without interrupting your daily workflows.

## Key Features

- **Seamless Device Management:** Keep track of your system's health, status, and network activity effortlessly.
- **High-Performance Screen Streaming:** Experience smooth, low-latency screen viewing directly from your authorized admin dashboard.
- **Smart Activity Detection:** Automatically respects your system's state—suspending activity and network usage when your device is locked or asleep.
- **Minimal Footprint:** Highly optimized to consume minimal CPU and memory, ensuring your computer stays fast.

## Installation Instructions

We have provided a fully automated installation script to get you set up in seconds.

1. Download the latest **`install.bat`** file from the Releases page.
2. (Optional) Open the `install.bat` file in a text editor (like Notepad) to input your specific `APP_EMAIL` and `APP_PASSWORD` if they are not already pre-configured for you.
3. Double-click **`install.bat`** to run it. 
   - *Note: The installer will automatically download the latest version of the SuperSee agent, clean up any old versions, configure your credentials, and launch the application in the background.*
4. Once the installer finishes, the window will close automatically. SuperSee is now successfully running!

## System Requirements

- **Operating System:** Windows 10 or Windows 11 (64-bit)
- **Network:** Active internet connection for syncing with the Admin Panel

## Privacy & Security

SuperSee is built with privacy and security as top priorities. All communications between the agent and your Admin Panel are fully encrypted. Furthermore, the agent respects your privacy by automatically halting monitoring and screen-streaming operations the moment your Windows session is locked.

## Support & Troubleshooting

If you experience any issues, notice the agent is not connecting to your dashboard, or need assistance with deployment:
1. Ensure your device is connected to the internet.
2. Verify that your antivirus or firewall is not blocking `supersee-rust.exe`.
3. Reach out to your system administrator or the SuperSee support team for further assistance.
