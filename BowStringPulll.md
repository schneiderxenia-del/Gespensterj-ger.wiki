# BowStringPull

Die Klasse `BowStringPull` steuert das Spannen der Bogensehne in VR.
Sie berechnet, wie weit die Sehne gezogen wird und aktualisiert die
Sehnenposition entsprechend.

---

## Funktion

- Erkennt, wenn der Spieler die Sehne greift
- Berechnet das Zuglevel (0–1) basierend auf der Handposition
- Bewegt die sichtbare Sehne zwischen Start- und Endpunkt
- Sendet Events beim Start, während und beim Loslassen
- Erzeugt Haptik auf dem Controller

---

## Variablen

**startPos**  
Startpunkt der Sehne.

**endPos**  
Endpunkt der maximal gespannten Sehne.

**stringPos**  
Transform der sichtbaren Sehne (Notch).

**pullLevel**  
Wert zwischen 0 und 1, wie weit die Sehne gezogen wurde.

**activeHand**  
Interactor-Hand, die aktuell zieht.

**bowString**  
LineRenderer, der die Sehne visuell darstellt.

---

## Wichtige Methoden

**BeginPull()**  
Wird aufgerufen, wenn der Spieler die Sehne greift.

**EndPull()**  
Wird aufgerufen, wenn der Spieler loslässt. Übergibt das finale Zuglevel an den Pfeil.

**ComputePullLevel()**  
Berechnet das Zuglevel anhand der Handposition.

**UpdateBowString()**  
Aktualisiert die sichtbare Position der Sehne.

**SendHaptics()**  
Spielt Vibrationsfeedback ab.

---

## Events

**OnPullStart**  
Wird ausgelöst, sobald der Spieler beginnt zu ziehen.

**OnPullChanged(float)**  
Wird ausgelöst, wenn sich der Zuglevel verändert.

**OnReleased(float)**  
Wird ausgelöst, wenn der Spieler loslässt.

**OnPullEnd**  
Wird ausgelöst, nachdem die Sehne vollständig zurückgesetzt wurde.

