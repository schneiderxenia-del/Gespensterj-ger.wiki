# PlayerHitbox

Löst Game Over aus, wenn ein Geist den Spieler berührt.

## OnTriggerEnter()
- erkennt Objekte mit Tag "Ghost"
- ruft GameManagerVR.Instance.PlayerDied() auf
