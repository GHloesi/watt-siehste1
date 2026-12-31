# Watt siehste?

Ein Bilder- und Assoziationsspiel für 3 bis 10 Personen mit 64 illustrierten Traumkarten, fünf Handkarten pro Person und optionalem Sprachchat. Eine Proberunde mit zwei simulierten Gästen ist auch alleine möglich.

![Zwölf der 64 Traumkarten](Vorschau.jpg)

## Auf GitHub Pages einrichten

1. Lege unter [github.com/new](https://github.com/new) ein leeres öffentliches Repository namens `watt-siehste` an. Das Paket enthält bereits eine README.
2. Entpacke die ZIP-Datei. Öffne das Verzeichnis, in dem du `index.html` siehst.
3. Wähle im neuen Repository **uploading an existing file** oder **Add file → Upload files**. Ziehe den gesamten Inhalt einschließlich des Ordners `karten` hinein. Speichere mit **Commit changes**. Die optionale leere Datei `.nojekyll` ist auf manchen Geräten ausgeblendet.
4. Prüfe, dass `index.html` und `karten` direkt nebeneinander auf der obersten Ebene liegen. Öffne `karten` und prüfe, ob die Dateien `001.webp` bis `064.webp` vorhanden sind.
5. Öffne **Settings → Pages**. Wähle unter **Build and deployment** die Quelle **Deploy from a branch**, deinen Standardbranch (meist `main`) und **/ (root)**. Klicke auf **Save**.
6. Öffne nach der Veröffentlichung die unter **Pages** angezeigte Website. Die Adresse lautet üblicherweise `https://DEIN-GITHUB-NAME.github.io/watt-siehste/`.

[Anleitung von GitHub](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Erster Test

Öffne **Proberunde ohne Anmeldung** und dann **Karten verteilen**. Du erhältst fünf Bilder. Gib einen kurzen Hinweis ein, tippe auf eine Karte und bestätige. Die simulierten Gäste wählen zufällig. Sie interpretieren weder Bilder noch Hinweise.

Siehst du keine Bilder, prüfe die Groß- und Kleinschreibung des Ordners `karten` und die dreistelligen Dateinamen. Es ist kein Installations- oder Build-Schritt nötig.

## Gemeinsam spielen

- Die Spielleitung gibt ihren Namen ein, öffnet den Raum und tippt auf den Code, um den Einladungslink zu kopieren. Teilt diesen Link nur mit der Spielgruppe.
- Gäste betreten den Raum und wählen einen Namen sowie eine zweistellige Spiel-PIN. Ab drei verbundenen Personen kann die Spielleitung die Karten verteilen.
- Wer erzählt, gibt einen Hinweis und wählt ein Bild. Alle anderen legen verdeckt eine passende Karte dazu. Dann wählen sie aus der gemischten Galerie das vermutete Original. Niemand stimmt für das eigene Bild.
- Für richtiges Raten gibt es drei Punkte. Jede Stimme für die eigene Ablenkung bringt einen weiteren Punkt. Wer erzählt, bekommt vier Punkte, wenn mindestens eine Person richtig und mindestens eine falsch geraten hat.
- Sobald jemand mindestens 30 Punkte erreicht, gewinnt der höchste Punktestand. Gleichstände sind möglich.

## Verbindung und Privatsphäre

Der Starttab hält die Partie offen. Schließen oder Neuladen dieses Tabs beendet sie. Bei einer Unterbrechung zuerst ↻ probieren. Gäste können auch den Raum erneut betreten, ihren Offline-Namen wählen und die Spiel-PIN eingeben. Bis der Name erscheint, können etwa 30 Sekunden vergehen. Die PIN ist eine einfache Platzreservierung. Verwende dafür keine anderweitig genutzte Geheimzahl.

Die Website und die Karten sind öffentlich. Die Spielleitung verwaltet die Zuordnung der Karten im Browser. Für die Vermittlung der WebRTC-Verbindungen wird der öffentliche PeerJS-Dienst verwendet. Das Spiel benötigt keinen eigenen Backend-Server. Die PeerJS-Bibliothek ist in der HTML-Datei enthalten. Ihre Lizenz steht in [PeerJS-LICENSE.txt](PeerJS-LICENSE.txt).

Der Sprachchat ist optional. Bei gemeinsamer Nutzung im gleichen Zimmer den Chat ausschalten oder Kopfhörer verwenden.
