# Lab 05: Reading Packet Layers in Wireshark

**Tool:** Wireshark 4.6.9
**Skills:** opening PCAP files, reading the packet list, expanding protocol layers (Frame, Ethernet, IPv4, TCP/UDP), matching fields to hex and ASCII

> Activity from Nelson, Phillips & Steuart, *Guide to Computer Forensics and Investigations* (7th ed.), Module 10. The capture files used (`http.cap` and `udp_lite_normal_coverage_8-20.pcap`) are public samples from the [Wireshark sample captures](https://wiki.wireshark.org/SampleCaptures) page.

## Objective

Install Wireshark and examine two sample capture files to understand how a packet is built from layers.

## What I did

- Opened `http.cap` (43 packets). The packet list showed the time, source and destination IPs, protocol, length and info for each frame.
- Selected Frame 1, a TCP SYN from `145.254.160.237:3372` to `65.208.228.223:80`.
- Expanded the Frame, Ethernet II, IPv4 and TCP layers one by one, and watched which bytes were highlighted in the hex and ASCII pane for each layer.
- Opened `udp_lite_normal_coverage_8-20.pcap` (13 UDP-Lite packets from `139.133.204.176` to `139.133.204.183`), selected Frame 5, and expanded the IPv4 layer.
- Recorded every step and screen capture in my examiner notes.

## Findings

- In `http.cap`, an HTTP `GET /download.html` request and a DNS query for `pagead2.googlesyndication.com` were readable straight from the packet list.
- In the UDP-Lite capture, the text `hello world` was readable in the ASCII pane.
- The Frame details showed the original capture time, **May 13, 2004** for `http.cap`, which is different from the date I examined it.

## What I learned

Wireshark breaks a single packet into layers such as Frame, Ethernet, IP and TCP or UDP. When I clicked on a layer, the bytes that belong to it were highlighted in the hex pane, which made it easier to understand where each piece of information is stored inside the packet.

Some data could be read directly in the ASCII pane. This showed me that traffic which is not encrypted can be read by anyone who captures it, which is useful for an examiner. It also showed me that a capture keeps its own original timestamps, so the examiner should separate "when it was captured" from "when I examined it". Recording each step in the examiner notes means another examiner can open the same capture files and repeat the examination.

## Screenshots

| | |
|---|---|
| ![IPv4 layer of Frame 1](screenshots/01-ipv4-layer.png) | ![UDP-Lite capture](screenshots/02-udp-lite.png) |
| `http.cap`, Frame 1 with the IPv4 layer expanded | UDP-Lite capture, Frame 5, with "hello world" in the ASCII pane |
