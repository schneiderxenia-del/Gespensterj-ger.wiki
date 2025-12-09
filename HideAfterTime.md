# HideAfterTime

Die Klasse `HideAfterTime` blendet ein UI-Element (z. B. ein Tutorial- oder Start-Canvas) nach einer definierten Zeit automatisch aus und startet anschließend das Spawnen der Geister über den GhostManager.

---

## Funktion

- Wartet eine festgelegte Anzahl an Sekunden.
- Blendet danach das zugehörige GameObject aus.
- Startet unmittelbar danach die Gegner-Spawn-Logik über den GhostManager.

Sie wird typischerweise für Startbildschirme, Hinweise oder Tutorials verwendet, die nach kurzer Zeit verschwinden sollen.

---

## Variablen

### hideTime  
Zeit in Sekunden, bevor das UI-Element automatisch deaktiviert wird.

### ghostManager  
Referenz auf den **GhostManager**, dessen Spawning nach dem Ausblenden begonnen werden soll.

---

## Wichtige Methoden

### Start()  
Startet einen Timer per `Invoke`, der nach *hideTime* Sekunden die Methode HidePopup() ausführt.

### HidePopup()  
- Prüft, ob ein GhostManager vergeben wurde.  
- Falls vorhanden, ruft `StartSpawning()` auf.  
- Blendet anschließend das eigene GameObject aus.

---

## Ablauf

1. Das Skript wird aktiviert.  
2. Ein Countdown läuft für *hideTime* Sekunden.  
3. Das UI wird ausgeblendet.  
4. Der GhostManager beginnt, Gegner zu spawnen.  

