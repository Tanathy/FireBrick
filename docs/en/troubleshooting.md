# Troubleshooting

[Contents](README.md) · [Settings](settings.md) · [How it works](how-it-works.md) · [Magyarul](../hu/troubleshooting.md)

The commands go into a PowerShell window opened as administrator.

## There is no network

Switch FireBrick **Off** on the Overview page, or from the tray menu. If the window does not react, end every `firebrick.exe` in Task Manager. No filter survives that.

- Works now: a rule was in the way. Switch back on and look at the *Blocked* tab of the **Log**, or at the red rows of the program under **Programs, Usage**.
- Still nothing: go on with Windows Firewall, DNS and the adapters below. If those are fine, it is not FireBrick.

If you are in Lockdown, only On or Off ends it. Restarting does not.

## One program has no network

- Its row under **Programs** is on Block, says *Quota reached*, or has a red VPN name.
- Its port is blocked under **Ports**. A port rule is stronger than the program's own.
- It uses a helper with another exe. The **Log** tells which one.
- It was updated into a new folder. The rule belongs to the full path, so the new one asks again.
- It is a server or a game host: set *Direction* to *Both*.

Blocked by mistake in the question window: switch the word to Allow in the list.

## No question comes up

There is none in Lockdown, for a port blocked under **Ports**, or with *Block outbound by default* off. The program may also have a rule already.

## Switching Windows Firewall back on

FireBrick does it when it stops. After a crash the small second process does it, and if that was killed too, the next start of FireBrick. By hand:

```powershell
netsh advfirewall set allprofiles state on
```

If Windows Firewall was off before FireBrick, it is left off.

## Pages do not open, but addresses answer

The DNS of the adapter may still point at FireBrick, which was not there to take it back. Starting FireBrick once and exiting puts it right. By hand, with the name of your adapter:

```powershell
Get-DnsClientServerAddress
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ResetServerAddresses
```

That returns the adapter to automatic DNS. If you had a fixed server, enter it again.

If just one site is missing, look for it on the *Blocked* tab of the **DNS** page and allow it there.

## The network adapter is gone

It was switched off by a hard lockdown. End the lockdown in FireBrick. Without FireBrick, enable it in Device Manager, or:

```powershell
Get-NetAdapter
Enable-NetAdapter -Name "Ethernet"
```

## FireBrick stopped unexpectedly

Its filters are gone and Windows Firewall protects the PC until you restart it. `data\logs\exit.log` has the time and the exit code. Please open an [issue](https://github.com/Tanathy/FireBrick/issues) with that line.

## "Rule protection" and "Network warning"

*Rule protection*: something deleted FireBrick's filters or put its own above them. Deleted ones are restored. If it goes on, FireBrick stops restoring and says so. Usually another firewall or a VPN client is behind it.

*Network warning*: the router's MAC address, the gateway or the DNS server changed on the same network. A new router or a changed setting looks the same, so think about what you did last before you suspect an attack.

## Antivirus and SmartScreen

The exe is not signed, so SmartScreen asks on the first start and some antivirus programs do not like it. The size and the SHA-256 of the released file are in [manifest.txt](https://github.com/Tanathy/FireBrick/blob/main/releases/win-x64/manifest.txt):

```powershell
Get-FileHash .\firebrick.exe
```

## The first start fails

The files come from `raw.githubusercontent.com`. The window writes what went wrong and has a **Retry**.

## Starting over

Exit, rename `data\firebrick.db`, start again. The rules and the settings are in that file. If you want the rules back, export them first.

## Removing it

**Settings, Data, Remove FireBrick...**, then delete the folder.

If the exe is already gone, one startup task may be left:

```powershell
schtasks /Delete /TN FireBrick /F
```
