# ArrowSpawner

Spawnt automatisch Pfeile, sobald der Spieler den Bogen greift.

## Verantwortlichkeiten
- erzeugt neue Pfeile (ArrowPrefab)
- platziert Pfeil am NotchPoint
- zerstört Pfeil wenn Spieler Bogen loslässt
- verknüpft Pfeil mit XRPullInteractable für die Schusskraft

## Wichtige Variablen
- arrowPrefab: Modell des Pfeils
- notchPoint: Position, an der Pfeil sitzt
- spawnDelay: kurze Verzögerung nach dem Greifen

## Ablauf
1. Spieler greift Bogen → Timer startet
2. Pfeil wird nach kurzer Verzögerung erstellt
3. Beim Loslassen des Bogens → Pfeil verschwindet

## Interaktionen
- nutzt ArrowLauncher.Initialize()
- lauscht auf PullActionReleased des XRPullInteractable
