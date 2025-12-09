# PlayerHitbox

Die Klasse `PlayerHitbox` dient als Kollisionsbereich des Spielers.  
Sie erkennt, wenn ein Geist den Spieler berührt, und löst anschließend das Game Over aus.

---

## Funktion

- Überwacht den Triggerbereich des Spielers (z. B. um den Kopf oder Körper).  
- Erkennt, ob ein Objekt mit dem Tag **"Ghost"** in diesen Bereich eintritt.  
- Informiert den GameManager, dass der Spieler gestorben ist.

Damit bildet die Hitbox das zentrale System für das Verlieren einer Runde.

---

## Variablen

Diese Klasse besitzt keine einstellbaren Variablen.  
Sie nutzt ausschließlich:

- Das **Collider-Trigger-Event**  
- Das **Tag-System** zur Identifikation eines Geistes  
- Den **GameManager** zur Steuerung des Game-Over-Zustands

---

## Wichtige Methoden

### OnTriggerEnter(Collider other)
Wird automatisch von Unity aufgerufen, wenn ein Collider den Trigger berührt.

Ablauf:
1. Prüft, ob das kollidierende Objekt den Tag "Ghost" besitzt.  
2. Wenn ja → `GameManager.Instance.PlayerDied()`  
3. Dadurch wird das Spiel beendet und der Game-Over-Bildschirm aktiviert.

---

## Voraussetzungen für die Funktion

Damit PlayerHitbox korrekt funktioniert, müssen folgende Bedingungen erfüllt sein:

- Der PlayerHitbox-GameObject-Collider muss **IsTrigger = true** gesetzt haben.  
- Geister müssen den Tag **"Ghost"** besitzen.  
- Der GameManager muss über `Instance` erreichbar sein.  
- Der Spieler sollte mindestens einen Collider besitzen, der diese Hitbox kapselt.



