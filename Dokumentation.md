# Wallbox AC011K

Die WARP Charger und die Wallbox AC011K verwenden völlig unterschiedliche Hardware. Bei der Portierung haben wir einige Module der WARP-Firmware an die abweichende Hardware der Wallbox AC011K angepasst, vor allem die für den Ladecontroller und den Stromzähler. Dadurch ist die Bedienung im Wesentlichen so, wie in der Dokumentation der WARP Charger beschrieben.

## Unterschiede zur Original-WARP-Firmware

Die TinkerForge-Hardware bietet mehr Steuermöglichkeiten und liefert mehr Informationen. Viele Einstellmöglichkeiten in der Benutzeroberfläche bleiben daher ohne Funktion und viele Felder zeigen feste Werte an, zum Beispiel:

**Ladecontroller (EVSE)**
* Einstellungen zu Tastern und konfigurierbaren Ein- und Ausgängen sind ohne Funktion.
* Low-Level-Zustand zeigt feste Standardwerte an, GPIOs sind nicht nutzbar.

**Stromzähler**
* Details zeigt nur die Spannungen und Ströme in den ersten beiden Zeilen korrekt an. Die anderen Werte stehen fest auf 0.
* Modbus-Kommunikation ist nicht nutzbar.

**Blaue LED**
* Die blaue LED ist nicht vorhanden. Die Statusanzeige erfolgt durch den LED-Streifen der Wallbox wie bisher.

Bevor wir auf die Original-Dokumentation bezüglich weiterer Informationen verweisen, hier noch ein wichtiger Hinweis:
> :warning:<br>
**TinkerForge leistet keinen Support für die Anpassungen in diesem Projekt. Bei Fragen, Wünschen oder Fehlern bitte sehr genau überlegen, ob diese besser in diesem Projekt statt bei TinkerForge gestellt bzw. gemeldet werden sollten.**

* [Betriebsanleitung für die TinkerForge WARP2 Charger](https://www.warp-charger.com/warp2.html#documents) (Relevant sind Kapitel 4 bis 10)
* [Issue Tracker für unsere Firmware](https://github.com/warp-more-hardware/esp32-firmware/issues)

# Smart Switch Sonoff Dual R3

Die Firmware lässt sich auch für den Sonoff Dual R3 bauen. Sie können ihn dann beispielsweise im Lastmanagement für mehrere Wallboxen als zusätzliche virtuelle Wallbox einbinden, um bei Bedarf Strombegrenzungsanforderungen durch den Energieversorger umzusetzen.

Auch für den Smart Switch gilt der Verweis auf die originale Dokumentation (siehe oben), allerdings natürlich mit der Einschränkung, dass hier wesentlich weniger Funktionalität verfügbar ist (z.B. Ladecontroller, Stromzähler, NFC) und daher auch weite Teile der Dokumentation nicht relevant sind.