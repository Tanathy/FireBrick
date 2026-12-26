# How it works

[Contents](README.md) · [Protection](protection.md) · [Magyarul](../hu/how-it-works.md)

## First start

`firebrick.exe` is the only file to download. Put it in a folder where it can stay: it makes a `data` folder beside itself and fetches the languages, themes, sounds, licenses and dictionaries into it from GitHub.

At every start it closes its files to programs without administrator rights: the `data` folder and the exe, and the whole folder when nothing else is in it. Copying a theme of your own there asks for administrator rights after that.

![First start](../images/first-start.png)

It needs administrator rights. Filtering is off until you press **On** on the Overview page.

## Filtering

FireBrick adds its rules straight to the Windows Filtering Platform, the layer Windows Firewall itself is built on. There is no driver.

The filters live as long as the process does. Exit, crash, End task: they are gone the same moment, all of them. FireBrick leaves no permanent filter in Windows, except the boot-time ones if you turn those on in the settings.

Windows Firewall is switched off while FireBrick filters and *Block inbound by default* is on, so that the two do not ask and block on top of each other. Its previous state is saved for each profile and comes back when filtering stops, when FireBrick exits, and after a crash. A second, tiny `firebrick.exe` process looks after that last case. It also shows a window if the main one died.

## What stays open

These pass without any rule:

- loopback, so the programs of the PC can talk to each other
- DHCP, or there would be no IP address
- DNS queries of Windows' own resolver, and of any program to the DNS servers this PC is set to use; port 53 to any other address needs a rule
- outgoing ping and traceroute

Incoming ping gets no answer, and neither does a closed port.

## Which rule wins

From the strongest down:

1. an address banned by Auto Protection or by hand
2. the open traffic listed above; DNS gives way to a port rule that blocks port 53
3. an address on a block list
4. an exception of a port rule
5. a port rule that blocks
6. a rule of a program for certain addresses or ports
7. the rule of a program without such limits
8. a rule for every program, and a port rule that allows
9. the defaults: block out, block in

Between two rules on the same level the block wins. A program bound to a VPN adapter or to the LAN never gets around that, not even for DNS.

## Closing and exiting

The X only hides the window, filtering goes on from the tray. **Exit** is in the menu of the tray icon, together with switching the filtering, Lockdown and the update check. The colour of the icon tells the state: green flame when it filters, red without a flame when it does not.

## Files

Everything is beside the exe.

| | |
| --- | --- |
| `data\firebrick.db` | rules, settings, statistics, log |
| `data\logs` | when FireBrick stopped and with what exit code (`exit.log`); daily text logs, if switched on |
| `data\langs`, `data\themes`, `data\sounds` | plain files, your own can go here too |
| `data\countries`, `data\cities` | GeoIP data, if downloaded |
| `data\dnslists`, `data\iplists` | the DNS block lists and the address lists |
| `data\definitions`, `data\ports`, `data\licenses` | what comes with FireBrick; fetched again if missing. The device makers are here too, if downloaded |
| `data\cache` | pictures made from icons, can be deleted |

Only `firebrick.db` and your own files are worth a backup.

To move FireBrick, exit and move the whole folder. If it starts with the system, open it once from the new place and the startup task follows.

## Linux

Ubuntu and Debian, 64-bit. The package brings a systemd service, `firebrick.service`, which runs as root and does everything; the window only shows it. Members of the `sudo` group can open the window without a password, nobody else can.

```sh
sudo apt install ./firebrick_amd64.deb
```

Filtering goes through nftables and NFQUEUE, in tables of its own. Other firewalls stay as they are, and a packet needs the yes of each. The tables go when the service stops.

With *Block inbound by default* on, SSH from another machine needs a rule too. Make it before switching on a machine you only reach that way.

While no window is open there are no questions, a new program stays blocked.

| | |
| --- | --- |
| `/var/lib/firebrick` | rules, settings, statistics, log, downloaded data |
| `/usr/share/firebrick` | languages, themes, sounds, dictionaries |

Missing on Linux: game mode, failed sign-ins, boot-time protection, the traffic history of the system.

No network, and the window does not help:

```sh
sudo systemctl stop firebrick
```

`sudo apt remove firebrick` keeps the rules and settings, `sudo apt purge firebrick` deletes them.
