[README.md](https://github.com/user-attachments/files/35767332/README.md)
# Fit in… Türkisch – interaktive Übungen

Begleit-App zum Selbstlernlehrgang „Fit in… Türkisch“ (30 Lektionen, A1 bis B1-Einstieg) von Ulrich Schmalz.

## Veröffentlichen mit GitHub Pages

1. Repository `fit-in-tuerkisch` im Konto `ulrichschmalz-cloud` anlegen (öffentlich).
2. `index.html` (und diese README) hochladen.
3. Settings › Pages › Source: „Deploy from a branch“, Branch `main`, Ordner `/ (root)` › Save.
4. Nach 1–2 Minuten ist die App erreichbar unter
   https://ulrichschmalz-cloud.github.io/fit-in-tuerkisch/

Die QR-Codes im PDF verweisen bereits auf diese Adressen:

- `?l=1` … `?l=30` – Lektionen (Dialog, Karteikarten, Hörquiz, Lücken, Satzbau, Übersetzen, Sprechtraining, Kultur)
- `?h=zk`, `?h=uek`, `?h=ak` – Hörverstehen der Zwischen-, Übungs- und Abschlussklausur
- `?s=zk`, `?s=uek`, `?s=ak` – Sprechteil der Klausuren mit Aufnahme und Selbstbewertung

## Technik

- Eine einzige Datei, keine Server-Komponente.
- Stimmen: Web Speech API mit den türkischen Stimmen des Geräts (am natürlichsten in Edge: „Emel“/„Ahmet“, in Chrome: „Google Türkçe“); Grundtempo A1 80 %, A2 90 %, B1 100 %, per Regler anpassbar.
- Aufnahme: MediaRecorder (bleibt lokal); Spracherkennung (Chrome/Edge) zum Abgleich mit dem Zielsatz.
- Fortschritt („Tulpen“) wird im Browser (localStorage) gespeichert.
