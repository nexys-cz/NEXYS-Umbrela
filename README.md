# NEXYS Umbrela

Program pro stropní radar NEXYS Umbrela (Seeed XIAO ESP32-S3 a HLK-LD6001A). Počítá osoby v místnosti a ukazuje je na mapě.

Doplněk pro Home Assistant s kartou mapy je v projektu [NEXYS-Umbrela-HA](https://github.com/nexys-cz/NEXYS-Umbrela-HA).

## První nahrání do prázdného ESP32

1. Z [posledního vydání](https://github.com/nexys-cz/NEXYS-Umbrela/releases/latest) stáhni `nexys-umbrela.factory.bin`.
2. Připoj ESP32 k počítači přes USB a v Chromu nebo Edge otevři [web.esphome.io](https://web.esphome.io).
3. Klepni na **Connect**, vyber zařízení, pak **Install** a zvol stažený soubor.

## Připojení k Wi-Fi

1. Radar bez Wi-Fi spustí vlastní síť `nexys-umbrela-` a konec své MAC adresy. Heslo je `12345678`.
2. Připoj se k ní telefonem. Stránka s výběrem sítě se nabídne sama, jinak otevři `http://192.168.4.1`.
3. Vyber svou Wi-Fi a zadej heslo.

Radar si síť pamatuje i po aktualizaci. S kabelem (W5500) se Wi-Fi nastavovat nemusí.

Když se radar ke své Wi-Fi nemůže připojit, asi po minutě vlastní síť spustí znovu.

## Změna sítě

Otevři `http://adresa-radaru/sit`, nebo nahoře na mapě klepni na **Síť**.

- **Přepojit k jiné Wi-Fi:** vyber síť a zadej heslo. Když se k ní radar nepřipojí, vrátí se sám k té předchozí.
- **IP adresa:** automaticky z DHCP, nebo ručně. Wi-Fi a kabel mají každý své nastavení. Když na ruční adrese neodpovídá router, radar se vrátí k předchozímu nastavení.
- **Zapomenout Wi-Fi:** radar uloženou síť smaže a zapne svou vlastní, jako při prvním připojení. Se zapojeným kabelem ji zapne až po jeho odpojení.

## Mapa

Otevři `http://adresa-radaru/radar`. Na `http://adresa-radaru/` je přehled všech hodnot.

## Aktualizace

Radar se každých 6 hodin podívá, jestli tu není nová verze. V Home Assistantu ji nabídne entita **Aktualizace programu**. Kontrolu jde spustit i ručně tlačítkem **Zkontrolovat aktualizaci programu**. Sama se nic neinstaluje. Místnosti, nastavení i Wi-Fi zůstanou.
