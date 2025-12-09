# ArrowImpact

Die Klasse **ArrowImpact** steuert das Verhalten eines Pfeils nach dem Einschlag.
Sie sorgt dafür, dass der Pfeil realistisch im getroffenen Objekt stecken bleibt
und nach einer bestimmten Zeit wieder verschwindet.

---

## Funktion

- Erkennt die erste gültige Kollision des Pfeils  
- Stoppt den Flug des Pfeils  
- Berechnet eine zufällige Eindringtiefe  
- Richtet den Pfeil anhand seiner Flugrichtung korrekt aus  
- Positioniert die Pfeilspitze in das getroffene Objekt  
- Legt ein Joint an, damit der Pfeil nicht herausfällt  
- Macht den Pfeil zum Kind des getroffenen Objekts  
- Entfernt den Pfeil nach *stickDuration* automatisch

---

## Variablen

### **stickDuration**
Zeit in Sekunden, nach der der Pfeil zerstört wird.

### **minDepth / maxDepth**
Bestimmen die zufällige Eindringtiefe ins Objekt.

### **ignoreLayers**
Layer, die beim Einschlag ignoriert werden sollen.

### **arrowTip**
Transform der Pfeilspitze, wichtig für genaue Positionierung.

### **arrowLauncher**
Referenz, um den Flug zu stoppen.

### **rigidbody**
Rigidbody des Pfeils.

### **hasHit**
Kann nur eine gültige Kollision pro Pfeil zulassen.

---

## Wichtige Methoden

### **OnCollisionEnter(Collision)**
- Prüft, ob der Pfeil bereits getroffen hat  
- Prüft, ob der Layer ignoriert werden soll  
- Stoppt den Flug  
- Ruft **HandleStick()** auf

---

### **HandleStick(Collision)**
- Erfasst Einschlagpunkt  
- Bestimmt Pfeilausrichtung  
- Berechnet zufällige Eindringtiefe  
- Positioniert und rotiert den Pfeil im Ziel  
- Erstellt ein Joint via **CreateEmbedJoint()**  
- Parentet den Pfeil ans getroffene Objekt  
- Startet Despawn-Timer

---

### **CreateEmbedJoint(Collision, float)**
Erstellt ein **ConfigurableJoint**, das:

- den Pfeil festhält  
- weitere Bewegungen verhindert  
- die Eindringtiefe begrenzt

---

### **DespawnAfterDelay()**
Coroutine, die den Pfeil nach *stickDuration* Sekunden entfernt.

---

## Zusammenfassung

**ArrowImpact** sorgt für realistisches Trefferverhalten in VR:

- Pfeile stecken physikalisch korrekt im Ziel  
- Sichtbare Ausrichtung stimmt  
- Automatisches Entfernen verhindert Szeneüberfüllung
