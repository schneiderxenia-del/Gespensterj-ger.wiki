# GhostAI

Die Klasse `GhostAI` steuert das Verhalten eines Geistes im Spiel.  
Sie bewegt den Geist zum Spieler, lässt ihn schweben, richtet ihn aus und erkennt Treffer.

---

## Funktion

- Bewegt den Geist Richtung Spieler
- Dreht ihn flüssig in Blickrichtung
- Lässt ihn über dem Boden schweben (Hover-Effekt)
- Erkennt Treffer durch Pfeile
- Zählt Score hoch, wenn der Geist stirbt
- Tötet den Spieler, wenn er zu nahe kommt
- Zerstört sich selbst nach einer bestimmten Lebenszeit

---

## Variablen

### **target**
Das Transform des Spielers (meist die VR-Kamera).

### **moveSpeed, turnSpeed**
Steuern Bewegungsgeschwindigkeit und Drehgeschwindigkeit.

### **stopDistance**
Abstand, ab dem der Geist stehen bleibt.

### **killDistance**
Ab welchem Abstand der Spieler „stirbt“.

### **hoverHeight, hoverAmplitude, hoverFrequency**
Parameter für Schwebe-Bewegung.

### **groundMask**
Welche Layer als Boden erkannt werden.

### **groundRayUp / groundRayDown / groundProbeRadius**
Steuern die Bodenermittlung per Raycast/Spherecast.

### **health**
Trefferpunkte des Geistes.

### **maxLifetime**
Wie lange der Geist existiert, bevor er sich selbst zerstört.

---

## Wichtige Methoden

### **OnEnable()**
- Findet die Bodenhöhe
- Platziert Geist korrekt über Boden
- Sucht automatisch das Spieler-Transform

### **Update()**
Steuert:
- Bewegung  
- Rotation  
- Hover  
- Lebenszeit  
- Kill-Distanz  

### **OnTriggerEnter()**
Reagiert auf Treffer durch Pfeile → Geist stirbt.

### **TryGetGroundY()**
Bestimmt die exakte Bodenhöhe unter dem Geist.


