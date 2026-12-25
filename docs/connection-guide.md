# How to Connect WiFi Mouse to Your Computer

WiFi Mouse connects your Android phone to a computer running Mouse Server over a local network.

Follow the steps below to get connected.

## 1. Prepare Your Computer

Before connecting your phone:

1. Download and install Mouse Server on your computer.
2. Start Mouse Server.
3. Make sure your computer and Android phone are connected to the same local network.

Mouse Server runs on your computer and allows WiFi Mouse to discover and connect to it.

You can find the computer software on the [official WiFi Mouse website](https://wifimouse.necta.us).

## 2. Connect Your Android Phone

1. Open WiFi Mouse on your Android phone.
2. The app searches for available computers running Mouse Server on your local network.
3. Available computers appear in the device list.
4. Tap the computer you want to connect to.
5. Once connected, you can start using your phone as a wireless mouse, keyboard, and remote control.

**Note:** Finding a computer does not automatically connect to it. You normally need to select a computer from the list.

## 3. Enable Automatic Connection

If you prefer not to select your computer every time, you can enable the automatic connection option in the app settings.

When this option is enabled, WiFi Mouse attempts to reconnect to the computer you connected to previously whenever the app starts.

This is useful if you regularly use the same phone and computer.

## 4. How Computer Discovery Works

WiFi Mouse uses UDP broadcast and UDP multicast to discover computers running Mouse Server on the local network.

After you select a computer, the app establishes a TCP connection to communicate with it.

This means that:

- Both devices need to be reachable on the same local network.
- Computer discovery and connection do not require an Internet connection.
- Some network configurations may prevent devices from discovering or communicating with each other.

For more technical details, see [How WiFi Mouse Works](how-it-works.md).

## 5. Troubleshooting Connection Problems

### No computers appear in the list

Try the following:

- Make sure Mouse Server is running on your computer.
- Check that your phone and computer are connected to the same local network.
- Check whether your computer's firewall is blocking Mouse Server.
- If you are using a guest Wi-Fi network, check whether device isolation is enabled.
- Make sure your router or access point allows communication between devices on the local network.
- Restart Mouse Server and reopen WiFi Mouse.

### A computer appears, but the connection fails

Try the following:

- Make sure Mouse Server is still running.
- Check your computer's firewall settings.
- Make sure the computer is still connected to the network.
- Restart Mouse Server and try connecting again.

### Automatic connection does not work

- Make sure automatic connection is enabled in the app settings.
- Check that the computer you previously connected to is available.
- Make sure Mouse Server is running before trying again.

## Related Links

- [WiFi Mouse Official Website](https://wifimouse.necta.us)
- [Download WiFi Mouse on Google Play](https://play.google.com/store/apps/details?id=com.necta.wifimousefree)
- [How WiFi Mouse Works](how-it-works.md)
