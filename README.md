# FireBrick

FireBrick is an advanced firewall for Windows and Linux, written in Rust.

Still experimental, the Linux version even more so.

Developed and vibed by Tanathy, with Roxxy and Claude.

![Overview](.github/images/overview.png)

## Features

| Feature | Description |
| --- | --- |
| Rules | Allow or Block: once, for an hour, until restart or permanently |
| Scope | Direction, protocol, addresses, domain names, ranges, CIDR, ports |
| Ports | Allow or Block for every program, exceptions per program, conflicts, what each port is for, what other machines can reach |
| Network binding | LAN only, or one VPN adapter; rules for home or public networks only |
| Services and Store apps | Same rules as programs |
| Limits | Data quota per day, week or month, upload limit |
| Changed programs | Asks again when the exe was replaced |
| Odd starts | Holds a permit back when the wrong program started the tool, Word starting PowerShell for example |
| Game mode | No questions during a full-screen game, a summary after it |
| Auto ban | Port scans, brute force, floods |
| Address lists | FireHOL, CyberCrime Tracker, StopForumSpam, Tor exits: block or ask, in, out or both |
| Alerts | ARP spoofing, DNS redirects, changed gateway or DNS server, tampered filters |
| Detection | Phone-home connections, unusual uploads, DNS tunnels, failed sign-ins |
| Stealth | Closed ports stay silent |
| Lockdown | Blocks everything, can switch off the network adapters |
| Boot-time filters | Block until the Windows filtering service starts |
| App Sniff | Open connections per program: host name, country, port, traffic |
| World map | Live view, traceroute |
| Traffic | History per program and address, imports the one Windows keeps |
| DNS | Log, cache, blocking with hosts, adblock and plain domain lists, own domains |
| Devices | Devices of the LAN with maker and open ports |
| Wi-Fi | Networks by channel, signal, encryption, estimated distance |
| Profiles | Export and import as plain text |
| Portable | Everything stays next to the exe |
| Updates | Built in |
| Languages | English, Hungarian, German, French, Spanish, Italian, Portuguese, Brazilian Portuguese, Dutch, Danish, Swedish, Norwegian, Finnish, Polish, Czech, Slovak, Slovenian, Croatian, Romanian, Bulgarian, Greek, Turkish, Ukrainian, Russian |

## Gallery

| | |
| --- | --- |
| ![Programs](.github/images/programs.png)<br>Programs | ![World map](.github/images/map.png)<br>World map |
| ![App Sniff](.github/images/sniff.png)<br>App Sniff | ![Traffic](.github/images/traffic.png)<br>Traffic |
| ![Auto Protection](.github/images/auto.png)<br>Auto Protection | ![New connection](.github/images/ask.png)<br>New connection |

## Documentation

[English](docs/en/README.md) · [Magyar](docs/hu/README.md) · [Release notes](RELEASE_NOTES.md)

## Download

Download [firebrick.exe](https://github.com/Tanathy/FireBrick/raw/main/releases/win-x64/firebrick.exe), put it in a folder and run it. Windows 11, 64-bit, admin rights. Not signed.

Ubuntu and Debian, 64-bit, glibc 2.31 or newer: [firebrick_amd64.deb](https://github.com/Tanathy/FireBrick/raw/main/releases/linux-x64/firebrick_amd64.deb) or [firebrick_arm64.deb](https://github.com/Tanathy/FireBrick/raw/main/releases/linux-arm64/firebrick_arm64.deb).

```sh
sudo apt install ./firebrick_amd64.deb
```

The arm64 package has never run on a real machine. No game mode on Linux. [More on the Linux version](docs/en/how-it-works.md#linux)

[Source code](https://github.com/Tanathy/FireBrick/raw/main/releases/source_code.zip), MIT.

## Third-party data

Optional, downloaded from inside the app.

| Data | Source |
| --- | --- |
| Countries and cities | [IP geolocation by DB-IP.com](https://db-ip.com), CC BY 4.0 |
| Device makers | [IEEE Registration Authority](https://standards-oui.ieee.org) |
| Address lists | [FireHOL](https://iplists.firehol.org) |

## Donation

If you liked the program and a feature or two was useful to you, consider buying me a coffee. It would mean a lot to me.

[<img src=".github/images/kofi.png" width="48" alt="Ko-fi">](https://ko-fi.com/tanathy)
