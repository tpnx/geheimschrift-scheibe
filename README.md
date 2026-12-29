# Geheimschrift-Scheibe

Web-App, die Wörter mit einer drehbaren Buchstabenscheibe (Cäsar-Verschlüsselung) umwandelt.

## Benutzung

1. Schlüssel einstellen, z. B. **A → H** (roter Buchstabe → blauer Buchstabe).
2. Buchstaben selbst an der Scheibe ablesen, oder „Wörter eintippen“ aufklappen und die App umwandeln lassen.
3. Ergebnis ablesen oder kopieren.

Beispiel mit A → H: `D` wird zu `K`, `HALLO` wird zu `OHSSV`.

„Bildschirm anlassen“ verhindert, dass sich das Display abschaltet, solange die Seite offen ist.

Über „Richtung“ lässt sich auch von Blau nach Rot zurückwandeln.
Ä, Ö, Ü und ß werden zu AE, OE, UE und SS. Zahlen und Satzzeichen bleiben unverändert.

## Auf GitHub Pages veröffentlichen

1. Neues Repository anlegen und `index.html` sowie `README.md` hochladen.
2. **Settings → Pages** öffnen.
3. Unter **Source** „Deploy from a branch“ wählen, dann Branch `main` und Ordner `/ (root)`. Speichern.
4. Nach kurzer Zeit läuft die App unter `https://<benutzername>.github.io/<repository>/`.

Kein Build, keine Abhängigkeiten: `index.html` lässt sich auch direkt im Browser öffnen.
