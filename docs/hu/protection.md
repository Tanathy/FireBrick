# Védelem

[Tartalom](README.md) · [Működés](how-it-works.md) · [Hálózat](network.md) · [In English](../en/protection.md)

[Áttekintés](#áttekintés) · [A kérdező ablak](#a-kérdező-ablak) · [Játék mód](#játék-mód) · [Programok](#programok) · [Automatikus védelem](#automatikus-védelem) · [Portok](#portok)

## Áttekintés

![Áttekintés](../images/overview.png)

**Be**: szűr. **Ki**: visszaadja a gépet a Windows tűzfalának. A logóra kattintva ugyanez történik.

Alatta az élő kapcsolatok és hostok, a ma engedélyezett és tiltott kapcsolatok, az elmúlt 24 óra forgalma, a szabályok és a kitiltott címek száma. A grafikonon az egér alatti óra értéke is leolvasható.

### Zárlat

![Zárlat](../images/lockdown.png)

A loopback kivételével minden tiltva, a DNS és a DHCP is, a nyitott kapcsolatok pedig megszakadnak. Közben nincs kérdés. Újraindítás után is érvényben van, attól fogva, hogy a FireBrick elindult. A Be gombbal vagy a tálcamenüből lehet véget vetni neki.

A *Hard zárlat* beállítás a hálózati adaptereket is letiltja.

## A kérdező ablak

![Új kapcsolat](../images/question.png)

Akkor jön elő, ha egy szabály nélküli program kapcsolódni akar. Amíg nem döntesz, a kapcsolat tiltva van.

| | |
| --- | --- |
| Elindította (Started by) | a program, amelyik elindította |
| Útvonal... (Path...) | teljes útvonal, verzió, és a program mappája |
| Megjegyezve (Remember) | az *Egyszer* nagyjából egy percig jó, a *Kilépésig* addig, amíg a FireBrick fut |
| Érvényes (Applies to) | minden címre, vagy csak arra, amelyik az ablakban áll |
| Hálózat (Network) | bármi, csak a helyi hálózat, vagy egy VPN-adapter; csak kimenő kapcsolatnál |

Ha több program is vár, a számuk a jobb felső sarokban van. A megnyílás utáni pillanatban még nincsenek gombok, lásd *Véletlen kattintás védelme* a [beállításoknál](settings.md#ellenőrzések).

Ha a *Megváltozott program ellenőrzése* be van kapcsolva, az ablak egy már engedélyezett programnál is előjön, ha a fájlját más aláírójúra cserélték. Mindkét aláírót kiírja.

Akkor is előjön, ha egy engedélyezett programot olyan indított el, amelyiknek nincs vele dolga, például a Word a PowerShellt. Az engedély fel van függesztve, amíg az a példány fut, a program többi futó példányára is. A párok a `data\definitions\parents.txt` fájlban vannak. Az indítást néhány századmásodperc alatt veszi észre, egy nagyon gyors kapcsolat addig kijuthat.

## Játék mód

Nincs kérdés, amíg egy játék kitölti a képernyőt. A játék, amit elindít, a mappájában lévő programok, valamint az ismert indítók és csalás elleni segédek a végéig kijutnak. Minden más új program tiltva marad. A játék után egy ablak sorolja fel mindkettőt, és ott szabály is készíthető belőlük.

A játékot a mappájáról (Steam, Epic, Xbox és hasonlók), az indítójáról vagy a motorja fájljairól ismeri fel. A listák a `data\definitions\games.txt` fájlban vannak. Csak Windowson működik.

## Programok

![Programok](../images/programs.png)

A szabályok, soronként egy. A jobb oldali szó váltja át a szabályt. A név és a kapcsoló között az áll, ami eltér a szokásostól: irány, port, hátralévő idő, VPN. A **Hozzáadás** futó programot, szolgáltatást, áruházi appot vagy fájlt vesz fel, vagy minden programra szóló szabályt készít.

A panelen minden módosítás azonnal él, Mentés gomb nincs. A beírt szöveg a mező elhagyásakor lép életbe.

| Szabályok (Rules) | |
| --- | --- |
| Irány | *Bejövő* szervernek, általad indított játéknak, fájlmegosztásnak kell |
| Protokoll | bármi, TCP, UDP, ICMP |
| Távoli | `1.2.3.4`, `10.0.0.0/8`, `1.2.3.4-1.2.3.9`, IPv6 is, vesszővel elválasztva; név is lehet: `www.example.com`, vagy `*.example.com` minden alatta lévőre |
| Portok | `443, 8000-8100`; kimenő szabálynál a túloldal portja |
| Hálózat | bármi, *Csak LAN*, vagy egy VPN-adapter |
| VPN-en kívül | kiválasztott VPN-nél: amit nélküle is elérhet, `LAN` vagy címek |
| Hol | bármely hálózaton, csak otthon, csak nyilvános hálózaton |
| Lejár | 1 óra, kilépésig, soha |

A VPN-hez kötött programnak egyáltalán nincs hálózata, amíg a VPN nem él, és a listában piros az adapter neve. Az adaptert a Windowsban látható nevéről ismeri fel.

### Név a szabályban

A Windows címekre szűr, ezért a FireBrick a DNS-válaszokból jegyzi meg a címeket, mindegyiket egy napig. Ha a saját DNS-szervere be van kapcsolva, a címet előbb engedi át, mint hogy a program megkapná a választ. Nélküle az első kapcsolat akár egy másodperccel megelőzheti, és egyszer elbukik. A saját biztonságos DNS-t használó böngésző lekérdezései nem látszanak, ott az ilyen szabály nem működik. Egy CDN címein sok oldal osztozik, ezek együtt jutnak át.

Ctrl, Shift és Ctrl+A több programot jelöl ki, ilyenkor a panel mindegyiket módosítja.

### Forgalom

![Forgalom](../images/usage.png)

A program elmúlt 24 órája és az elért hostok. A tiltott próbálkozások pirosak.

### Korlátok

![Korlátok](../images/limits.png)

A kvóta a küldött és fogadott adatot együtt számolja, napra, hétre vagy hónapra. Ha elfogy, értesítést kapsz, vagy a program a következő időszakig tiltva marad. A feltöltésnek van sebességkorlátja, a letöltésnek nincs: arra a Windowsban driver nélkül nincs eszköz.

## Automatikus védelem

![Automatikus védelem](../images/auto.png)

A bejövő kapcsolatokban három dolgot figyel: portszkennelést, ismételt próbálkozást egy porton és elárasztást. Ha az **Auto tiltás** be van kapcsolva, a címet egy órára kitiltja. Hogy mi számít támadásnak, és meddig tart a tiltás, a [Beállítások Védelem fülén](settings.md#korlátok) állítható.

A helyi hálózat címeit magától soha nem tiltja, azok csak megjelennek az *Észlelve* fülön, és te döntesz róluk. A routert és a DNS-szervert kézzel sem lehet kitiltani.

Az **Engedélyez** fehérlistára teszi a címet, onnantól nem figyeli. Portot ez nem nyit neki, ahhoz szabály kell. A `.local` nevű eszközök *mDNS-eszköz* néven tűnnek fel itt; ha engedélyezed, a nevük is működik.

Az **Útvonal** (Trace) a térképen kirajzolja az utat a címig.

### Listák

![Listák](../images/lists.png)

Mások által közzétett címlisták, alapból mind ki van kapcsolva. Az első letöltés előtt a licenc nyílik meg.

| | Alapból | |
| --- | --- | --- |
| FireHOL Level 1 | mindkét irány | bűnözői hálózatok, az utóbbi napok legaktívabb támadói |
| CyberCrime Tracker | mindkét irány | fertőzött gépeket irányító szerverek |
| FireHOL Level 2 | be | az elmúlt 48 óra támadói |
| FireHOL Level 3 | be | az elmúlt 30 nap, több téves riasztással |
| StopForumSpam | be | fórumspammerek |
| Tor-kilépők | be | a Tor-hálózat kilépőpontjai |

Az *Irány* mondja meg, merre tilt a lista. A *Ha listán van* azt, hogy mi történjen: a *Tilt* szó nélkül tilt, a *Kérdez* szintén tiltva tartja a címet, de feldobja a kérdező ablakot, engedélyezett programnál is. A frissítés naponta vagy hetente jön, egyszerre egy lista.

Egy cím még 10 napig marad, miután utoljára a listán volt. A lista minden programszabályt megelőz. Egy címre adott **Engedélyez** mindegyikről leveszi. A helyi hálózat címei kimaradnak. Csak IPv4, a forrásokban nincs más.

## Portok

![Portok](../images/ports.png)

Egy port vagy tartomány, egyszerre minden programnak. A keresőbe szám, tartomány vagy név is írható. Az ismertebb portoknak leírásuk van a kockázatokkal, a többinek a bejegyzett neve látszik.

A *Be* a saját géped portja, a *Ki* a túloldalé. A *Programok* azt jelenti, hogy nincs portszabály, minden program saját szabálya dönt. Tiltott portnál nincs kérdés, olyan programnál sem, amelynek még nincs szabálya.

A *Használatban* fül azt mutatja, mi van most nyitva, és kinél. A **Kivétel hozzáadása** egy programot a másik irányba enged.

Az *Elérhető* fülön ezek közül azok maradnak, amelyekhez a mostani szabályok szerint más gép is hozzáfér.

![Ütközések](../images/conflicts.png)

Az *Ütközések* fülön azok a szabályok vannak, amelyek ugyanarra a portra az ellenkezőjét mondják. Amíg egy kivétel el nem dönti, a tiltás él.

Az 53-as port kimenő tiltása a névfeloldást is leállítja.
