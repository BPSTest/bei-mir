BEI MIR – Version 0.2 – kostenlose Veröffentlichung mit GitHub Pages

DATEIEN
- index.html: die App
- manifest.webmanifest: Angaben für die Installation als Web-App
- sw.js: Offline-Cache (Service Worker)
- icon-192.png und icon-512.png: App-Symbole

WICHTIGER DATENSCHUTZHINWEIS
Diese Testversion speichert keine Tagebuch- oder Profildaten dauerhaft. Inhalte bleiben nur im geöffneten Tab im Arbeitsspeicher und gehen beim Neuladen/Schließen verloren. Bitte in dieser Version keine echten vertraulichen Gesundheitsdaten eingeben.
Das GitHub-Repository muss für kostenlose GitHub-Pages-Nutzung bei einem persönlichen GitHub-Free-Konto öffentlich sein. Die App-Dateien sind dann öffentlich abrufbar. Es werden keine persönlichen Einträge an GitHub übertragen, solange keine entsprechende Speicherfunktion eingebaut ist.

VERÖFFENTLICHEN (am einfachsten am Computer; geht auch im Browser auf dem iPhone)
1. Bei https://github.com ein kostenloses Konto erstellen bzw. anmelden.
2. Oben rechts auf + und dann „New repository“.
3. Repository name: bei-mir-app
4. „Public“ auswählen und „Create repository“.
5. „Add file“ > „Upload files“ wählen.
6. Alle Dateien aus diesem Ordner hochladen (nicht den Ordner selbst): index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png und README_GITHUB_PAGES.txt.
7. Unten „Commit changes“ wählen.
8. Im Repository „Settings“ > „Pages“ öffnen.
9. Unter „Build and deployment“ bei „Source“ „Deploy from a branch“ wählen.
10. Bei „Branch“: „main“ und „/(root)“ wählen, dann „Save“.
11. Warten, bis GitHub Pages veröffentlicht hat. Die Adresse lautet normalerweise:
    https://DEIN-GITHUB-NAME.github.io/bei-mir-app/

AUF DEM IPHONE INSTALLIEREN
1. Den veröffentlichten Link direkt in Safari öffnen (nicht in der Dateien-Vorschau und möglichst nicht im In-App-Browser).
2. In Safari auf das Teilen-Symbol tippen (Quadrat mit Pfeil nach oben).
3. „Zum Home-Bildschirm“ wählen. Falls nötig in der Liste nach unten scrollen bzw. „Aktionen bearbeiten“ öffnen.
4. „Hinzufügen“ tippen.

AUF SAMSUNG/ANDROID
1. Link in Chrome öffnen.
2. Browser-Menü (drei Punkte) öffnen.
3. „Installieren“ oder „Zum Startbildschirm hinzufügen“ wählen.

HINWEISE
- GitHub Pages ist kostenlos, benötigt aber ein öffentliches Repository bei einem persönlichen Free-Konto.
- Änderungen an Dateien werden nach erneutem Commit veröffentlicht. Der Browser kann die alte Version kurz aus dem Cache anzeigen; dann die Seite neu laden bzw. App vollständig schließen und erneut öffnen.
- Die PWA kann offline starten, sobald sie einmal online geladen wurde.
- Das ist ein Selbsthilfe-Prototyp, kein Ersatz für Psychotherapie und kein Krisendienst.
