# Network

[Contents](README.md) · [Protection](protection.md) · [Settings](settings.md) · [Magyarul](../hu/network.md)

[Traffic](#traffic) · [World Map](#world-map) · [App Sniff](#app-sniff) · [Devices](#devices) · [Wi-Fi](#wi-fi) · [DNS](#dns) · [Log](#log)

Countries appear after the *Countries* download, under [Settings, Data](settings.md#downloads).

Search forgives typos on every page. In quotes it is exact: `"1.1.1.1"`. Click a column header to sort.

## Traffic

![Traffic](../images/traffic.png)

Received and sent data for each program, over an hour, a day, 7 or 30 days. **Import history** reads what Windows has collected about its programs in the past weeks, so the page is not empty on the first day.

Details fade with age: minutes are kept for two days, hours for two weeks, after that only days.

## World Map

![World Map](../images/map.png)

Green arcs are connections, red ones were blocked. Click a country, a dot or an arc for the programs behind it. Drag to move, wheel to zoom.

**Show Live** runs a dot along the arc for every new connection.

![Route](../images/route.png)

A route lists the routers on the way with their answer times. It only runs when you ask for it.

The places come from a database and many of them are approximate. For a CDN the map shows the nearest server and not where the company is, with a VPN the exit of the VPN.

## App Sniff

![App Sniff](../images/sniff.png)

The open connections of one program: host, address, country, port, traffic. A blue *New* marks an address that was not seen before.

Host names come from the DNS answers the PC got. Without one only the address is shown.

## Devices

![Devices](../images/devices.png)

**Scan** goes through the local network and asks every device what it is. To other firewalls on the network that looks like a port scan. Without it the list still grows from what Windows already knows, sending nothing.

Devices that turn up after the first scan are marked *New*. A type with a question mark is a guess, you can set the right one in the panel. Maker names need a download of their own, **Get makers**.

![Device map](../images/devices-map.png)

**Block** bans the device for the ban time set in the settings.

## Wi-Fi

![Wi-Fi](../images/wifi.png)

The networks around, over their channels. Yours is blue. Looks again every 30 seconds while the page is open.

The distance is an estimate from the signal. If you know the real distance of one, type it in and all the others are tuned to it. *Devices* and *Busy* are only there if the router tells them.

There is a notification when an unknown transmitter uses the name of your network, or uses it with weaker security, and when you connect to a network that is open or badly encrypted.

Windows hides the list if its location access is off.

## DNS

![DNS](../images/dns.png)

What the PC looked up, by which program, how many times. A browser with its own secure DNS asks past the system, so its names are missing here and blocking does not reach it. Switch secure DNS off in the browser if you want them.

**Cache** keeps the most used names ready.

**Blocking** starts a DNS server inside FireBrick, for this PC only, at `127.0.0.1`. It goes in front of the network's own server in the adapter settings, and that one stays in second place. FireBrick asks nobody but the network's own server. The original settings come back on exit. If another DNS server runs on this PC already, or DNS is encrypted on the network, FireBrick leaves it alone and tells you.

![Lists](../images/dns-lists.png)

No lists are included. Paste the `https` address of one into *List address*: hosts files, plain domain lists, adblock and dnsmasq formats work. A GitHub page of a list works too.

On *Domains* you can allow or block your own, subdomains included. These go before the lists.

## Log

![Log](../images/log.png)

Allowed and blocked connections, one row a minute for the same program and address, with a count. Kept for 7 days unless you change it. **Refresh** brings the newest rows.
