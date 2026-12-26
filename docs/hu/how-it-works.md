# Működés

[Tartalom](README.md) · [Védelem](protection.md) · [In English](../en/how-it-works.md)

## Első indítás

Egyetlen fájlt kell letölteni, a `firebrick.exe`-t. Olyan mappába tedd, ahol maradhat: egy `data` mappát hoz létre maga mellett, és oda tölti le a GitHubról a nyelveket, témákat, hangokat, licenceket és szótárakat.

Minden induláskor lezárja a fájljait a rendszergazdai jog nélküli programok elől: a `data` mappát és az exét, a teljes mappát pedig akkor, ha más nincs benne. Saját témát ezután rendszergazdai joggal lehet odamásolni.

![Első indítás](../images/first-start.png)

Rendszergazdai jog kell hozzá. A szűrés addig ki van kapcsolva, amíg az Áttekintés lapon meg nem nyomod a **Be** gombot.

## Szűrés

A FireBrick közvetlenül a Windows Filtering Platformba teszi a szabályait, abba a rétegbe, amelyre a Windows tűzfala is épül. Driver nincs.

A szűrők addig élnek, amíg a program fut. Kilépés, összeomlás, Feladat befejezése: abban a pillanatban mind eltűnik. Tartós szűrőt a FireBrick nem hagy a Windowsban, kivéve a rendszerindítási védelmet, ha azt a beállításokban bekapcsolod.

Amíg a FireBrick szűr, és a *Bejövő tiltása alapból* be van kapcsolva, a Windows tűzfala ki van kapcsolva, különben mindkettő kérdezne és tiltana, egymáson keresztül. A korábbi állapotát profilonként elmenti, és visszaállítja a szűrés leállításakor, kilépéskor és összeomlás után is. Az utóbbiról egy második, apró `firebrick.exe` folyamat gondoskodik. Ha a fő program meghalt, ablakban szól is.

## Mi marad nyitva

Ezek szabály nélkül is átmennek:

- a loopback, hogy a gép programjai egymással beszélhessenek
- a DHCP, nélküle nem lenne IP-cím
- a Windows saját névfeloldójának DNS-kérései, és bármely programé a gépen beállított DNS-kiszolgálók felé; az 53-as port más címre szabályt kér
- a kimenő ping és útvonalkövetés

A bejövő pingre nincs válasz, és a zárt portok is hallgatnak.

## Melyik szabály nyer

A legerősebbtől lefelé:

1. az automatikus védelem által vagy kézzel kitiltott cím
2. a fent felsorolt nyitott forgalom; a DNS enged az 53-as portot tiltó portszabálynak
3. egy címlistán lévő cím
4. a portszabály kivétele
5. a tiltó portszabály
6. egy program szabálya, ha címre vagy portra szűkül
7. egy program szűkítés nélküli szabálya
8. a minden programra szóló szabály és az engedélyező portszabály
9. az alap: kifelé tilt, befelé tilt

Azonos szinten a tiltás nyer. A VPN-adapterhez vagy a helyi hálózathoz kötött program ezt semmivel nem kerülheti meg, DNS-sel sem.

## Bezárás és kilépés

Az X csak elrejti az ablakot, a szűrés a tálcáról megy tovább. A **Kilépés** a tálcaikon menüjében van, ugyanitt kapcsolható a szűrés és a zárlat, és innen indul a frissítés keresése. Az ikon színe az állapot: zöld lánggal szűr, pirosan, láng nélkül nem.

## Fájlok

Minden az exe mellett van.

| | |
| --- | --- |
| `data\firebrick.db` | szabályok, beállítások, statisztika, napló |
| `data\logs` | mikor állt le a FireBrick, milyen kilépési kóddal (`exit.log`); napi szöveges naplók, ha bekapcsoltad |
| `data\langs`, `data\themes`, `data\sounds` | sima fájlok, sajátot is tehetsz ide |
| `data\countries`, `data\cities` | GeoIP-adat, ha letöltötted |
| `data\dnslists`, `data\iplists` | a DNS tiltólistái és a címlisták |
| `data\definitions`, `data\ports`, `data\licenses` | a FireBrick saját adatai; ha hiányoznak, újra letölti őket. Az eszközgyártók is itt vannak, ha letöltötted |
| `data\cache` | ikonokból készült képek, törölhető |

Menteni csak a `firebrick.db`-t és a saját fájljaidat érdemes.

Költöztetéshez lépj ki, és vidd át az egész mappát. Ha a rendszerrel indul, nyisd meg egyszer az új helyéről, és az indítófeladat követi.

## Linux

Ubuntu és Debian, 64 bit. A csomag egy systemd-szolgáltatást telepít, a `firebrick.service`-t: ez rootként fut, és mindent ez végez, az ablak csak megmutatja. Az ablakot a `sudo` csoport tagjai jelszó nélkül megnyithatják, más nem.

```sh
sudo apt install ./firebrick_amd64.deb
```

A szűrés az nftables és az NFQUEUE dolga, saját táblákban. A többi tűzfal marad, ahogy volt, és egy csomagnak mindegyiken át kell jutnia. A szolgáltatás leállásakor a táblák eltűnnek.

Ha a *Bejövő tiltása alapból* be van kapcsolva, a más gépről jövő SSH-hoz is szabály kell. Olyan gépen, amelyet csak így érsz el, ezt a bekapcsolás előtt vedd fel.

Amíg nincs nyitott ablak, kérdés sincs, az új program tiltva marad.

| | |
| --- | --- |
| `/var/lib/firebrick` | szabályok, beállítások, statisztika, napló, letöltött adatok |
| `/usr/share/firebrick` | nyelvek, témák, hangok, szótárak |

Linuxon nincs: játék mód, sikertelen bejelentkezések, rendszerindítási védelem, a rendszer saját forgalmi előzményei.

Ha nincs hálózat, és az ablak sem segít:

```sh
sudo systemctl stop firebrick
```

A `sudo apt remove firebrick` meghagyja a szabályokat és a beállításokat, a `sudo apt purge firebrick` törli őket.
