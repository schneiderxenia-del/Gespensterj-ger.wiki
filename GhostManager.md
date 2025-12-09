# GhostManager

Der `GhostManager` steuert das Spawnen, Platzieren und die Schwierigkeitssteigerung der Geister.  
Er kontrolliert, wie viele Geister gleichzeitig existieren dürfen, wie schnell sie erscheinen und ob Spawnpunkte gültig sind.

---

## Funktion

- Spawnt Geister zufällig auf einer festgelegten Fläche (Collider).
- Verhindert Überlappungen durch Mindestabstand.
- Erhöht die maximale Zahl gleichzeitig aktiver Geister über die Zeit.
- Beschleunigt die Spawnrate dynamisch (Difficulty Ramp).
- Richtet Geister auf den Spieler aus.
- Entfernt zerstörte Geister automatisch aus der Alive-Liste.

---

## Variablen

### surfaceCollider  
Collider der Fläche, auf der Geister erscheinen dürfen.

### ghostPrefab  
Prefab des Geistes, der gespawnt wird.

### minEdgeDistance  
Mindestabstand zum Rand der Spawnfläche.

### extraOffsetAboveSurface  
Vertikaler Offset, damit Geister leicht über dem Boden schweben.

### minSpacing  
Minimale Distanz zwischen Geistern, um Überschneidungen zu vermeiden.

### overlapCheckLayers  
Layer, die zur Abstandsprüfung berücksichtigt werden.

### baseMaxAlive  
Anzahl an Geistern, die zu Beginn maximal gleichzeitig existieren.

### maxAliveIncreasePerMinute  
Erhöhung des Ghost-Limits pro Minute.

### spawnIntervalAtStart / spawnIntervalAtMax  
Start-Spawnrate und maximal beschleunigte Spawnrate.

### difficultyRampMinutes  
Zeit in Minuten, bis die maximale Schwierigkeit erreicht ist.

### playerHead  
Transform des Spielers, damit neue Geister in seine Richtung schauen.

### spawningEnabled  
Gibt an, ob aktuell gespawnt werden soll.

### levelMultiplier  
Vom GameManager gesetzt; erhöht die Schwierigkeit zusätzlich pro Level.

---

## Wichtige Methoden

### StartSpawning()
Aktiviert das gesamte Spawn-System.

### Update()
Wird jeden Frame ausgeführt:
- Berechnung der aktuellen Schwierigkeitsstufe  
- Überprüfung, ob ein neuer Geist entstehen darf  
- Entfernen nicht mehr existierender Geister aus der Alive-Liste  
- Start eines Spawnversuchs, wenn Bedingungen erfüllt sind

### TrySpawn(out GameObject spawned)
Versucht, einen Geist an einem gültigen Punkt zu erzeugen.

Ein Spawn ist möglich, wenn:
1. Ein Punkt auf der Oberfläche per Raycast getroffen wurde  
2. Der Punkt genügend Abstand zu anderen Geistern hat  
3. Der Geist über dem Boden korrekt platziert werden kann  
4. Der Geist zum Spieler ausgerichtet werden kann

### TryGetRandomHitOnSurface(out hit)
Ermittelt einen zufälligen Punkt auf der Spawnfläche über Raycast.

---

## Interne Abläufe

### Difficulty Ramp
Erhöht kontinuierlich die Schwierigkeit:
- Mehr Geister gleichzeitig möglich  
- Schnellere Spawnrate  
- Multiplikation durch das Level (GameManager)

### Spawnvalidierung
Jeder potenzielle Spawnpunkt wird geprüft:
- Gültiger Raycast-Treffer?  
- Mindestabstand zu anderen Geistern?  
- Genug Platz um das Prefab?  
- Korrekte Ausrichtung auf den Spieler möglich?

---

## Zusammenspiel mit anderen Systemen

- **GhostAI** meldet Treffer → GameManager erhält Punkte.  
- **GameManager** setzt bei Game Over den Spawnprozess außer Kraft.  
- **GameManager** verändert über `levelMultiplier` die Spawnrate.


