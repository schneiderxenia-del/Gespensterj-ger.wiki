# GhostDirector

Verwaltet das Spawning aller Geister.

## Aufgaben
- zufällige Spawn-Punkte auf Surface Collider
- Skalierung der Schwierigkeit über Zeit
- Level-Multiplikator durch GameManagerVR
- Ordnung der aktiven Geister

## Spawn-Logik
- dynamischer Spawn-Intervall
- erhöht maximale Geistanzahl je nach Spielzeit
- verhindert Spawns nahe an anderen Geistern (Overlap-Check)

