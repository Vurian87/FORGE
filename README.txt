FORGE 0.4.2 – Portionsvorschau
Live-Berechnung der Portionswerte. Basiswerte bleiben pro 100 g/ml.
FORGE 0.4 – Mobile Beta

Vor dem Update in 0.3 unter Profil ein JSON-Backup exportieren.
Windows: ZIP entpacken, index.html öffnen. Für Offline-PWA und Kamera HTTPS oder localhost verwenden.
Hosting: Die entpackten App-Dateien (nicht das persönliche Backup!) auf einem statischen HTTPS-Host veröffentlichen, z.B. GitHub Pages oder Netlify. Kein Backend nötig. Auf dem iPhone die HTTPS-Adresse in Safari öffnen, Teilen > Zum Home-Bildschirm. App starten und bei Bedarf Backup unter Profil importieren. Daten sind an Browser/Installation und Origin gebunden; nicht automatisch synchronisiert.
Offline: Erst online öffnen und unter Profil prüfen, ob Offline-App aktiv ist. Dann Flugmodus testen. Produktabfragen benötigen Internet. Kamera-Barcodeerkennung benötigt BarcodeDetector; Safari unterstützt diese API nicht zuverlässig, daher EAN manuell eingeben. Fotos können über die Dateiauswahl aufgenommen werden, abhängig vom Gerät.
Neu: mobile Layoutregeln, Apple-Touch-Icon, Pausentimer (visuell, keine Hintergrundbenachrichtigung), Grund-/Gesamtumsatzschätzung, zusätzliche Übungen, Speicherstatus.
Nicht enthalten: KI-Geräteerkennung, anatomische Grafiken, automatische langfristige Verbrauchsschätzung. Kein öffentliches Hosting eingerichtet. Syntax geprüft; Browser-Test durch Umgebung blockiert, iPhone-Test offen. Regelmäßig Backups sichern.

0.4.1: Scanner nutzt ZXing via jsDelivr (Internet erforderlich beim Laden). Foto und Live-Scan auf iPhone noch testen. Backup vor Update. index.html und sw.js im bestehenden Repository ersetzen.
