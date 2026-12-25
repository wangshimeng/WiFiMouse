# WiFi Mouse Troubleshooting

Having trouble connecting your Android phone to your computer or using WiFi Mouse?

This guide covers common problems and steps you can try to resolve them.

## 1. Computer Not Found

If your computer does not appear in the WiFi Mouse device list, check the following:

- Make sure Mouse Server is running on your computer.
- Make sure your Android phone and computer are connected to the same local network.
- Check whether your computer's firewall is blocking Mouse Server.
- Make sure your router or access point allows communication between connected devices.
- If you are using a guest Wi-Fi network, check whether client isolation is enabled.

After checking these settings, restart Mouse Server and reopen WiFi Mouse.

For more information, see the [Connection Guide](connection-guide.md).

## 2. Connection Failed

If your computer appears in the device list but you cannot connect:

- Make sure Mouse Server is still running.
- Check your computer's network connection.
- Check whether your firewall is blocking the connection.
- Restart Mouse Server and try again.

If the problem continues, try restarting WiFi Mouse on your phone.

## 3. Mouse Movement Is Delayed or Unresponsive

If mouse movement feels slow or inconsistent:

- Check the Wi-Fi signal strength on both devices.
- Move your phone and computer closer to the wireless access point.
- Avoid heavily congested Wi-Fi networks if possible.
- Check whether other devices or applications are using significant network bandwidth.

A stable local network connection helps provide a smoother control experience.

## 4. Keyboard Input Does Not Work

If keyboard input is not reaching your computer:

- Make sure your phone is connected to the correct computer.
- Check that the Mouse Server is running properly.
- Click inside the target text field or application on your computer.
- Disconnect and reconnect if the problem persists.

## 5. Automatic Connection Does Not Work

If WiFi Mouse does not reconnect to your previous computer when the app starts:

- Check that automatic connection is enabled in the app settings.
- Make sure the previously connected computer is available on the local network.
- Make sure Mouse Server is running.
- Try connecting manually from the device list.

## 6. Firewall or Network Restrictions

WiFi Mouse uses UDP broadcast and multicast for computer discovery, followed by a TCP connection for communication.

Some network configurations can interfere with these operations.

For example:

- A firewall may block incoming connections to Mouse Server.
- Guest Wi-Fi networks may isolate connected devices.
- Some routers restrict communication between wireless clients.
- VPN or other network software may affect local network communication.

Check your network and firewall settings if discovery or connection does not work.

## 7. Still Having Problems?

If you have tried the steps above and still cannot connect, make sure you have the latest versions of WiFi Mouse and Mouse Server.

You can also visit the [official WiFi Mouse website](https://wifimouse.necta.us) for downloads and product information.

## Related Links

- [Connection Guide](connection-guide.md)
- [How WiFi Mouse Works](how-it-works.md)
- [WiFi Mouse Features](features.md)
- [Official Website](https://wifimouse.necta.us)
- [Google Play](https://play.google.com/store/apps/details?id=com.necta.wifimousefree)
