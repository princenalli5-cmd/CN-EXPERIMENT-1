# Computer Networks Lab – Network Configuration and Troubleshooting

## 📌 Project Overview

This experiment demonstrates basic network configuration and troubleshooting using Windows Command Prompt. It uses different networking commands to check IP configuration, test network connectivity, perform DNS lookup, trace network routes, and identify MAC addresses.

## 🎯 Objectives

- Understand basic network configuration.
- Display IP address and subnet mask.
- Test network connectivity using ping.
- Understand DNS name resolution.
- Trace the route to a destination.
- Identify MAC addresses of network adapters.

## 🛠️ Commands Used

| Command | Description |
|---|---|
| `ipconfig` | Displays IP configuration. |
| `ipconfig /all` | Displays complete network details. |
| `ping 127.0.0.1` | Tests local network connectivity. |
| `ping 192.168.1.1` | Tests connectivity to a local IP address. |
| `ping 8.8.8.8` | Tests internet connectivity. |
| `nslookup google.com` | Finds the IP address of a domain. |
| `tracert google.com` | Displays the route to a destination. |
| `getmac` | Displays MAC addresses. |

## 💻 Requirements

- Windows Operating System
- Command Prompt (CMD)
- Active Internet Connection

## ⚙️ Procedure

1. Open Command Prompt.
2. Execute `ipconfig` to view IP configuration.
3. Execute `ipconfig /all` to view detailed network information.
4. Use `ping 127.0.0.1` to test local connectivity.
5. Use `ping 192.168.1.1` to test local IP connectivity.
6. Use `ping 8.8.8.8` to test external connectivity.
7. Execute `nslookup google.com` to check DNS resolution.
8. Execute `tracert google.com` to trace the network route.
9. Execute `getmac` to view MAC addresses.

## 📊 Observations

- Wi-Fi IPv4 Address: `172.19.30.217`
- Subnet Mask: `255.255.192.0`
- Default Gateway: `172.19.0.1`
- DNS Server: `8.8.8.8`
- Loopback ping: Successful (0% packet loss).
- Ping to `192.168.1.1`: Request timed out.
- Ping to `8.8.8.8`: 25% packet loss.
- DNS lookup: Successfully resolved `google.com`.
- Traceroute: Successfully reached Google.
- MAC addresses: Displayed successfully.

## ✅ Result

The basic network configuration and troubleshooting commands were executed successfully. We learned how to check IP addresses, test connectivity, resolve domain names, trace network routes, and identify MAC addresses using Windows Command Prompt.

## 👨‍💻 Author

**Name:** Your Name  
**Branch:** CSE  
**Subject:** Computer Networks Lab
