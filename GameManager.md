# GameManager

Der `GameManager` steuert zentrale Spielfunktionen wie Punktestand, Levelsystem,
Spielende und Neustart.  
Er dient als Singleton und ist dadurch von allen anderen Klassen aus erreichbar.

---

## Funktion

- Verwalten von Score und Highscore  
- Anzeigen von Score, Level und Game Over UI  
- Speichern des Highscores via PlayerPrefs  
- Berechnen des aktuellen Levels (alle 10 Punkte +1 Level)  
- Informieren des GhostManagers über das neue Level  
- Entfernen aller Geister beim Tod des Spielers  
- Pausieren des Spiels (Time.timeScale = 0)  
- Szene neustarten oder Spiel beenden  

---

## Variablen

### **scoreText**
TMP_Text zur Anzeige des aktuellen Scores.

### **highscoreText**
Zeigt den gespeicherten Highscore an.

### **levelText**
Gibt das aktuelle Level aus.

### **gameOverCanvas**
Game Over UI, das ein- und ausgeblendet wird.

### **score**
Aktueller Score des Spielers.

### **level**
Aktuelles Levelfortschritts-Level, verändert durch Score.

### **isGameOver**
Flag, das verhindert, dass nach dem Tod weiter Punkte gesammelt werden.

### **HIGHSCORE_KEY**
PlayerPrefs-Schlüssel zum Speichern des Highscores.

---

## Wichtige Methoden

### **Awake()**
- Initialisiert Singleton  
- Lädt Highscore  
- Setzt UI-Zustände  

---

### **AddScore(int)**
- Fügt Punkte hinzu  
- Aktualisiert Score-Anzeige  
- Prüft auf Highscore  
- Ruft `CheckLevelUp()` auf  

---

### **CheckLevelUp()**
- Level steigt alle 10 Punkte um 1  
- Aktualisiert Levelanzeige  
- Übergibt Level-Multiplikator an GhostManager  

---

### **PlayerDied()**
- Stoppt das Spiel  
- Zeigt Game Over UI  
- Entfernt alle Geister aus der Szene  

---

### **RestartGame()**
Startet die aktuelle Szene neu.

---

### **QuitGame()**
Beendet das Spiel (oder stoppt Editor Play Mode).

