# Změny

## 0.22.0

- **Podlaha a stěny zvlášť:** každá má v úpravě místnosti svou část.
- **Velikost dlažby:** šířka a délka dlaždice od 10 do 200 cm.
- **Kachličky na stěnách:** celá stěna, nebo od podlahy do zvolené výšky, s vlastní barvou a velikostí. Pro všechny stěny i pro každou zvlášť, ve 2D i 3D.
- **Historie příchodů a odchodů** ukazuje jméno dveří, kterými osoba prošla.
- Při otočení nebo zrcadlení místnosti se barvy stěn otáčejí s ní.
- „Kde visí radar“ se jmenuje „Umístění radaru“.

## 0.21.2

- **Srozumitelnější stav:** zelená tečka znamená živá data z ESP32, červená, že se stránka teprve připojuje.
- Počty osob se ukážou, jen když jsou opravdu známé. Při načítání se skryjí, a když mlčí radar, je tam „Radar je offline“.

## 0.21.1

- **Jednodušší kalibrace:** vede na pět bodů, od třetího jde dokončit dřív. Místo čísel řekne jen, že je v pořádku, nebo který bod změřit znovu, a když to nejde líp, nechá uložit. Už neradí kontrolovat místo dveří ve výkresu.

## 0.21.0

- **Virtuální laserový kříž** (Upravit místnost, Nastavení radaru): od osoby vede čára ke každé stěně i se vzdáleností, menší kříž X a Y ukazuje, kam míří osy radaru. Ve 2D i 3D, při kalibraci se ukáže sám.
- **Přesnější kalibrace:** od pěti bodů srovná i radar, který visí trochu našikmo nebo měří kratší či delší vzdálenosti. Použije to, jen když pak body opravdu sedí líp.
- U každého bodu kalibrace je vidět, o kolik nesedí, a jde ho změřit znovu.
- Naměřené hodnoty se ukládají s kalibrací. Dosavadní kalibrace platí dál beze změny.
- **Rohy místnosti:** dosah radaru má u nejvzdálenějšího rohu rezervu.
- Natočení radaru je nově v části Nastavení radaru.

## 0.20.1

- **Kolik lidí se vejde:** u každého kusu, na kterém se sedí nebo leží, jde v úpravě místnosti zadat počet lidí. Prázdné pole ho určí samo podle druhu a rozměru.
- **Dva na jedné židli:** když na sezení vyjde víc lidí, než se tam vejde, ten nejvzdálenější se na mapě posadí na volné místo hned vedle svého bodu. Počet osob to nemění.
- **Vedle sebe, ne na sobě:** lidé na jednom gauči, lavici nebo posteli se kreslí vedle sebe.
- Kdo vstane od stolu, přejde k nejbližšímu okraji, ne zpátky k původní židli.
- Rozměr místnosti se ve 3D nekryje s dveřmi otevřenými ven.

## 0.20.0

- **Průchody nejsou prázdné:** za otevřenými dveřmi a průchody podlaha ve 3D plynule pokračuje a ztrácí se v mlze. Barva vychází ze zdí místnosti a při šeru ztmavne spolu s ní.
- **Názvy sousedních místností:** název dveří (Upravit místnost, dveře, Název) se ukáže za prahem, ve 2D i 3D.
- Obojí jde vypnout přepínačem **Sousední místnosti** pod mapou.
- **Přístup k sezení a rozměry místnosti** jsou vidět i ve 3D, dosud jen v pohledu shora.

## 0.19.3

- **Spolehlivější odchod dveřmi ve všech místnostech:** kdo odešel a radar po něm nechal stát bod u dveří, odečte se nejpozději za půl minuty. Dřív mohl zůstat započítaný, hlavně tam, kde je víc dveří blízko sebe.
- Platí to i pro toho, kdo zmizí za otevřenými dveřmi. Kdo stojí u dveří úplně bez hnutí, může se také odečíst a s prvním pohybem se vrátí.

## 0.19.2

- Místnosti drží svoje pořadí i po přepnutí radaru, mění se jen značka ◉ u té, kde radar visí.
- Pořadí si změníš v „Upravit místnost“ tlačítkem „Posunout v seznamu dopředu“.

## 0.19.1

- Místo radaru na mapě, které nastavíš rukou, už kalibrace nezmění. Srovná jen tečky osob a napíše, o kolik.
- „Posunout radar“ po kalibraci posune jen značku na mapě, kalibrace dál platí a není nutné ji opakovat.

## 0.19.0

- Radar jde přepnout do jiné místnosti: otevři ji a dej „Přepnout radar sem“. Dosavadní místnost zůstane uložená celá i s polohou a natočením radaru, kalibrací, zónami, citlivostí a ostatním nastavením. Po přepnutí zpátky se všechno vrátí.
- V místnosti, kde radar zrovna není, mapa ukazuje jeho místo jako „neaktivní radar“.
- Přepnutí přerušené výpadkem proudu se po startu samo dokončí.

## 0.18.2

- Oprava počítání osob: staré číslo, které radar nechal stát kousek od dveří, se už nezapočítá jako nový příchod, když se vedle něj někdo pohne.

## 0.18.1

- Oprava počítání osob: když někdo projde těsně kolem sedícího a radar jim prohodí čísla, sedící už nezmizí. Odečte se ten, kdo odešel.
- Kdo se vrátí dveřmi a radar mu nechá staré číslo, počítá se hned jako příchod.
- Sedící, kterému radar jen změnil číslo, se započítá po pár vteřinách místo minut.

## 0.18.0

- Okna mají volbu šířky rámu (tenký, běžný, široký) a vnitřní parapet, úzký nebo široký. Je vidět shora i ve 3D.
- 3D pohled má lupu s posuvníkem a procenty, je tak po ruce i při ukládání výchozího pohledu.
- U tlačítka kalibrace je vidět stav: zkalibrováno, po kalibraci ručně změněno, nebo nejspíš nesedí.

## 0.17.0

- Dveře i okna mají vlastní název. Typ dveří, směr otevírání a panty se volí zvlášť, přibyly posuvné dveře do pouzdra.
- Horní hrana dveří, otvoru i okna může být rovná, se zaoblenými rohy, nebo do oblouku.
- Okna mají barvu rámu a dělení na pole vedle sebe i nad sebou.
- Vybraný kus jde posouvat šipkami po 1 cm, se Shiftem po 10 cm, a jde zkopírovat se vším nastavením.
- Vzor podlahy jde otočit o 90°.
- Výchozí 3D pohled se ukládá přímo při prohlížení místnosti, ne v úpravách. Platí i pro Home Assistant.
- Nová kresba květin, keře a stromu. Kulatá židle má nohy pod sedákem a oblé opěradlo.
- Oprava: váza, truhlík, monitor a další malé věci nebyly v pohledu shora vidět.

## 0.16.0

- Vlastnosti nábytku i místnosti jsou v přehledných oddílech: Co to je, Vzhled, Velikost a umístění, Světlo a Home Assistant. Oddíly jdou sbalit.
- Uložit, Zrušit změny a Zpět jsou i nahoře a zůstávají vidět při posouvání stránky.
- 40 barev místo 12. Z toho 14 dřev s kresbou let, pro nábytek, dveře, podlahu i stěny, shora i ve 3D.

## 0.15.1

- Nábytek jde otočit dokola. Židle, křeslo, taburet i ostatní kusy si pamatují, kam jsou natočené, i po uložení. Tlačítko Natočit samo je zase srovná podle zdi a stolu.
- Nová volba Co s ním člověk dělá: sedí, leží, sedí a pak leží, obchází ho, nebo nic. Je i v místnostech bez radaru.
- Dlouhá příčka natočená u stěny jde uložit.

## 0.15.0

- Místnost nemusí být obdélník. Tlačítko Tvar stěn přidá tvar L, komín nebo stupačky, šikmou stěnu, zaoblený roh, oblý výstupek, výklenek, arkýř, sloup i příčku.
- Každý kus se dá přetáhnout, změnit tažením i napsat v metrech. Mapa ho ukazuje shora i ve 3D, také v Home Assistantu.
- Dveře, okna a nábytek drží i u nových stěn. Osoby se nekreslí do zdi a sloupy i příčky obcházejí.
- Záloha je bokem vpravo nahoře a obsahuje i pevné IP adresy. Při obnově se jejich nastavení zapíná zvlášť, samo se nezmění.

## 0.14.0

- Místnost má prostě šířku a délku, stejně s radarem i bez něj. Klepnutím na číslo u stěny ho přepíšeš přímo v mapě.
- Stěny jsou při úpravách zamčené, aby se nepohnuly omylem. Odemkne je tlačítko Změnit rozměry.
- Nábytek, dveře a okna u stěny se posunou s ní. Co se nevejde, mapa označí a zeptá se. K původním rozměrům se dá vrátit.
- Nové tlačítko Posunout radar: při tažení ukazuje vzdálenosti ke všem stěnám a jdou i napsat. Velikost místnosti, nábytek ani zóny se tím nepohnou.

## 0.13.3

- Oprava: přehled ESPHome otevřený přepínačem stránek neukazoval žádné hodnoty.

## 0.13.2

- Nový jednotný vzhled všech stránek, na mobilu i na počítači.
- Přehled ESPHome má přepínač stránek i na síti radaru.
- Oprava: na velkém monitoru byl pod mapou světlejší pruh.

## 0.13.1

- Oprava: po zapomenutí Wi-Fi a v novém zařízení hlásila stránka na síti radaru „Radar neodpovídá“ a místo mapy se otevírala jednoduchá stránka ESPHome.

## 0.13.0

- Nová stránka Síť v horním přepínači ukazuje, k čemu je radar připojený, sílu signálu a IP adresu.
- Radar jde přepojit k jiné Wi-Fi. Když se k ní nepřipojí, vrátí se sám k té předchozí.
- IP adresa může být z DHCP nebo ruční, zvlášť pro Wi-Fi a zvlášť pro kabel. Když na ruční adrese neodpovídá router, radar se vrátí k předchozímu nastavení.
- Tlačítko Zapomenout Wi-Fi smaže uloženou síť a zapne vlastní síť radaru.

## 0.12.3

- Oprava: instalace nové verze z Home Assistantu na radaru připojeném přes Wi-Fi hned skončila a nic se nestalo.

Když instalace z verze 0.12.1 nebo 0.12.2 neproběhne, restartuj radar, počkej minutu a zkus ji znovu.

## 0.12.2

- Mapa, diagnostika a stránka ESPHome mají nahoře stejný přepínač, takže se mezi nimi dá přecházet odkudkoli.
- Ze stránky s mapou zmizelo tlačítko Místnost je prázdná.
- Diagnostika ukazuje správnou verzi programu.
- Radar už nepřijme program od kohokoli v síti. Změnit ho jde jen aktualizací z GitHubu, přes USB, nebo na jeho nouzové síti. S tím zmizelo i tlačítko Safe Mode.

## 0.12.1

První veřejná verze programu.

- Wi-Fi se vybírá na vlastní stránce radaru, která se otevře hned po připojení k jeho nouzové síti.
- Jméno radaru i jeho nouzové sítě končí částí MAC adresy, takže jich může být v síti víc.
- Na přehledové stránce je tlačítko na mapu a diagnostiku.
- Nové verze nabídne Home Assistant v entitě Aktualizace programu. Kontrola běží po 6 hodinách nebo ručně tlačítkem.

`nexys-umbrela.factory.bin` je pro první nahrání přes USB, `nexys-umbrela.bin` pro aktualizaci.
