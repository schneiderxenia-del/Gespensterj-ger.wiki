# ArrowSpawner

Die Klasse ´ArrowSpawner´ ist dafür zuständig, automatisch einen neuen Pfeil am Bogen zu erzeugen, sobald der Spieler den Bogen hält und kein Pfeil eingespannt ist.  
Außerdem entfernt sie den Pfeil wieder, wenn der Bogen losgelassen wird.

---

## Funktion

- Erzeugt einen neuen Pfeil am NotchPoint des Bogens  
- Wartet eine kurze Zeit (spawnDelay), bevor ein neuer Pfeil erscheint  
- Entfernt den Pfeil, wenn der Spieler den Bogen loslässt  
- Markiert, ob aktuell ein Pfeil eingespannt ist  
- Verbindet den Pfeil mit der BowStringPull-Klasse, damit dieser abgeschossen werden kann  

---

## Variablen

### **arrowPrefab**
Das Pfeilprefab, das instanziiert wird.

### **notchPoint**
Position am Bogen, an der der Pfeil erscheint und eingespannt wird.

### **spawnDelay**
Zeit, die gewartet wird, bevor ein neuer Pfeil geladen wird.

### **bow**
XRGrabInteractable, um zu erkennen, ob der Bogen gehalten wird.

### **bowStringPull**
Referenz zur Sehne (BowStringPull), um Abschuss-Events zu erhalten.

### **arrowNotched**
Gibt an, ob aktuell ein Pfeil eingespannt ist.

### **currentArrow**
Referenz auf den aktuell vorbereiteten Pfeil.

---

## Wichtige Methoden

### **HandleSpawnState()**
Startet einen Timer, wenn der Spieler den Bogen hält und ein Pfeil benötigt wird.

### **TickSpawnTimer()**
Zählt die Zeit herunter und erzeugt nach Ablauf einen neuen Pfeil.

### **CreateArrow()**
Erstellt einen Pfeil und koppelt ihn mit der Sehnenlogik.

### **HandleReleaseState()**
Entfernt einen eingespannten Pfeil, wenn der Spieler den Bogen loslässt.

### **NotchEmpty(float)**
Wird von BowStringPull ausgelöst, sobald die Sehne losgelassen wurde.  
Setzt die Pfeilmarkierung zurück.

