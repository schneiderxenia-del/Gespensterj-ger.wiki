# GameManagerVR

Zentrale Steuerungsinstanz für das gesamte Spiel.

## Hauptfunktionen
- Score-System
- Highscore Verwaltung
- Levelberechnung
- Game Over Logik
- Neustart / Spiel beenden

## Lebenszyklus
Awake():
- lädt Highscore
- UI initialisieren
- Canvas ausblenden

AddScore():
- erhöht Score
- aktualisiert Highscore
- triggert LevelUp bei Erreichen bestimmter Punkte

PlayerDied():
- stoppt Spiel
- zeigt Game Over
- entfernt alle Geister

