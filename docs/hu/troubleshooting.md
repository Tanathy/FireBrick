# Hibaelhárítás

[Tartalom](README.md) · [Beállítások](settings.md) · [Működés](how-it-works.md) · [In English](../en/troubleshooting.md)

A parancsokat rendszergazdaként nyitott PowerShell-ablakba kell írni.

## Nincs hálózat

Kapcsold **Ki** a FireBricket az Áttekintés lapon vagy a tálcamenüből. Ha az ablak nem reagál, állíts le minden `firebrick.exe`-t a Feladatkezelőben. Ezt egyetlen szűrő sem éli túl.

- Most már megy: egy szabály volt útban. Kapcsold vissza, és nézd meg a **Napló** *Tiltott* fülét, vagy a **Programok, Forgalom** fülön a program piros sorait.
- Még mindig semmi: folytasd lent a Windows tűzfalával, a DNS-sel és az adapterekkel. Ha azok rendben vannak, a hiba nem a FireBrickben van.

Zárlatból csak a Be vagy a Ki visz ki. Az újraindítás nem.

## Egy programnak nincs hálózata

- A sora a **Programok** lapon Tilt álláson van, *Kvóta betelt* áll rajta, vagy piros a VPN neve.
- A portja tiltott a **Portok** lapon. A portszabály erősebb a program sajátjánál.
- Segédprogramot használ, amelynek más az exéje. A **Napló** megmondja, melyik az.
- Frissítéskor új mappába került. A szabály a teljes útvonalhoz tartozik, ezért az új példány újra kérdez.
- Szerver, vagy te indítasz rajta játékot: állítsd az *Irányt* a *Mindkettő* értékre.

Ha a kérdező ablakban tévedésből tiltottad le, a listában váltsd a szót Engedélyezre.

## Nem jön kérdés

Zárlatban, a **Portok** lapon tiltott portnál és kikapcsolt *Kimenő tiltása alapból* mellett nincs kérdés. Az is lehet, hogy a programnak már van szabálya.

## A Windows tűzfal visszakapcsolása

A FireBrick leálláskor megteszi. Összeomlás után a második, kis folyamat csinálja, ha pedig azt is kilőtték, a FireBrick következő indulása. Kézzel:

```powershell
netsh advfirewall set allprofiles state on
```

Ha a Windows tűzfala a FireBrick előtt is ki volt kapcsolva, úgy is marad.

## Az oldalak nem nyílnak meg, de a címek válaszolnak

Az adapter DNS-e talán még a FireBrickre mutat, amely nem tudta visszavenni. Indítsd el a FireBricket, és lépj ki belőle, ez rendbe teszi. Kézzel, a saját adaptered nevével:

```powershell
Get-DnsClientServerAddress
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ResetServerAddresses
```

Ez automatikus DNS-re állítja az adaptert. Ha fix szervered volt, írd be újra.

Ha csak egyetlen oldal hiányzik, keresd meg a **DNS** lap *Tiltott* fülén, és ott engedélyezd.

## Eltűnt a hálózati adapter

Hard zárlat tiltotta le. Vess véget a zárlatnak a FireBrickben. FireBrick nélkül az Eszközkezelőben engedélyezhető, vagy így:

```powershell
Get-NetAdapter
Enable-NetAdapter -Name "Ethernet"
```

## A FireBrick váratlanul leállt

A szűrői eltűntek, és amíg újra nem indítod, a Windows tűzfala védi a gépet. A `data\logs\exit.log` fájlban ott az idő és a kilépési kód. Nyiss egy [hibajegyet](https://github.com/Tanathy/FireBrick/issues) ezzel a sorral.

## „Szabályvédelem” és „Hálózati figyelmeztetés”

*Szabályvédelem*: valami törölte a FireBrick szűrőit, vagy a sajátját tette föléjük. A törölteket visszateszi. Ha ez nem marad abba, a FireBrick feladja a visszaállítást, és szól. Többnyire egy másik tűzfal vagy VPN-kliens áll mögötte.

*Hálózati figyelmeztetés*: ugyanazon a hálózaton megváltozott a router MAC-címe, az átjáró vagy a DNS-szerver. Egy új router vagy egy átállított beállítás is pont így néz ki, tehát előbb gondold végig, mihez nyúltál utoljára, és csak azután gyanakodj támadásra.

## Vírusirtó és SmartScreen

Az exe nincs aláírva, ezért az első indításkor a SmartScreen rákérdez, és néhány vírusirtónak sem tetszik. A kiadott fájl mérete és SHA-256 értéke a [manifest.txt](https://github.com/Tanathy/FireBrick/blob/main/releases/win-x64/manifest.txt) fájlban van:

```powershell
Get-FileHash .\firebrick.exe
```

## Az első indítás nem sikerül

A fájlok a `raw.githubusercontent.com` címről jönnek. Az ablak kiírja, mi volt a baj, és van rajta **Retry** gomb.

## Tiszta lap

Lépj ki, nevezd át a `data\firebrick.db` fájlt, és indítsd újra. A szabályok és a beállítások ebben vannak. Ha a szabályokra még szükség lesz, előbb exportáld őket.

## Eltávolítás

**Beállítások, Adat, FireBrick eltávolítása...**, utána törölhető a mappa.

Ha az exe már nincs meg, egy indítófeladat maradhatott utána:

```powershell
schtasks /Delete /TN FireBrick /F
```
