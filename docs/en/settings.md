# Settings

[Contents](README.md) · [Network](network.md) · [Troubleshooting](troubleshooting.md) · [Magyarul](../hu/settings.md)

[Protection](#protection) · [Detection](#detection-1) · [Map](#map) · [Data](#data) · [General](#general)

Changes work at once. Rest the pointer on a row and it tells what it is.

## Protection

![Protection](../images/settings-protection.png)

### Limits

| | Default | |
| --- | --- | --- |
| TCP / min | 100 | attempts from one address in a minute, above this it is a flood |
| UDP / min | 100 | the same for UDP |
| Other / min | 100 | the same for ICMP and the rest |
| Ban (min) | 60 | length of a ban |

### Detection

| | Default | |
| --- | --- | --- |
| Scan ports | 10 | this many different closed ports tried is a port scan |
| Scan window (s) | 60 | within this time |
| Brute attempts | 15 | this many attempts on the same port is brute force |
| Brute window (s) | 60 | within this time |

### Defaults

| | Default | |
| --- | --- | --- |
| Block outbound by default | On | a program without a rule asks first; Off lets it out |
| Block inbound by default | On | nothing comes in without a rule; Off leaves that to Windows Firewall |
| Boot-time protection | Off | blocks everything from the start of Windows' network until its filtering service is up |

### Checks

| | Default | |
| --- | --- | --- |
| Changed program check | Off | asks again if the file of an allowed program was replaced and the signer is not the same |
| Misclick protection | On, 250 ms | Allow and Block appear only after this; 1 s and 5 s as well |
| Game mode | On | see [Game mode](protection.md#game-mode) |

### Lockdown

| | Default | |
| --- | --- | --- |
| Hard lockdown | Off | Lockdown switches the network adapters off too |
| Lockdown adapters | All | every physical adapter, or those with internet |

The adapters stay off after exit, crash and restart. They come back when the lockdown ends, when this is switched off, or when FireBrick is removed from the PC.

### Where

*This network* tells whether the network the PC is on counts as home or public. FireBrick knows it by the MAC address of its router. A network it has not seen is public. Rules can be limited to one of the two.

## Detection

![Detection](../images/settings-detection.png)

### Programs

| | Default | |
| --- | --- | --- |
| Phone-home check | On | an unsigned program, or a script host, that connects to the same address at even intervals, ten times or more, from seconds up to two hours apart |
| Unusual upload | 500 MB | more than this in an hour, and five times the most the program sent in any hour of the last two weeks; checked within a minute once a quarter of this was sent |
| Suspicious DNS check | On | 40 long random names under one domain, or 25 domains that do not exist, within ten minutes |

These notify and block nothing. A program that varies its intervals by more than about a tenth, or talks through a browser, goes unnoticed. Antivirus programs and some CDNs use long random names too.

### Auto Protection

| | Default | |
| --- | --- | --- |
| DNS / HTTPS tampering check | Off | looks up known names and checks a certificate at start and when the network changes; contacts `one.one.one.one` |
| Block local name lookups | Off | LLMNR, NetBIOS and mDNS in both directions; printers and shares found by such a name need their address |
| Failed sign-ins | On | ten in ten minutes from one address count as an attack; read from the Security log, which has them only if Windows audits logon failures |

## Map

![Map](../images/settings-map.png)

| | Default | |
| --- | --- | --- |
| Precise location (city) | Off | cities instead of countries, needs the *Cities* download |
| Router names | On | asks the DNS server for the names of routers, many contain a city |
| Map detail (hops) | 0 | stops drawn on the way to each destination |
| Home location | Cloudflare | where the arcs start: the first public router towards this address, an address of your own, or a country |

## Data

![Data](../images/settings-data.png)

### Downloads

| | Size | Source |
| --- | --- | --- |
| Countries | about 5 MB | DB-IP.com |
| Cities | about 85 MB | DB-IP.com |
| Device makers | a few MB | IEEE |

None of these comes by itself. The license opens first, and **Download** works once you scrolled to its end.

### Log

| | Default | |
| --- | --- | --- |
| Keep log (days) | 7 | 1 to 365 |
| Write log files | Off | daily text files in `data\logs` as well |

### Profile and removal

**Export** saves the rules, the settings, the quotas, the DNS lists, the address lists and the allowed addresses to a text file, **Import** adds them to the present ones and overwrites the ones that match. Rules with an expiry are left out.

```
block_outbound=1
block_inbound=1
allow	out	C:\Program Files\Mozilla Firefox\firefox.exe
block	both	service:DiagTrack
block	in	*	*	10.0.0.0/8	*
port	445	tcp	block	-
except	allow	C:\Tools\nas.exe
```

The columns are separated by tabs: action, direction, program, then protocol, addresses and ports if needed. A line that makes no sense is skipped.

**Remove FireBrick...** deletes the filters, the startup task and the whole `data` folder, rules included. The exe remains.

### DNS cache

These show when Cache is on, on the DNS page.

| | Default | |
| --- | --- | --- |
| Own DNS server | Off | FireBrick answers instead of the cache of Windows; Blocking turns it on in any case |
| Force cache | Fresh | *Fresh* asks again as soon as a name expires; 1 hour, 6 hours and 1 day hold the old answer that long, and need the own server |
| Minimum lookups | 5 | after this many lookups a name is kept ready |

With a fixed time a site that moved to another address may not open until the time is over.

### DNS blocking

| | Default | |
| --- | --- | --- |
| Update lists | 1 day | never, daily, or less often |

## General

![General](../images/settings-general.png)

| | Default | |
| --- | --- | --- |
| Language | System | 24 languages |
| Theme | System | Dark, Light, Flame On, Heat Wave |
| Compact side menu | Off | icons only |
| Start with system | Off | starts at sign-in, in the tray, without a UAC prompt |
| Check for updates | On, 1 week | asks GitHub; installs only when you press Update on the About page |
| Sounds | | new program, network warning, ban; MP3 and WAV files in `data\sounds` are offered too |
