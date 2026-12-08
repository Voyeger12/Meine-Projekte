# Meine Projekte

Sammlung früher Übungsprojekte aus meiner Umschulung zum Fachinformatiker für Anwendungsentwicklung. Die eigenständigen Programme zeigen verschiedene Ansätze für Konsolenoberflächen, grafische Oberflächen und lokale Datenhaltung. Weitere Projekte finden sich auf meinem [GitHub-Profil](https://github.com/Voyeger12).

## Beispiele im Repository

| Beispiel | Umsetzung | Zusätzliche Abhängigkeit |
| --- | --- | --- |
| [Nachrichtenplattform](news.py) | Konsolenprogramm mit lokaler SQLite-Datenbank | `pwinput` |
| [CSV-Nachrichtenplattform](Content_Plattform_Branch_2.0.py) | Konsolenoberfläche mit Artikeln aus [`data.csv`](data.csv) | `colorama` |
| [RPG-Inventar](Inventar%20Manager%20Final.py) | Desktop-Oberfläche für Gegenstände und einen lokalen Spielstand | Tkinter und `customtkinter` |
| [Tetris-Übung](tetris.py) | Grafik, Tastatureingabe und Spiellogik mit Pygame | `pygame` |
| [Statische Webseite](Meine%20website%20Final%20Github.html) | Eigenständige HTML-Seite | Browser |

## Lokal starten

Die Python-Beispiele werden einzeln aus dem Repository-Ordner gestartet. Für die CSV-Nachrichtenplattform mit Python 3 und einer virtuellen Umgebung ausführen.

```bash
python -m pip install colorama
python Content_Plattform_Branch_2.0.py
```

Die HTML-Datei lässt sich direkt im Browser öffnen. Die Beispiele enthalten keine gemeinsame Build-Konfiguration oder automatisierte Testsuite.

[Lizenzdatei (CC0 1.0)](LICENSE)
