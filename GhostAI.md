# GhostAI

Steuert Verhalten eines Geistes.

## Funktionen
- folgt dem Spieler (HMD)
- schwebt leicht über dem Boden
- greift an, sobald Spieler zu nah ist
- stirbt durch Treffer eines Pfeils

## Physik
- kein Rigidbody, reine Transform-Bewegung
- Raycasts für Bodenhöhe

## Beschuss
OnTriggerEnter():
- erkennt Pfeile
- reduziert Health
- meldet Score an GameManagerVR

