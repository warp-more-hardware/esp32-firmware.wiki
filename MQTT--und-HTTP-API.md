# Wallbox AC011K

Die API der AC011K Wallbox ist größtenteils gleich der API des original WARP2-Charger.

Wegen der unterschiedlichen Hardware fehlen teilweise einige Objekte oder es gibt zusätzliche. Beispielsweise enthält `evse/state` jetzt zusätzlich den Charger-Status des GD-Chips (GD_state) mit den folgenden möglichen Werten:
1. Available (not engaged)
1. Preparing (engaged not started)
1. Charging (charging ongoing, power output)
1. SuspendedEVSE: Suspended by charger (started but no power available)
1. SuspendedEV: Suspended by EV (power available but waiting for the EV response)
1. Finishing: charging accomplished (RFID stop or EMS control stop)
1. (Reserved)
1. (Unavailable)
1. Fault (Charger in fault condition)


Bevor wir auf die Original-Dokumentation bezüglich weiterer Informationen verweisen, hier noch ein wichtiger Hinweis:
> :warning:<br>
**TinkerForge leistet keinen Support für die Anpassungen in diesem Projekt. Bei Fragen, Wünschen oder Fehlern bitte sehr genau überlegen, ob diese besser in diesem Projekt statt bei TinkerForge gestellt bzw. gemeldet werden sollten.**

[WARP2-API-Dokumentation](https://www.warp-charger.com/api.html)

# Smart Switch Sonoff Dual R3

Auch für den Smart Switch gilt der Verweis auf die originale Dokumentation (siehe oben), allerdings natürlich mit der Einschränkung, dass hier wesentlich weniger Funktionalität verfügbar ist (z.B. Ladecontroller, Stromzähler, NFC) und daher auch weite Teile der dokumentierten API fehlen.
