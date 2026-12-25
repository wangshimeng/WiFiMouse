# How WiFi Mouse Works

WiFi Mouse turns an Android phone into a wireless control device for Windows, macOS, and Linux computers.

It uses a companion application called Mouse Server on the computer. The Android app and Mouse Server communicate over a local network, allowing the phone to control the computer without requiring an Internet connection for core local control features.

This article explains how WiFi Mouse discovers computers, establishes secure connections, and transmits remote input.

## 1. Phone and Computer Architecture

WiFi Mouse uses a client-server architecture.

- **Android App:** Acts as the client. It discovers computers, establishes connections, and sends user input and control commands.
- **Mouse Server:** Runs on the computer. It listens for discovery requests, accepts connections, and processes commands received from the Android app.

Both devices communicate over the local network.

## 2. Device Discovery

Before controlling a computer, the Android app needs to find Mouse Server instances on the network.

WiFi Mouse uses two UDP-based discovery mechanisms:

- **UDP Broadcast:** Sends discovery packets across the local network.
- **UDP Multicast:** Uses multicast packets to discover available computers.

Using both mechanisms helps the Android app discover computers running Mouse Server without requiring users to manually enter an IP address.

Once a computer is discovered, the app can use its network address to establish a connection.

## 3. Establishing a Secure TCP Connection

After discovering a computer, WiFi Mouse establishes a TCP connection between the Android app and Mouse Server.

The connection uses authentication and encryption to protect communication between the two devices.

TCP provides reliable and ordered data delivery, making it suitable for communication that requires complete and consistent transmission.

The TCP connection is used for control commands and other communication that benefits from reliable delivery.

## 4. TCP and UDP: Different Jobs, Different Priorities

WiFi Mouse uses both TCP and UDP for remote control. Each protocol has a different role.

### TCP for Control Commands

Control commands are transmitted over TCP.

TCP provides reliable, ordered delivery, which is useful for commands where losing or reordering data could affect the result.

The authenticated and encrypted connection also helps protect control communication between the phone and computer.

### UDP for Cursor Movement

Cursor movement data is transmitted separately over UDP.

Instead of sending absolute cursor coordinates, WiFi Mouse sends relative movement data (delta values), representing how far the cursor should move along the horizontal and vertical axes.

For example, a movement update can represent a change of a certain number of pixels horizontally and vertically, rather than specifying a new absolute screen position.

This approach is well suited to continuous mouse movement.

Low latency is important for cursor responsiveness. If an older movement update is delayed or lost, receiving a newer update is often more useful than waiting for the older one.

UDP avoids TCP's retransmission and ordered-delivery behavior, making it suitable for this type of time-sensitive input.

The result is a communication design that uses TCP where reliable delivery matters and UDP where responsiveness is a priority.

## 5. Local Network Communication

Core WiFi Mouse controls work over a local network.

The Android phone and computer communicate directly through the network, rather than requiring a cloud server to relay every mouse or keyboard action.

This means that basic local control does not require an active Internet connection, provided both devices can communicate over the local network.

Network configuration can affect device discovery and connectivity. For example, firewall rules or wireless client isolation may prevent devices from communicating even when they are connected to the same Wi-Fi router.

## 6. Internet-Based Features

WiFi Mouse also provides features that go beyond local network control.

Some features use Internet connectivity and supporting online services to enable functionality across different networks.

These features are separate from the core local TCP/UDP communication used for mouse and keyboard control.

## 7. Summary

WiFi Mouse combines UDP-based discovery with authenticated and encrypted TCP communication and UDP-based cursor movement.

| Operation | Protocol | Purpose |
|---|---|---|
| Computer discovery | UDP Broadcast | Find computers on the local network |
| Computer discovery | UDP Multicast | Discover available Mouse Servers |
| Connection | TCP | Establish authenticated and encrypted communication |
| Control commands | TCP | Deliver commands reliably |
| Cursor movement | UDP | Transmit relative movement data with low latency |

By using different protocols for different types of communication, WiFi Mouse balances connection security, reliable command delivery, and responsive cursor movement.

---

**Related Links**

- [WiFi Mouse on Google Play](https://play.google.com/store/apps/details?id=com.necta.wifimousefree)
- [Official Website](https://wifimouse.necta.us)
- [GitHub Repository](https://github.com/wangshimeng/WiFiMouse)
