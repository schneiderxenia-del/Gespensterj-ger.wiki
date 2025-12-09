# ArrowShooter

Die Klasse `ArrowShooter` ist für das Abschießen eines Pfeils im VR-Bogensystem verantwortlich.
Sobald der Spieler die Sehne loslässt, löst sie den Pfeil vom Bogen, aktiviert Physik
und berechnet die Abschusskraft basierend auf der Zugstärke.

---

## Funktion

- Bindet sich an die BowStringPull-Klasse, um das Loslassen der Sehne zu erkennen  
- Löst den Pfeil beim Abschuss vom Bogen  
- Berechnet eine Startkraft abhängig vom Zuglevel  
- Aktiviert Physik und lässt den Pfeil fliegen  
- Dreht den Pfeil automatisch in Flugrichtung  
- Aktiviert eine Flugspur (Trail)  
- Kann extern über **StopArrow()** gestoppt werden  

---

## Variablen

### **launchSpeed**
Grundgeschwindigkeit, mit der der Pfeil abgeschossen wird.

### **trailEffect**
Optionaler grafischer Effekt, der beim Flug aktiviert wird.

### **rb**
Das Rigidbody des Pfeils, steuert die Flugphysik.

### **isFlying**
Gibt an, ob der Pfeil sich aktuell im Flug befindet.

### **bowString**
Referenz auf die BowStringPull-Komponente, um den Abschuss zu detektieren.

---

## Wichtige Methoden

### **BindToString(BowStringPull)**
Registriert den Pfeil bei der Sehne, damit er den Abschuss mitbekommt.

---

### **LaunchArrow(float)**
Wird ausgeführt, wenn die Sehne losgelassen wird.

- Trennt den Pfeil vom Bogen  
- Aktiviert Physik  
- Berechnet die Abschusskraft  
- Startet die Ausrichtung an der Flugbahn  
- Aktiviert den Trail-Effekt  

---

### **AlignToVelocity()**
Coroutine, die die Rotation des Pfeils dauerhaft der Flugrichtung anpasst.

---

### **StopArrow()**
Stoppt die Physik und deaktiviert Effekte, z. B. wenn der Pfeil einschlägt.

---

### **TogglePhysics(bool)**
Schaltet die Rigidbody-Funktionen (Gravitation, Bewegung) ein oder aus.


