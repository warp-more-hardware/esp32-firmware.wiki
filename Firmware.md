# ESP32 Firmware Download

Sicherheitshalber ist ein Firmwareupdate nur möglich, wenn kein Fahrzeug angeschlossen ist.

Achten Sie darauf, dass Sie nur Versionen aus dem _warp-more-hardware_-Projekt verwenden. Die Firmwares für den Tinkerforge WARP Charger funktionieren auf der AC011K Hardware natürlich nicht.

Die jeweils neueste Firmware findet sich auf der [Projekt Release Seite](https://github.com/warp-more-hardware/esp32-firmware/releases).


# Unterstützte GD-Firmwares
## Hintergrund
Auch für den GD-Chip gibt es natürlich unterschiedliche Firmware-Versionen.  
Getestet haben wir 
* 1.0.1435
* 1.1.212 (nicht mehr unterstützt)
* 1.1.258
* 1.1.538
* 1.1.805
* 1.1.812
* 1.2.460 (einzige gut getestete Version - 1A-Schritte beim Einstellen der Ladestromstärke, RFID-Unterstützung)
* 1.2.653 (Ladestromstärke nicht während eines laufenden Ladevorgangs änderbar)

Intensiv getestet haben wir nur mit der **GD-Firmware-Version 1.2.460**.  
Auch wenn wir bei unseren Tests keine wesentlichen Funktionsunterschiede zu den anderen Versionen bemerkt haben, empfehlen wir daher die Version 1.2.460.  
Von Version 1.1.212 raten wir ab.
Hier funktioniert der RFID-Kartenleser nicht.
Außerdem ist die maximale Stromstärke zwar in Schritten von 1 Ampere einstellbar, in der Praxis werden aber nur 8, 10, 13 und 16 Ampere genutzt.

<!-- Umschalten von drei Phasen auf eine Phase ist mit dieser Firmware nicht möglich. -->

Wir sind zuversichtlich, dass die _warp-more_hardware_-ESP32-Firmware auch mit anderen GD-Firmware-Versionen funktioniert.
Der dritte Teil der Versionsnummer wird in der Web Oberfläche auf der Seite des Ladecontrollers unter _Hardware-Version des Ladecontrollers_ angezeigt.
Alternativ können Sie die Version auch im Ereignis-Log, das Sie in der WARP-Oberfläche unter System ansehen können, ermitteln.
Suchen Sie kurz nach dem Einschalten nach `fw:`.
Sollte Ihre Wallbox eine noch nicht getestete Version haben, wären wir über Feedback mit Angabe der Versionsnummer dankbar.

## GD-Firmware austauschen
Bei Bedarf kann unsere ESP32-Firmware den GD-Chip direkt mit einer anderen Version der GD-Firmware flashen.  
Wegen rechtlicher Unwägbarkeiten liefern wir aber die nötigen Firmware-Daten nicht mit.

> :warning: Wir übernehmen keine Verantwortung für Probleme, die beim Austausch der GD-Firmware entstehen.

### Erst Backup
Bezüglich des Backup **bevor** eine neue Firmware geflasht wird, bitte bei [GD-Firmware backup](https://github.com/warp-more-hardware/esp32-firmware/wiki#firmware-backup) nachsehen.

Ein Backup der GD-Firmware von der Box ist direkt nur mittels der ST-Link Hardware möglich.   
Allerdings kann man sich die original Version mit großer Wahrscheinlichkeit auch beim Hersteller herunterladen.

### Dann die neue GD Firmware besorgen und flashen
Die <a href="https://ocpp.dev.en-plus.cn/Charge/img/file/getUpgradeFileForMesh/AC011K-AE-25_V1.2.460.hex" rel="noreferrer">GD-Firmware-Version 1.2.460</a> kann direkt beim Hersteller der Hardware heruntergeladen werden.
Auf der Seite _Firmware-Aktualisierung_ in der Web-Oberfläche kann man diese Datei dann hochladen, um den GD-Chip damit zu flashen.

Nach dem Hochladen der Firmware startet (sofern kein Auto angesteckt ist) innerhalb weniger Sekunden der Flash-Vorgang. Der LED-Streifen beginnt grün zu flackern.  
Der Flashvorgang selbst kann auch später im Web-Interface auf der _Ladecontroller_-Seite unter _Low-Level-Zustand_ / _Aktionen_ / _Neu flashen_ explizit angestoßen werden.

> :warning: **Achtung, besser nicht stören!**

<!--
Allerdings kann jeder die Firmware selbst kompilieren (siehe [software/README.md](https://github.com/warp-more-hardware/esp32-firmware/blob/master/software/README.md)) und zuvor das [GD-firmware-downloader.sh](https://github.com/warp-more-hardware/esp32-firmware/blob/master/software/GD-firmware-downloader.sh)-Script ausführen, um die GD-Firmware in der empfohlenen Version herunterzuladen.
Wenn Sie vor dem Kompilieren die Umgebungvariable `export PLATFORMIO_BUILD_FLAGS='-DGD_FLASH'` setzen, wird die WARP-Firmware mit der Fähigkeit zum Flashen des GD gebaut.
-->
**Es ist wichtig, die Wallbox dabei nicht zu stören. Am besten solange der LED-Streifen grün flackert, nicht die Web-Oberfläche benutzen!**  

Der Flash-Vorgang der GD-Firmware sollte nicht länger als ein paar Minuten dauern. 
Danach kann man dann schon mal im Ereignis-Log nachsehen ob dort eine Fehlermeldung steht (Debug-Log sichern!).
Die Wallbox startet nach dem Flashen automatisch neu.
Falls das Flashen nicht funktioniert hat, kann man es, ohne mehr kaput machen zu können, noch einmal versuchen.

