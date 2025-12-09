# Projekt-Setup

Diese Seite beschreibt alle technischen Voraussetzungen und Einstellungen, die notwendig sind, um das VR-Spiel „Gespensterjäger“ erfolgreich zu öffnen, auszuführen und weiterzuentwickeln.

---

## Unity Version
- Unity 6000.2.4f1 (HDRP/URP: nein)
- XR Interaction Toolkit (Version 3.2.1)
- OpenXR Plugin aktiv

## Eingesetzte Unity-Pakete
- **XR Interaction Toolkit**
- **XR Plugin Management**
- **OpenXR**
- **TextMeshPro**

---

# 2. Projektstruktur (Assets-Ordner)

Assets/
│
├─ Animated Hands/ → VR Handmodelle & Animationen
├─ Cartoon_Weapon_Pack/ → Bogen & Pfeil-Ressourcen
├─ ghost/ → Ghost Prefabs & Materialien
├─ GhostCharacter_Free/ → weitere Modelle
├─ Scenes/ → Hauptszene: "Main Scene"
├─ Scripts/ → Alle Spielscripts
│ ├─ ArrowSpawner.cs
│ ├─ ArrowLauncher.cs
│ ├─ XRPullInteractable.cs
│ ├─ GameManagerVR.cs
│ ├─ GhostAI.cs
│ ├─ GhostDirector.cs
│ ├─ HideAfterTime.cs
│ ├─ PlayerHitbox.cs
│ └─ (weitere Helfer)
├─ Resources/
├─ Prefabs/
├─ Material/
├─ MetaXR/
├─ Oculus/ (falls vorhanden)
└─ TextMeshPro/

# 3. Tags

**Arrow**: Alle Pfeile, die Geister treffen können
**Ground**: Boden für GhostAI-Raycast
**Ghost**: Gegnerobjekte zur Scorewertung & PlayerHitbox
**LeftHand**: Wird vom XRPullInteractable/Interactor benötigt

---

# 4. Layers

Ground: Bodenflächen für Geister
Bow: Bogen Interaktionsobjekt
Arrow: Pfeile
Player: XR Rig, PlayerHitbox

Diese Zuordnung sorgt dafür, dass:
- GhostAI Boden korrekt erkennt (Raycast LayerMask)
- Pfeile korrekt Kollisionen erkennen
- PlayerHitbox nur Geister reagiert
- XR Interactables sauber funktionieren


