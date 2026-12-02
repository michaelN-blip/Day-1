# REDLINE Training

Trainings-App im Stil eines rot beleuchteten Boutique-Studios: dunkel, rotes Licht, harte Intervalle.
Eine einzige Web-App (HTML/CSS/JS, keine Abhängigkeiten), installierbar als PWA auf dem Handy.

## Funktionen

- **Athlet 4 Wochen**: fester 4-Wochen-Plan für Fortgeschrittene mit Hanteln (bis 24 kg), Laufband und Reformer –
  Beine & Sprungkraft, Sprints + Core, Reformer-Mobility + Lauf, Oberkörper-Power, Tempolauf, langer Lauf,
  Woche 4 mit Leistungstest (Vorher/Nachher-Vergleich im Plan).
- **Programme**: Ironman, Marathon, Schnelligkeit, Explosivität, Ausdauer und Red Room HIIT (Laufband + Floor).
- **Plan-Generator**: Ziel, Niveau, Trainingstage pro Woche und Wettkampfdatum → periodisierter Plan
  (Grundlage, Aufbau, Spitze, Tapering) mit Entlastungswoche alle 4 Wochen und Wettkampftag.
- **Übungsbibliothek**: 55 Übungen (inkl. Reformer) mit animierten Strichfiguren, Ausführung, Muskeln, Dosierung und Coaching-Tipp.
- **Workout-Player**: Vollbild-Timer mit Intervallen, Runden, Zielzonen, Signaltönen; das rote Licht wird mit der Zone intensiver.
- **Zonen**: Puls (Karvonen), Lauf-Pace, Rad-Watt (FTP) und Schwimm-Pace (CSS) aus deinem Profil.
- **Tracking**: Wochenvolumen nach Sportart, 7/28-Tage-Statistik, Aktivitätenliste, manuelle Einträge.
- **Garmin**:
  - Live-Herzfrequenz per Bluetooth (Uhr auf „Herzfrequenz übertragen“ stellen; Chrome/Edge auf Android, Windows, macOS).
  - Import von `.fit`, `.zip` (Garmin „Original exportieren“), `.gpx` und `.tcx`.
  - Export jeder Einheit als strukturiertes **FIT-Workout** (Intervalle, Wiederholungen, Pulszonen) → per USB in `GARMIN/NewFiles`.
  - Export des ganzen Plans als Kalender (`.ics`).
  - Automatische Synchronisierung mit Garmin Connect erfordert das offizielle Garmin Connect Developer Program und einen Server – siehe Garmin-Tab.

Alle Daten bleiben lokal im Browser (Backup/Restore als JSON im Profil).

## Starten

```bash
python3 -m http.server 8080
# dann http://localhost:8080 öffnen
```

Oder per GitHub Pages veröffentlichen (Settings → Pages → Branch wählen). Web-Bluetooth und Installation als App
funktionieren nur über `https://` oder `localhost`.
