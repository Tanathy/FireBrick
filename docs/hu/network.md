# Hálózat

[Tartalom](README.md) · [Védelem](protection.md) · [Beállítások](settings.md) · [In English](../en/network.md)

[Forgalom](#forgalom) · [Világtérkép](#világtérkép) · [App Sniff](#app-sniff) · [Eszközök](#eszközök) · [Wi-Fi](#wi-fi) · [DNS](#dns) · [Napló](#napló)

Az országok az *Országok* letöltése után jelennek meg: [Beállítások, Adat](settings.md#letöltések).

A kereső minden lapon elnézi az elgépelést. Idézőjelben pontos: `"1.1.1.1"`. Az oszlopok a fejlécükre kattintva rendezhetők.

## Forgalom

![Forgalom](../images/traffic.png)

Programonként a fogadott és küldött adat egy órára, egy napra, 7 vagy 30 napra. Az **Előzmények importálása** beolvassa, amit a Windows az elmúlt hetekben a programokról gyűjtött, így a lap az első napon sem üres.

A részletek idővel kopnak: a percek két napig, az órák két hétig maradnak meg, utána már csak a napok.

## Világtérkép

![Világtérkép](../images/map.png)

A zöld ív kapcsolat, a piros tiltott próbálkozás. Országra, pontra vagy ívre kattintva látszanak a mögötte álló programok. Húzással mozgatható, görgővel nagyítható.

Az **Élő nézet** minden új kapcsolatnál egy pöttyöt futtat végig az íven.

![Útvonal](../images/route.png)

Az útvonal az odáig vezető routereket sorolja fel a válaszidejükkel. Csak kérésre fut.

A helyek adatbázisból jönnek, és sok közülük csak közelítő. CDN-nél a legközelebbi szerver látszik, nem a cég székhelye, VPN-nél pedig a VPN kilépő pontja.

## App Sniff

![App Sniff](../images/sniff.png)

Egy program nyitott kapcsolatai: host, cím, ország, port, forgalom. A kék *Új* olyan címet jelöl, amely korábban nem fordult elő.

A hostnevek a gép által kapott DNS-válaszokból jönnek. Ha ilyen nem volt, csak a cím látszik.

## Eszközök

![Eszközök](../images/devices.png)

A **Felderítés** (Scan) végigmegy a helyi hálózaton, és minden eszköztől megkérdezi, micsoda. A hálózat többi tűzfala ezt portszkennelésnek látja. Nélküle is bővül a lista abból, amit a Windows már tud, forgalom nélkül.

Az első felderítés után felbukkanó eszköz *Új* jelölést kap. A kérdőjeles típus csak tipp, a panelen beállítható a helyes. A gyártók nevéhez külön letöltés kell, ez a **Gyártók letöltése**.

![Eszköztérkép](../images/devices-map.png)

A **Tilt** a beállított tiltási időre kitiltja az eszközt.

## Wi-Fi

![Wi-Fi](../images/wifi.png)

A környék hálózatai a csatornáikon. A tiéd kék. Amíg a lap nyitva van, 30 másodpercenként néz körül.

A távolság a jelerősségből becsült érték. Ha az egyiket pontosan tudod, írd be, és a többi is ahhoz igazodik. Az *Eszközök* és a *Foglalt* oszlop csak akkor van kitöltve, ha a router közli.

Értesítést kapsz, ha ismeretlen adó használja a hálózatod nevét, vagy gyengébb titkosítással használja, és akkor is, ha nyílt vagy rosszul titkosított hálózatra csatlakozol.

Ha a Windowsban tiltva van a helyhozzáférés, a Windows nem adja ki a listát.

## DNS

![DNS](../images/dns.png)

Milyen neveket keresett a gép, melyik program kérte, hányszor. A saját biztonságos DNS-t használó böngésző megkerüli a rendszert, ezért a nevei innen hiányoznak, és a tiltás sem éri el. Ha ezekre is szükséged van, kapcsold ki a böngészőben a biztonságos DNS-t.

A **Gyorsítótár** készenlétben tartja a leggyakrabban használt neveket.

A **Tiltás** egy DNS-szervert indít a FireBrickben, csak ennek a gépnek, a `127.0.0.1` címen. Az adapter beállításában a hálózat saját szervere elé kerül, az a második helyen marad. A FireBrick csak a hálózat saját szerverét kérdezi, mást nem. Kilépéskor visszaáll az eredeti beállítás. Ha a gépen már fut másik DNS-szerver, vagy a hálózaton titkosított a DNS, a FireBrick nem nyúl hozzá, és szól.

![Listák](../images/dns-lists.png)

Lista nincs mellékelve. A *Lista címe* mezőbe egy lista `https` címét kell beilleszteni: a hosts fájl, a sima domainlista, az adblock és a dnsmasq formátum is jó. A lista GitHub-oldalának címe is megfelel.

A *Domainek* fülön sajátot engedélyezhetsz vagy tilthatsz, az aldomainjeivel együtt. Ezek megelőzik a listákat.

## Napló

![Napló](../images/log.png)

Engedélyezett és tiltott kapcsolatok, ugyanarra a programra és címre percenként egy sor, darabszámmal. Hét napig marad meg, ez állítható. A **Frissítés** hozza be a legújabb sorokat.
