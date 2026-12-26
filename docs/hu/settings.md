# Beállítások

[Tartalom](README.md) · [Hálózat](network.md) · [Hibaelhárítás](troubleshooting.md) · [In English](../en/settings.md)

[Védelem](#védelem) · [Észlelés](#észlelés-1) · [Térkép](#térkép) · [Adat](#adat) · [Általános](#általános)

Minden módosítás azonnal él. Ha az egér megáll egy soron, megjelenik a leírása.

## Védelem

![Védelem](../images/settings-protection.png)

### Korlátok

| | Alapérték | |
| --- | --- | --- |
| TCP / perc | 100 | ennyi kísérlet egy címről egy perc alatt, fölötte elárasztás |
| UDP / perc | 100 | ugyanez UDP-re |
| Egyéb / perc | 100 | ugyanez ICMP-re és a többire |
| Tiltás (perc) | 60 | meddig tart egy kitiltás |

### Észlelés

| | Alapérték | |
| --- | --- | --- |
| Portok | 10 | ennyi különböző zárt port próbálgatása már portszkennelés |
| Szkennelési ablak (s) | 60 | ennyi időn belül |
| Próbálkozások | 15 | ennyi kísérlet ugyanazon a porton már jelszótörésnek számít |
| Próbálkozási ablak (s) | 60 | ennyi időn belül |

### Alapértékek

| | Alapérték | |
| --- | --- | --- |
| Kimenő tiltása alapból | Be | a szabály nélküli program előbb kérdez; Ki állásban kiengedi |
| Bejövő tiltása alapból | Be | szabály nélkül semmi nem jön be; Ki állásban ez a Windows tűzfalára marad |
| Védelem rendszerindításkor | Ki | a Windows hálózatának indulásától a szűrőszolgáltatása indulásáig mindent tilt |

### Ellenőrzések

| | Alapérték | |
| --- | --- | --- |
| Megváltozott program ellenőrzése | Ki | újra kérdez, ha egy engedélyezett program fájlját kicserélték, és más írta alá |
| Véletlen kattintás védelme | Be, 250 ms | az Engedélyez és a Tilt csak ezután jelenik meg; 1 és 5 másodperc is lehet |
| Játék mód | Be | lásd [Játék mód](protection.md#játék-mód) |

### Zárlat

| | Alapérték | |
| --- | --- | --- |
| Hard zárlat | Ki | a zárlat a hálózati adaptereket is letiltja |
| Zárlat adapterei | Mind | minden fizikai adapter, vagy csak amin internet van |

Az adapterek kilépés, összeomlás és újraindítás után is tiltva maradnak. Akkor kapcsolnak vissza, ha a zárlat véget ér, ha ezt kikapcsolod, vagy ha a FireBricket eltávolítod.

### Hol

Az *Ez a hálózat* sor mondja meg, hogy a gép mostani hálózata otthoni vagy nyilvános. A FireBrick a router MAC-címéről ismeri fel. Az ismeretlen hálózat nyilvános. A szabályok a kettő egyikére szűkíthetők.

## Észlelés

![Észlelés](../images/settings-detection.png)

### Programok

| | Alapérték | |
| --- | --- | --- |
| Hazatelefonálás figyelése | Be | aláíratlan program vagy szkriptfuttató, amelyik legalább tízszer, egyenletes időközönként kapcsolódik ugyanahhoz a címhez, pár másodperctől két óráig |
| Szokatlan feltöltés | 500 MB | egy óra alatt ennél több, és ötszöröse annak, amit a program az elmúlt két hét bármelyik órájában küldött; egy percen belül megnézi, amint ennek a negyede felment |
| Gyanús DNS figyelése | Be | tíz percen belül 40 hosszú, véletlenszerű név egy domain alatt, vagy 25 nem létező domain |

Ezek értesítést küldenek, tiltani nem tiltanak. Ha egy program nagyjából egytizednél jobban változtatja az időközöket, vagy böngészőn át kommunikál, rejtve marad. Hosszú véletlen neveket a vírusirtók és egyes CDN-ek is használnak.

### Automatikus védelem

| | Alapérték | |
| --- | --- | --- |
| DNS- és HTTPS-manipuláció ellenőrzése | Ki | induláskor és hálózatváltáskor ismert neveket kérdez le, és megnéz egy tanúsítványt; a `one.one.one.one` címhez kapcsolódik |
| Helyi névkeresés tiltása | Ki | LLMNR, NetBIOS és mDNS mindkét irányban; az ilyen névvel elért nyomtatóhoz és megosztáshoz a címe kell |
| Sikertelen bejelentkezések | Be | tíz perc alatt tíz egy címről már támadás; a Biztonsági naplóból olvassa, abban pedig csak akkor van benne, ha a Windows naplózza a sikertelen belépést |

## Térkép

![Térkép](../images/settings-map.png)

| | Alapérték | |
| --- | --- | --- |
| Pontos hely (város) | Ki | országok helyett városok, a *Városok* letöltése kell hozzá |
| Routernevek | Be | a DNS-szervertől kérdezi a routerek nevét, sokban benne van a város |
| Térkép részletesség (hopok) | 0 | ennyi megállót rajzol a célok felé vezető úton |
| Saját hely | Cloudflare | innen indulnak az ívek: az első nyilvános router e cím felé, egy saját cím, vagy egy ország |

## Adat

![Adat](../images/settings-data.png)

### Letöltések

| | Méret | Forrás |
| --- | --- | --- |
| Országok | kb. 5 MB | DB-IP.com |
| Városok | kb. 85 MB | DB-IP.com |
| Eszközgyártók | néhány MB | IEEE |

Magától egyik sem töltődik le. Előbb a licenc nyílik meg, és a **Letöltés** akkor él, ha a végéig görgettél.

### Napló

| | Alapérték | |
| --- | --- | --- |
| Napló megőrzése (nap) | 7 | 1 és 365 között |
| Naplófájlok írása | Ki | napi szövegfájl is készül a `data\logs` mappában |

### Profil és eltávolítás

Az **Exportálás** szövegfájlba menti a szabályokat, a beállításokat, a kvótákat, a DNS-listákat, a címlistákat és az engedélyezett címeket, az **Importálás** hozzáadja őket a meglévőkhöz, az egyezőket felülírja. A lejáró szabályok kimaradnak.

```
block_outbound=1
block_inbound=1
allow	out	C:\Program Files\Mozilla Firefox\firefox.exe
block	both	service:DiagTrack
block	in	*	*	10.0.0.0/8	*
port	445	tcp	block	-
except	allow	C:\Tools\nas.exe
```

Az oszlopokat tabulátor választja el: művelet, irány, program, utána szükség szerint protokoll, címek és portok. Az értelmetlen sort kihagyja.

A **FireBrick eltávolítása...** törli a szűrőket, az indítófeladatot és az egész `data` mappát, a szabályokkal együtt. Az exe megmarad.

### DNS-gyorsítótár

Ezek a sorok akkor látszanak, ha a DNS lapon be van kapcsolva a Gyorsítótár.

| | Alapérték | |
| --- | --- | --- |
| Saját DNS szerver | Ki | a Windows gyorsítótára helyett a FireBrick válaszol; a Tiltás mindenképp bekapcsolja |
| Gyorsítótár kényszerítése | Friss | a *Friss* a név lejáratakor rögtön újrakérdez; 1 óra, 6 óra és 1 nap esetén addig a régi választ tartja, ehhez kell a saját szerver |
| Legkevesebb lekérdezés | 5 | ennyi lekérdezés után tart egy nevet készenlétben |

Fix időnél egy másik címre költözött oldal addig nem biztos, hogy megnyílik.

### DNS-tiltás

| | Alapérték | |
| --- | --- | --- |
| Listák frissítése | 1 nap | soha, naponta, vagy ritkábban |

## Általános

![Általános](../images/settings-general.png)

| | Alapérték | |
| --- | --- | --- |
| Nyelv | Rendszer | 24 nyelv |
| Téma | Rendszer | Sötét, Világos, Flame On, Heat Wave |
| Kompakt oldalmenü | Ki | csak ikonok |
| Indítás a rendszerrel | Ki | bejelentkezéskor indul, a tálcára, UAC-kérdés nélkül |
| Frissítés keresése | Be, 1 hét | a GitHubot kérdezi; telepíteni csak a Névjegy lapon, gombnyomásra telepít |
| Hangok | | új program, hálózati figyelmeztetés, kitiltás; a `data\sounds` mappába tett MP3 és WAV is választható |
