# Protection

[Contents](README.md) · [How it works](how-it-works.md) · [Network](network.md) · [Magyarul](../hu/protection.md)

[Overview](#overview) · [The question window](#the-question-window) · [Game mode](#game-mode) · [Programs](#programs) · [Auto Protection](#auto-protection) · [Ports](#ports)

## Overview

![Overview](../images/overview.png)

**On** filters. **Off** hands the PC back to Windows Firewall. A click on the logo does the same.

Below are the current connections and hosts, the connections allowed and blocked today, the traffic of the last 24 hours, the number of rules and of banned addresses. Point at an hour of the chart to read its value.

### Lockdown

![Lockdown](../images/lockdown.png)

Everything is blocked except loopback, DNS and DHCP included, and open connections are cut. No questions are asked meanwhile. It is still on after a restart, from the moment FireBrick starts. Press On to end it, or use the tray menu.

*Hard lockdown* in the settings switches the network adapters off as well.

## The question window

![New connection](../images/question.png)

Comes up when a program without a rule wants to connect. The connection is blocked until you decide.

| | |
| --- | --- |
| Started by | the program that started it |
| Path... | full path, version, and the folder of the program |
| Remember | *Once* is good for about a minute, *Restart* until FireBrick exits |
| Applies to | every address, or only the one in the window |
| Network | any, the local network only, or one VPN adapter; only for outgoing connections |

If more programs are waiting, their number is in the top right corner. For the first moment after opening there are no buttons, see *Misclick protection* in the [settings](settings.md#checks).

With *Changed program check* on, the window comes back for an allowed program whose file was replaced by one from another signer. It shows both signers.

It comes back as well when an allowed program was started by one that has no business with it, Word starting PowerShell for example. The permit is held back while that copy runs, for every other running copy too. The pairs are in `data\definitions\parents.txt`. A start is noticed within a few hundredths of a second, a very quick connection can get out before that.

## Game mode

No questions while a game covers the screen. The game, what it starts, the programs in its folder and the usual launchers and anti-cheat helpers get out until it ends. Any other new program stays blocked. After the game a window lists both, and you can make rules from it.

A game is recognised by its folder (Steam, Epic, Xbox and the like), by the launcher that started it, or by the files of its engine. The lists are in `data\definitions\games.txt`. Only on Windows.

## Programs

![Programs](../images/programs.png)

The rules, one row for each. The word on the right switches the rule. Between the name and the switch stands whatever is unusual about it: direction, port, time left, VPN. **Add** takes a running program, a service, a Store app, a file, or makes a rule for every program.

Changes in the panel work at once, there is no Save. Text fields apply when you leave them.

| Rules | |
| --- | --- |
| Direction | *Inbound* is needed for servers, games you host, file sharing |
| Protocol | any, TCP, UDP, ICMP |
| Remote | `1.2.3.4`, `10.0.0.0/8`, `1.2.3.4-1.2.3.9`, IPv6 too, separated by commas; names as well: `www.example.com`, or `*.example.com` for everything under it |
| Ports | `443, 8000-8100`; for an outgoing rule the port of the other side |
| Network | any, *LAN only*, or a VPN adapter |
| Outside VPN | with a VPN chosen: what the program may still reach without it, `LAN` or addresses |
| Where | any network, only at home, only on public ones |
| Expires | 1 hour, until FireBrick exits, never |

Bound to a VPN, a program has no network at all while the VPN is down, and the adapter's name turns red in the list. The adapter is known by its name in Windows.

### Names in a rule

Windows filters addresses, so FireBrick notes the addresses from the DNS answers and keeps each for a day. With its own DNS server on, the address is let through before the program gets the answer. Without it the first connection can be up to a second early and fail once. A browser with its own secure DNS hides its lookups, such a rule does not work there. Many sites share the addresses of a CDN, those are let through together.

Ctrl, Shift and Ctrl+A select several programs and the panel changes all of them.

### Usage

![Usage](../images/usage.png)

The last 24 hours of the program and the hosts it reached. Blocked attempts are red.

### Limits

![Limits](../images/limits.png)

The quota counts sent and received data together, by day, week or month. When it runs out you get a notification, or the program is blocked until the next period. Upload has a speed limit, download does not: Windows has nothing for that without a driver.

## Auto Protection

![Auto Protection](../images/auto.png)

Watches incoming connections for three things: port scans, repeated attempts on one port, and floods. With **Auto block** on, the address is banned for an hour. How much counts as an attack, and how long the ban is, can be set under [Settings, Protection](settings.md#limits).

Addresses of the local network are never banned by themselves, they only appear under *Detected* for you to decide. The router and the DNS server cannot be banned at all.

**Allow** puts an address on the whitelist: it is not watched any more. It does not open ports for it, that takes a rule. A device with a `.local` name shows up here as *mDNS device*; allow it and the name works.

**Trace** draws the route to the address on the map.

### Lists

![Lists](../images/lists.png)

Published lists of addresses, all off at first. The license opens before the first download.

| | By itself | |
| --- | --- | --- |
| FireHOL Level 1 | both ways | criminal networks, the most active attackers of the last days |
| CyberCrime Tracker | both ways | servers that control infected PCs |
| FireHOL Level 2 | in | attackers of the last 48 hours |
| FireHOL Level 3 | in | the last 30 days, with more false alarms |
| StopForumSpam | in | forum spammers |
| Tor exits | in | exits of the Tor network |

*Direction* sets which way a list blocks. *When listed* is what happens then: *Block* does it without a word, *Ask* keeps the address blocked too, but brings the question window, for a program that is allowed as well. *Refresh* is once a day or once a week, one list at a time.

An address stays for 10 days after it was last on the list. A list goes before every rule of a program. **Allow** on an address takes it off all of them. Addresses of the local network are left out. IPv4 only, the sources have nothing else.

## Ports

![Ports](../images/ports.png)

One port, or a range, for every program at once. Type a number, a range or a name into the search field. The better known ports have a description with their risks, the rest have their registered name.

*In* is the port on this PC, *Out* is the port of the other side. *Programs* means there is no port rule, each program's own rule decides. A blocked port asks no questions, not even for a program that has no rule yet.

*In use* lists what is open right now and by whom. **Add exception** lets a program go the other way.

*Reachable* is the part of these that other machines get to under the present rules.

![Conflicts](../images/conflicts.png)

*Conflicts* collects the rules that say the opposite about the same port. The block is in force until an exception settles it.

Blocking port 53 outbound stops name lookup too.
