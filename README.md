# Computer Networks Lab – Network Configuration and Troubleshooting

## 📌 Project Overview

This experiment demonstrates basic computer networking commands used to configure, monitor, and troubleshoot network connectivity in a Windows operating system.

It includes commands such as `ipconfig`, `ipconfig /all`, `ping`, `nslookup`, `tracert`, and `getmac` to understand IP configuration, network connectivity, DNS resolution, routing paths, and MAC addresses.

## 🎯 Objectives

- Understand IP address configuration.
- Identify network adapters and their details.
- Test network connectivity using the ping command.
- Understand DNS name resolution.
- Trace the route taken by network packets.
- Identify MAC addresses of network adapters.

## 🛠️ Tools and Technologies

- Operating System: Windows
- Command Prompt (CMD)
- Computer Networks

## 💻 Commands Used

### 1. ipconfig
Displays the basic IP configuration of the system, including IPv4 address, subnet mask, and default gateway.

### 2. ipconfig /all
Displays detailed network configuration, including:
- Host name
- Physical (MAC) address
- DHCP status
- DNS server
- IP address
- Network adapter details

### 3. ping 127.0.0.1
Tests the local TCP/IP network stack using the loopback address.

### 4. ping 192.168.1.1
Tests connectivity to the specified local network address.

### 5. ping 8.8.8.8
Tests internet connectivity using Google's public DNS IP address.

### 6. nslookup google.com
Finds the IP addresses associated with a domain name using DNS.

### 7. tracert google.com
Displays the route taken by packets to reach Google's server, showing intermediate network devices (hops).

### 8. getmac
Displays the physical MAC addresses of network adapters.

## 📊 Results

The following observations were recorded:

- The `ipconfig` command displayed the system's network configuration.
- The `ipconfig /all` command showed detailed adapter information.
- The loopback ping test was successful.
- The ping test to `192.168.1.1` timed out.
- The ping test to `8.8.8.8` received 3 replies out of 4 packets.
- The `nslookup` command successfully resolved google.com.
- The `tracert` command displayed the route to Google's server.
- The `getmac` command displayed the MAC addresses of available network adapters.

## 📚 Conclusion

This experiment helped us understand basic networking commands in Windows. We learned how to check IP configuration, test network connectivity, resolve domain names, trace network routes, and identify MAC addresses.

These commands are useful for understanding network communication and troubleshooting common network problems.

## 👨‍💻 Author

Computer Networks Lab Experiment
