# FireBrick

An advanced firewall for Windows, written in Rust.

![Overview](.github/images/overview.png)

**[Download firebrick.exe](https://github.com/Tanathy/FireBrick/raw/main/releases/win-x64/firebrick.exe)** (Windows 11, 64-bit, needs admin rights)

Portable, unsigned. Downloads 4 MB of data on first launch.

<img src=".github/images/ask.png" alt="A new connection" width="300">

Rules can expire after an hour or at the next restart, and can be tied to one address, the LAN or a VPN adapter.

![Programs](.github/images/programs.png)

Ports, protocols, addresses, data quotas and upload limits are set per program. Lockdown blocks everything except loopback.

![App Sniff](.github/images/sniff.png)

Open connections with host names and countries, also on a map with traceroute:

![World Map](.github/images/map.png)

Traffic history per program:

![Traffic](.github/images/traffic.png)

Port scans and password guessing get the address banned. ARP poisoning and forged DNS replies raise an alert.

![Auto Protection](.github/images/auto.png)

LAN device list, Wi-Fi channel map, DNS log and cache, 24 languages (mostly machine translated).

Built on the Windows Filtering Platform, no driver. Windows Firewall is off while FireBrick is on.

Source: [source_code.zip](https://github.com/Tanathy/FireBrick/raw/main/releases/source_code.zip)

[MIT](LICENSE). Made by Tanathy, with Roxxy and Claude. [Ko-fi](https://ko-fi.com/tanathy)
