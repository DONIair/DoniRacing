# DoniRacing

**DoniRacing** ist ein browserbasiertes 3D-Rennspiel im Stil eines modernen Grand-Prix-Rennens. Statt eines klassischen Rennspiel-Menüs steigt man direkt in eine Lobby ein, wählt eine Strecke und tritt solo oder gemeinsam mit anderen Fahrern an.

Das Spiel wird vollständig im Browser dargestellt und bietet eine modellierte Rennwagenansicht, eine dynamische Kamera, Startampeln, Zeitmessung und einen übersichtlichen Rennstand.

## Das Spielerlebnis

- Realistisch wirkende 3D-Rennstrecken mit Fahrbahn, Leitplanken, Randzonen und Streckendekoration
- Fünf Rundstrecken mit unterschiedlichen Herausforderungen:
  - **Club-Rundkurs**
  - **Leichtathletik-Oval**
  - **Alpine GP**, **Coastal GP** und **Forest GP** als fiktive Grand-Prix-Strecken
- Rennen über 3, 5 oder 10 Runden
- Sichtbare Geschwindigkeits-, Runden- und Zeitwerte
- Live-Anzeige des Schadens am Fahrzeug
- Totalschaden bei 100 % führt zum Ausscheiden
- Platzierungstabelle für alle aktiven Fahrer

## So wird gefahren

Der Wagen reagiert auf Gas, Bremse und Lenkbewegungen. Auf der Strecke lässt sich Tempo gewinnen; wer von der Fahrbahn abkommt, wird langsamer und verliert leichter die Kontrolle. Leitplanken bremsen den Wagen ab, lassen ihn zurückprallen und erzeugen sichtbaren Schaden.

- **Pfeiltaste nach oben:** Beschleunigen
- **Pfeiltaste nach unten:** Bremsen oder rückwärts fahren
- **Pfeiltaste links/rechts:** Lenken
- **R:** Wagen hinter der Ziellinie auf die Strecke zurücksetzen

Das Zurücksetzen verändert den Rundenstand nicht. Das Rennen wird über Vorwärtsüberquerungen der Start-/Ziellinie gezählt; eine Rückwärtsüberquerung zieht eine Runde ab.

## Solo und Multiplayer

### Allein fahren

Im Solo-Modus kann jede Strecke in Ruhe erkundet und gefahren werden. Beim Rennstart zählt die ausgewählte Rundenanzahl; am Ende werden die Gesamtzeit und das Zielergebnis angezeigt.

### Gemeinsam fahren

Bis zu acht Spieler können in einem privaten Rennraum fahren:

1. Jeder Spieler gibt einen Namen ein.
2. Der Gastgeber erstellt einen Raum und erhält einen sechsstelligen Code.
3. Die Mitfahrer treten mit diesem Code bei.
4. Der Gastgeber wählt Strecke und Rundenanzahl.
5. Gemeinsam startet das Rennen nach der Startampel.

Verbindungsdetails werden direkt zwischen den Browsern ausgetauscht. Öffentliche Rennen können außerdem in einer Lobby angezeigt werden, damit andere Spieler den Raum finden und beitreten können.

In Multiplayer-Rennen erkennt der Rennleiter Zusammenstöße. Beim Aufeinanderfahren scheidet das langsamere Fahrzeug aus. Durch das Erreichen der Ziellinie gewinnen Fahrer das Rennen, wenn sie die gesamte Rundenanzahl vor ihren Mitstreitern abgeschlossen haben.

## Rennstrecken

Die Strecken sind als geschlossene Strecken mit unterschiedlichen Kurven, Höhenlinien und Umgebungen gestaltet:

| Strecke | Charakter |
| --- | --- |
| Club-Rundkurs | Kurzer, übersichtlicher Rundkurs für schnelle Duelle |
| Leichtathletik-Oval | Breit ausgelegte Linie mit langen Kurven |
| Alpine GP | Technische Bergstrecke mit engeren Richtungswechseln |
| Coastal GP | Küstenkulisse mit offenen Teilen und weiten Kurven |
| Forest GP | Waldstrecke mit dichtem Streckeneindruck und vielen Kurven |

## Technik

- HTML, CSS und JavaScript
- Three.js für 3D-Grafik, Fahrzeuge, Strecken, Licht und Kamera
- PeerJS für die Verbindung der Spieler
- Node.js für die Bereitstellung der Seite und der öffentlichen Rennlobby
- Server-Sent Events für Live-Aktualisierungen der Lobby
