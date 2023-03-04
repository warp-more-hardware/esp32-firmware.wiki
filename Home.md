<img src="https://github.com/warp-more-hardware/esp32-firmware/raw/master/documentation/AC011K/img/warp-more-hardware-ac011k-logo.png" alt="WARP Wallbox" width="37%" align="right"/>

## **Achtung, die Dokumentation ist der Realität des Softwarestandes etwas voraus. Bisher ist die Firmware V2.0.11 des warp-more-hardware Projekts noch nicht veröffentlicht.**

Dieses Projekt ermöglicht es, die [Tinkerforge WARP-Firmware](https://github.com/Tinkerforge/esp32-firmware) als alternative Firmware für die [EN+ 11kW Smart Home Series Wallbox](https://www.en-plustech.com/smart-home-series-ce.html) (AC011K) zu verwenden.
Diese Wallbox ist z.B. von Autoaid als _Intelligent Wallbox 11kW_ und von Entratek als _Power Dot Eco_ erhältlich.
Inzwischen gibt es sie auch von AMS Energy und mit EVSEDO-Branding bei Otto, Saturn, Mediamarkt und Amazon<!-- <sup>affiliate</sup> (mit [4-Meter](https://amzn.to/3l0tX6b), [7-Meter](https://amzn.to/3wWyiKi) Kabel). -->. (Das WARP-Branding gibt es leider nicht.&nbsp;:blush:) Die Wallbox ist preisgünstig und bietet alles, was man braucht:
* Fest verbundenes Ladekabel mit 4 oder 7 Meter Länge
* Integrierte Bereitschaftshalterung für den Ladestecker
* Bedienung über RFID-Karten oder WLAN
* Integrierte Strom- und Leistungsmessung
<!-- * Phasen einzeln schaltbar (von der Firmware noch nicht unterstützt) -->

# Warum eine alternative Firmware?
Die ursprüngliche Firmware benötigt eine dauerhafte Internetverbindung, um mit einem zentralen OCPP-Server zu kommunizieren.
Die Steuerung und Überwachung des Ladevorgangs erfolgt über eine Smartphone-App, die ebenfalls mit diesem zentralen Server kommuniziert.
Das kann für Unternehmen nützlich sein, die ihren Kunden alle Ladevorgänge in Rechnung stellen.
Für den privaten Gebrauch wollen Sie aber vielleicht nicht alle Ihre Zugangs- und Transaktionsdaten auf einem zentralen Server speichern.

Mit der alternativen WARP-Firmware läuft auf der Wallbox ein Webserver, der eine Benutzeroberfläche über jeden Webbrowser auf Ihrem Smartphone, Tablet oder PC bereit stellt.
Die Wallbox kann sich mit Ihrem WiFi-Heimnetzwerk verbinden oder als Access Point ihr eigenes WiFi-Netzwerk aufspannen.
Die Überwachung und Steuerung des Ladevorgangs ist auch über universelle [APIs](https://github.com/warp-more-hardware/esp32-firmware/wiki/MQTT--und-HTTP-API) möglich.
Damit lässt sich beispielsweise relativ einfach eine Solar-Überschussladung realisieren.

[<img src="https://github.com/warp-more-hardware/esp32-firmware/blob/master/documentation/AC011K/img/warp-more-hardware-ac011k-web-ui-status-page.png" alt="screenshot of the warp web ui" width="50%" align="right"/>](https://github.com/warp-more-hardware/esp32-firmware/blob/master/documentation/AC011K/img/warp-more-hardware-ac011k-web-ui-status-page.png?raw=true)

Die Version 2.0.11 der WARP-Firmware hat folgende Features:
* Bedienung, Konfiguration und Monitoring über eigene Web-Oberfläche
* Betrieb als Access Point oder als WiFi Client
* Firmware-Aktualisierung über Web-Oberfläche
* Anzeige von Ladedaten wie Spannungen, Ströme, Stromzähler
* Autostart (Laden direkt nach Einstecken) aktivierbar
* Ändern der Ladestromstärke ohne Ladeunterbrechung
* Ladetracker zur Aufzeichnung der Ladevorgänge mit Verbrauchsanzeige
* Nutzerverwaltung
* RFID-Ladestart und -stop (inkl. Verbrauchszuweisung im Ladetracker)
* Lastmanagement (zur Verteilung des maximal verwendbaren Ladestroms bei bis zu 10 Wallboxen)
* MQTT-Unterstützung für externe Steuerung und Monitoring
* HTTP-[API](https://github.com/warp-more-hardware/esp32-firmware/wiki/MQTT--und-HTTP-API) verfügbar
* Real Time Clock und Network Time Protocol für korrekte Zeitstempel im Ladetracker sowie im Log 

# Bekannte Probleme
Da es sich um eine Beta-Version handelt, sind einige Funktionen noch nicht implementiert oder können zu seltsamen Effekten führen. Bekannt sind uns die folgenden Probleme:
* Die Konfiguration wird nicht (korrekt) von der Vorgängerversion 1.0 zur aktuellen Version übertragen.
* Die Werte auf der Seite des Ladecontrollers unter _Low-Level-Zustand_ sind zum großen Teil auf der Hardware nicht verfügbar bzw. noch nicht implementiert und daher 0.
* Ebenso die Messwerte unter _Details_ beim Stromzähler.
* Auch der Stromverbrauch seit dem letzten Zurücksetzen ist nicht korrekt (und der Reset funktioniert nicht.)
* Im Ereignis-Log werden zum Teil unnötige technische Details angezeigt.
* Um den Access Point zu deaktivieren oder als Fallback zu nutzen, ist zuvor eine Passphrase einzugeben und zu speichern.
* DNS funktioniert nur, wenn Access Point und Ihr Heim-WiFi in verschiedenen IP-Bereichen liegen (z.B. 10.0.x.x und 192.168.x.x). Verwenden Sie im Zweifel IP-Adressen.

Weitere Probleme sind im [Issue Tracker](https://github.com/warp-more-hardware/esp32-firmware/issues) festgehalten.
Wenn Ihnen noch etwas auffällt, tragen Sie es bitte dort ein.

# Hintergrundinformationen
Die Hauptplatine der Wallbox enthält zwei Mikroprozessoren mit den folgenden Aufgaben:

**GD32F103 (GD)**
* Kommunikation mit dem Auto
* Überstromschutz
* Fehlerstromschutz
* Erdungsschutz
* Überspannungsschutz
* Über-/Unterspannungsschutz
* Über-/Unterfrequenzschutz
* Über-/Untertemperaturschutz
* Messung von Spannungen, Strömen und Energie
* Potentialfreier Relais-Kontakt
* CAN-Schnittstelle

**ESP32 WROVER**
* WiFi-Kommunikation
* Start und Stopp des Ladevorgangs
* Kontrolle der maximalen Ladeleistung
* Micro-SD-Karten-Steckplatz
* RS485-Schnittstelle

Zusätzlich gibt es eine **Aufsteckplatine** mit folgenden Funktionen:
* RFID-Kartenleser
* LED-Statusanzeige
<br />

[<img src="https://github.com/warp-more-hardware/esp32-firmware/blob/master/documentation/AC011K/img/AC011K_Wallbox_Schaltplan.png" alt="Schaltplan"/>](https://github.com/warp-more-hardware/esp32-firmware/blob/master/documentation/AC011K/img/AC011K_Wallbox_Schaltplan.png?raw=true)

<br />
Der GD-Chip kommuniziert mit dem ESP32 und der Aufsteckplatine über getrennte serielle UART-Verbindungen.
Wenn eine Micro-SD-Karte eingesteckt ist, speichert die Original-Firmware darauf Log-Files.
SD-Karten werden von dieser Firmware derzeit nicht unterstützt.
Die CAN-Schnittstelle und die RS485-Schnittstelle werden von der Firmware derzeit nicht verwendet.

# Betriebsarten der AC011K-Wallbox
[<img src="https://github.com/warp-more-hardware/esp32-firmware/blob/master/documentation/AC011K/img/AC011K%20jumper%20CN7%20switch%20sw1%20sw3.jpg" alt="Photo of the CN7 jumper and SW1 SW3" width="20%" align="right"/>](https://github.com/warp-more-hardware/esp32-firmware/blob/master/documentation/AC011K/img/AC011K%20jumper%20CN7%20switch%20sw1%20sw3.jpg?raw=true)

Die Wallbox kann auf zwei verschiedene Arten betrieben werden. Die Auswahl erfolgt mittels des Jumpers CN7.

## 1. Hardware Autostart
Bei dieser Jumper-Position hat der GD-Chip die alleinige Hoheit über die Ladevorgänge. Das Laden beginnt unmittelbar nachdem das Ladekabel gesteckt ist. Dies kann im Fall von Problemen mit der ESP32-Firmware (falls die Wallbox nicht öffentlich zugänglich ist) auch als Notanker dienen, um dennoch laden zu können.

## 2. Gesteuert vom ESP32
Dies ist die Jumper-Position, die für den normalen Betrieb mit der ESP32-Firmware (egal ob Original oder warp-more-hardware) gewählt werden **muss**.

Auf der Detailaufnahme rechts, im roten Kasten, ist die korrekte Position für diese Betriebsart zu sehen.

# Safety first
Beide Mikroprozessoren haben ihre eigene Firmware.
Dieses Projekt ersetzt nur die ESP32-Firmware.
Alle für die elektrische Sicherheit relevanten Funktionen, für die der GD-Chip zuständig ist, bleiben erhalten.

# Vorsicht ist die Mutter der Porzellankiste
Zunächst ein unvermeidlicher Hinweis:
> :warning:<br />Wir übernehmen keine Verantwortung für Probleme, die beim Austausch der Firmware entstehen.
Das Arbeiten an der geöffneten Wallbox geschieht auf eigene Gefahr! Die Bauteile im linken und unteren Bereich führen Netzspannung! Nicht berühren - Lebensgefahr! Falsch hergestellte Verbindungen können die Wallbox oder Ihren Computer beschädigen.

Sie können bei ausgeschalteter Wallbox die Aufsteckplatine mit der LED-Leiste und dem RFID-Kartenleser abziehen, um besser an die Steckverbinder zu kommen.
Die Wallbox funktioniert auch bei abgezogener Platine.

## Firmware backup
Es ist immer eine gute Idee, zuerst die Original-Firmware auszulesen und als Datei zu speichern, um einen sicheren Weg zurück zu haben.

### GD-Chip
Beim GD-Chip ist das optional und nur nötig, wenn Sie auch diesen Chip flashen wollen.

Der aufwendigere, dafür aber immer mögliche Weg ist im Folgenden beschrieben.
Es reicht ein günstiger ST-Link V2 Mini STM32 USB-Programmier-Stick in Verbindung mit dem [STM32 ST-LINK Utility](https://www.st.com/en/development-tools/stsw-link004.html). Unter Linux oder Mac OS X kann [openocd](https://openocd.org/) verwendet werden.
1. Verbinden Sie die Pins GND, SWCLK und SWDIO des Programmier-Sticks mit GND, JTCK bzw. JTMS auf der Wallbox-Hauptplatine.
2. Verbinden Sie den Programmier-Stick mit dem PC, schalten Sie die Wallbox ein und starten Sie auf dem PC das STM32 ST-LINK Utility.
3. Stellen Sie folgendes ein: Address 0x8000000, Size 0x80000, Data Width 32 bits.  
Linux/OS X: `openocd --file interface/stlink.cfg --file target/stm32f1x.cfg -c "init" -c "reset init" -c "flash read_bank 0 GD-flash.bin 0 0x40000" -c "exit"`
4. Wählen Sie "Connect to the target", lesen Sie den Inhalt aus und speichern Sie ihn als Datei.

Alternativ kann ggf. die jeweilige GD-Firmware auch direkt beim Hersteller heruntergeladen werden. Diese Möglichkeit kann aber vom Hersteller jederzeit unterbunden werden. Wenn man diesen Weg wählt, sollte man das daher nicht auf später verschieben.

Die jeweilige Version findet sich bei EN+ unter folgender Addresse https://ocpp.dev.en-plus.cn/Charge/img/file/getUpgradeFileForMesh/AC011K-AE-25_V1.2.460.hex nach Anpassung der entsprechenden Versionsnummer.

### ESP32
Zum Auslesen und Programmieren des ESP32 benötigen Sie einen USB-Seriell-Adapter für 3,3-Volt-Signale wie den FTDI&nbsp;232 Adapter und [esptool](https://github.com/espressif/esptool/releases).
Es gibt massenweise Anleitungen dazu im Internet.
Mit der Python-Kommandozeilenversion 3.1 von esptool können Sie wie folgt vorgehen:
1. Verbinden Sie GND, TxD, RxD des USB-Seriell-Adapters mit GND, RXD0, TXD0 der Wallbox-Hauptplatine.
Achten Sie darauf, dass TxD mit RXD0 und RxD mit TXD0 verbunden ist und dass der Adapter auf 3,3 Volt eingestellt ist.
2. Verbinden Sie GPIO0 mit GND, um den ESP32 beim nächsten Start in den Programmiermodus zu versetzen.
3. Schließen Sie den Adapter per USB an Ihren PC an und schalten Sie die Wallbox ein.
4. Öffnen Sie die Eingabeaufforderung und führen Sie folgenden Befehl aus: `esptool.py --baud 460800 --port COM3 read_flash 0x0 0x800000 ESP-backup-8MB.bin`
> :information_source:<br />Wenn esptool keine Verbindung herstellen kann, überprüfen Sie die Nummer des USB-Ports und drücken Sie die Reset-Taste SW1 auf der Wallbox-Hauptplatine.
Der Flash-Inhalt sollte in einer Datei namens ESP-backup-8MB.bin gespeichert werden.

# Flashen der alternativen Firmware
> :information_source:<br />Bevor Sie unsere Firmware flashen, sollten Sie eventuell mit der Original-Firmware angelegte spezielle Einstellungen wie zum Beispiel Ladepläne löschen. 
> Übrig gebliebene Ladepläne können sonst zu unerwartetem Verhalten der Wallbox im späteren Betrieb führen und sind nach dem Wechsel auf die _warp-more-hardware_-Firmware nicht mehr zu entfernen und auch nicht sichtbar.
> Daher sollten Sie die Wallbox **unbedingt** vor dem Wechsel auf ihren Werkszustand zurücksetzen.

1. Um die WARP-Firmware zu flashen, lassen Sie nach dem Auslesen des ESP32 die Verbindung bestehen und löschen zunächst den Flash-Inhalt: `esptool.py --chip esp32 erase_flash`
2. Dann laden Sie die neueste ESP32-Firmware ([warpAC011K_firmware_2_0_11_00000000_merged.bin](https://github.com/warp-more-hardware/esp32-firmware/releases/download/warpAC011K_firmware.2.0.11/warpAC011K_firmware_2_0_11_00000000_merged.bin)) herunter und flashen Sie diese: 
`esptool.py --chip esp32 --port COM3 write_flash -z --flash_size detect 0x1000 warpAC011K_firmware_2_0_11_00000000_merged.bin`
3. Trennen Sie die Verbindung zwischen GPIO0 und GND und drücken Sie die Reset-Taste SW1 auf der Wallbox-Hauptplatine oder schalten Sie die Wallbox aus und wieder ein, um die alternative Firmware zu starten.
4. In der WLAN-Liste Ihres Computers oder Mobiltelefons sollte nach kurzer Zeit der Access Point Ihrer Wallbox als neues WiFi-Netzwerk **AC011K-12345678901234** erscheinen. Die Ziffernfolge entspricht dabei der Seriennummer Ihrer Wallbox. Verbinden Sie sich mit diesem neuen Netzwerk und öffnen Sie http://10.0.0.1 in einem Webbrowser zum Testen oder Konfigurieren der Einstellungen. Die Konfiguration der WLAN-Verbindung finden Sie im Menü unter _Netzwerk_.

Das war's.

<img src="https://github.com/warp-more-hardware/esp32-firmware/blob/master/documentation/AC011K/img/AC011K ESP32 flash.jpg" alt="How to connect the serial adapter to flash the ESP32" width="47%"/>
<img src="https://github.com/warp-more-hardware/esp32-firmware/blob/master/documentation/AC011K/img/AC011K ESP32 flash 1.jpg" alt="flash ESP32 detail 1" width="25%"/>
<img src="https://github.com/warp-more-hardware/esp32-firmware/blob/master/documentation/AC011K/img/AC011K ESP32 flash 2.jpg" alt="flash ESP32 detail 2" width="25%"/>

# Von nun an _over the air_
Auf neuere Versionen können Sie ab jetzt direkt via WiFi/OTA in der WARP-Firmware aktualisieren. Sicherheitshalber ist dies nur möglich, wenn kein Fahrzeug angeschlossen ist.

Achten Sie darauf, dass Sie nur Versionen aus dem _warp-more-hardware_-Projekt verwenden.

Falls die Wallbox einmal wegen Fehlkonfiguration nicht mehr korrekt funktionieren sollte, können Sie die gesamte Konfiguration auf den Auslieferungszustand zurücksetzen. Das Vorgehen finden Sie unter [Dokumentation](https://github.com/warp-more-hardware/esp32-firmware/wiki/Dokumentation). Die Bedienoberfläche ist dann wieder - wie direkt nach dem Flashen - über den Access Point erreichbar.

# Unterstützte GD-Firmwares
Je nachdem, wann und wo Sie Ihre Wallbox gekauft haben, kann auch der GD-Chip unterschiedliche Firmware-Versionen enthalten.
Getestet haben wir 
* 1.0.1435
* 1.1.212 (nicht mehr unterstützt)
* 1.1.258
* 1.1.538
* 1.1.805
* 1.1.812
* 1.2.460 (einzige gut getestete Version - 1A-Schritte beim Einstellen der Ladestromstärke, RFID-Unterstützung)
* 1.2.653 (Ladestromstärke nicht während eines laufenden Ladevorgangs änderbar)

Intensiv getestet haben wir nur mit der GD-Firmware-Version 1.2.460.
Auch wenn wir bei unseren Tests keine wesentlichen Funktionsunterschiede zu den anderen Versionen bemerkt haben, empfehlen wir daher die Version 1.2.460.  
Von Version 1.1.212 raten wir ab.
Hier funktioniert der RFID-Kartenleser nicht.
Außerdem ist die maximale Stromstärke zwar in Schritten von 1 Ampere einstellbar, in der Praxis werden aber nur 8, 10, 13 und 16 Ampere genutzt.

<!-- Umschalten von drei Phasen auf eine Phase ist mit dieser Firmware nicht möglich. -->

Wir sind zuversichtlich, dass unsere alternative ESP32-Firmware auch mit anderen GD-Firmware-Versionen funktioniert.
Der dritte Teil der Versionsnummer wird in der Web Oberfläche auf der Seite des Ladecontrollers unter _Hardware-Version des Ladecontrollers_ angezeigt.
Alternativ können Sie die Version auch im Ereignis-Log, das Sie in der WARP-Oberfläche unter System ansehen können, ermitteln.
Suchen Sie kurz nach dem Einschalten nach `fw:`.
Sollte Ihre Wallbox eine noch nicht getestete Version haben, wären wir über Feedback mit Angabe der Versionsnummer dankbar.

Bei Bedarf kann unsere ESP32-Firmware den GD-Chip direkt mit einer anderen Version der GD-Firmware flashen.
Wegen rechtlicher Unwägbarkeiten liefern wir aber die nötigen Firmware-Daten nicht mit.

Die <a href="https://ocpp.dev.en-plus.cn/Charge/img/file/getUpgradeFileForMesh/AC011K-AE-25_V1.2.460.hex" rel="noreferrer">GD-Firmware-Version 1.2.460</a> kann direkt beim Hersteller der Hardware heruntergeladen werden.
Auf der Seite _Firmware-Aktualisierung_ in der Web-Oberfläche kann man diese Datei dann hochladen, um den GD-Chip damit zu flashen. **Achtung, auch das geschieht auf eigene Gefahr!**
<!--
Allerdings kann jeder die Firmware selbst kompilieren (siehe [software/README.md](https://github.com/warp-more-hardware/esp32-firmware/blob/master/software/README.md)) und zuvor das [GD-firmware-downloader.sh](https://github.com/warp-more-hardware/esp32-firmware/blob/master/software/GD-firmware-downloader.sh)-Script ausführen, um die GD-Firmware in der empfohlenen Version herunterzuladen.
Wenn Sie vor dem Kompilieren die Umgebungvariable `export PLATFORMIO_BUILD_FLAGS='-DGD_FLASH'` setzen, wird die WARP-Firmware mit der Fähigkeit zum Flashen des GD gebaut.
Den Flashvorgang selbst können Sie dann im Web-Interface auf der _Ladecontroller_-Seite unter _Low-Level-Zustand_ / _Aktionen_ / _Neu flashen_ anstoßen.
-->
**Es ist wichtig, die Wallbox dabei nicht zu stören. Am besten solange der LED-Streifen grün flackert, nicht die Web-Oberfläche benutzen!**
Der Flash-Vorgang der GD-Firmware sollte nicht länger als ein paar Minuten dauern. 
Danach kann man dann schon mal im Ereignis-Log nachsehen ob dort eine Fehlermeldung steht (Debug-Log sichern!).
Die Wallbox startet nach dem Flashen automatisch neu.
Falls das Flashen nicht funktioniert hat, kann man es, ohne mehr kaput machen zu können, noch einmal versuchen.

# Der Weg zurück
> :information_source:<br />Zuerst sollte die GD-Firmware auf den vorherigen Stand gebracht werden.

Sollten Sie zu der ursprünglichen ESP32-Firmware zurückkehren wollen, gehen Sie wie folgt vor:
1. Verbinden Sie den USB-Seriell-Adapter wie oben beschrieben und GPIO0 mit GND, um den ESP32 beim nächsten Start in den Programmiermodus zu bringen.
2. Löschen Sie den vorhandenen Inhalt: `esptool.py --chip esp32 erase_flash`
3. Flashen Sie die gespeicherte Firmware: `esptool.py --chip esp32 --port COM3 write_flash -z --flash_size detect 0x0 ESP-backup-8MB.bin`
4. Trennen Sie die Verbindung zwischen GPIO0 und GND und drücken Sie die Reset-Taste SW1 auf der Wallbox-Hauptplatine oder schalten Sie die Wallbox aus und wieder ein, um die ursprüngliche Firmware zu starten.<br>
Anschließend müssen Sie die Wallbox mit der App wieder mit Ihrem Netzwerk verbinden.

# Dank an Tinkerforge!
Wir bedanken uns bei Tinkerforge für die freundliche Unterstützung und die Freigabe ihrer Firmware als Grundlage für dieses Projekt!

Details zur Nutzung finden Sie unter [Dokumentation](https://github.com/warp-more-hardware/esp32-firmware/wiki/Dokumentation).  
Beachten Sie bitte unbedingt den dortigen Hinweis, Probleme mit unserer Version auch bei uns zu melden.

