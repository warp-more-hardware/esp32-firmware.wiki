# Wallbox AC011K

Die WARP Charger und die Wallbox AC011K verwenden völlig unterschiedliche Hardware. Bei der Portierung haben wir einige Module der WARP-Firmware an die abweichende Hardware der Wallbox AC011K angepasst, vor allem die für den Ladecontroller und den Stromzähler. Dadurch ist die Bedienung im Wesentlichen so, wie in der Dokumentation der WARP Charger beschrieben.

## Unterschiede zur Original-WARP-Firmware

Die TinkerForge-Hardware bietet mehr Steuermöglichkeiten und liefert mehr Informationen. Viele Einstellmöglichkeiten in der Benutzeroberfläche bleiben daher ohne Funktion und viele Felder zeigen feste Werte an, zum Beispiel:

**Ladecontroller (EVSE)**
* Einstellungen zu Tastern und konfigurierbaren Ein- und Ausgängen sind ohne Funktion.
* Low-Level-Zustand zeigt feste Standardwerte an, GPIOs sind nicht nutzbar.

**Stromzähler**
* Details zeigt nur die Spannungen und Ströme in den ersten beiden Zeilen korrekt an.  
Die anderen Werte stehen fest auf 0.
* Modbus-Kommunikation ist nicht nutzbar.

**Blaue LED**
* Die blaue LED ist nicht vorhanden. Die Statusanzeige erfolgt durch den LED-Streifen der Wallbox wie bisher. Wir verweisen dazu auf die originale Dokumentation der AC011K Hardware.

Bevor wir auf die Original-Dokumentation für den TinkerForge WARP2 Charger bezüglich weiterer Informationen verweisen, hier noch ein wichtiger Hinweis:
> :warning:<br />
**TinkerForge kann und soll keinen Support für die Anpassungen in diesem Projekt leisten.  
Bei Fragen, Wünschen oder Fehlern bitte sehr genau überlegen, ob diese besser in diesem Projekt statt bei TinkerForge gestellt bzw. gemeldet werden sollten.**  
:warning:<br />
Es gibt natürlich dennoch viele Übereinstimmungen bzw. Überschneidungen und viele der im TinkerForge Forum [TinkerUnity / WARP Charger](https://www.tinkerunity.org/forum/13-warp-charger/) besprochenen Fragestellungen und Antworten bezüglich der Software sind auch auf dieses Projekt übertragbar. Es ist also sicher sinnvoll dort nachzuschauen ob auf die eigenen Fragen nicht dort auch schon Antworten zu finden sind. 
**Aber wie gesagt, bitte missbraucht das dortige Forum nicht für Support bezüglich des warp-more-hardware Projektes.**

* [Betriebsanleitung für die TinkerForge WARP2 Charger](https://www.warp-charger.com/warp2.html#documents) (Relevant sind Kapitel 4 bis 10)
* [Issue Tracker für unsere Firmware](https://github.com/warp-more-hardware/esp32-firmware/issues)


## Zurücksetzen der Konfiguration (AC011K)

<img src="https://github.com/warp-more-hardware/esp32-firmware/blob/master/documentation/AC011K/img/AC011K jumper CN7 switch sw1 sw3.jpg" alt="Photo of the CN7 jumper and SW1 SW3" width="36%" align="right"/>

Neben der Möglichkeit die Konfiguration in der Web Oberfläche zurückzusetzen, besteht auch die Möglichkeit einen Reset mittels des Mikroschalters SW3 innerhalb der Box auszulösen. Im Bild rechts sind die Mikroschalter orange markiert. 

Es gibt drei Reset-Stufen.

1. Zurücksetzen der Netzwerkkonfiguration und Abschalten des Login der Web Oberfläche.
2. Gesamte Konfiguration zurücksetzen, die Ladehistorie aber erhalten.
3. Auf Werkszustand zurücksetzen (bezogen auf warp-more-hardware firmware).

Der Mikroschalter SW1 löst immer einen sofortigen Hardware-Neustart des ESP32 aus.  
Sobald man im laufenden Betrieb SW3 drückt, leuchtet die rote LED. Der Mikroschalter SW3 führt, gedrückt gehalten dazu, dass nach 10 Sekunden ein ESP32 Neustart durch die Software ausgelöst wird. 

Wenn SW3 beim Starten des ESP32 gedrückt gehalten wird, leuchtet die grüne LED :green_square: die ersten 10 Sekunden.  
Wird der Mikroschalter in dieser Zeit losgelassen, startet die Firmware ganz normal.  
Ist SW3 aber immer noch gedrückt, blinkt die grüne LED schnell :green_square: :zap: :green_square: und signalisiert dadurch, dass die erste Reset-Stufe erreicht ist.  
Nach weiteren 5 Sekunden treten wir in die zweite Reset-Stufe ein. Beide LEDs, grün und rot, blinken schnell :green_square: :zap: :green_square: :red_square: :zap: :red_square:.  
Danach blinkt nur die rote LED schnell :red_square: :zap: :red_square: und zeigt so an, dass die dritte Reset-Stufe erreicht ist.  
Wenn nach insgesamt 25 Sekunden nach dem Start immer noch der Mikroschalter SW3 gedrückt ist, startet die Firmware ganz normal ohne einen Reset auszulösen und beachtet den Schalter erst wieder wenn sich der Zustand ändert.
  
### SW3 Mikroschalter Reset Tabelle

|   Loslassen der Taste nach   |  LED-Anzeige                                                           | Aktion                                                                             |
|:----------------------------:|:-----------------------------------------------------------------------|:-----------------------------------------------------------------------------------|
|    0 - 10 Sekunden           | :green_square:                                                         | Keine Änderung, normaler Betrieb                                                   |
|   10 - 15 Sekunden           | :green_square::zap::green_square:                                      | Zurücksetzen der Netzwerkkonfiguration und Abschalten des Login der Web-Oberfläche |
|   15 - 20 Sekunden           | :green_square::zap::green_square: <br /> :red_square::zap::red_square: | Gesamte Konfiguration zurücksetzen, die Ladehistorie aber erhalten                 |
|   20 - 25 Sekunden           | :red_square::zap::red_square:                                          | Auf unkonfigurierten Zustand zurücksetzen                                          |
|                              |                                                                        |                                                                                    |
|       später                 | :red_square:                                                           | Neustart nach 10 Sekunden                                                          |



# Smart Switch Sonoff Dual R3

Die Firmware lässt sich auch für den Sonoff Dual R3 bauen. Sie können ihn dann beispielsweise im Lastmanagement für mehrere Wallboxen als zusätzliche virtuelle Wallbox einbinden, um bei Bedarf Strombegrenzungsanforderungen durch den Energieversorger umzusetzen.

Auch für den Smart Switch gilt der Verweis auf die originale Dokumentation (siehe oben), allerdings natürlich mit der Einschränkung, dass hier wesentlich weniger Funktionalität verfügbar ist (z.B. Ladecontroller, Stromzähler, NFC) und daher auch weite Teile der Dokumentation nicht relevant sind.
