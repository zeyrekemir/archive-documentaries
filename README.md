# Classified Constant: Dokumentationen aus Akten und Archiven

JavaScript- und Python-Projekt, das aus einem Drehbuch, Archivmaterial und Geodaten fertige Dokumentationen in 4K mit 50 Bildern pro Sekunde erzeugt.

Eigenes Projekt von Mehmet Emir Zeyrek für den englischsprachigen YouTube-Kanal [Classified Constant](https://www.youtube.com/@CLASSIFIEDCONSTANT). Der Kanal ist seit Dezember 2026 online, bisher sind sieben Folgen erschienen. Dieses Repository zeigt das Projekt; der Quellcode ist nicht öffentlich.

**Ergebnis ansehen:** [Folge 7 über Camp Century in Grönland](https://youtu.be/Aekgr-62pQA)

![Animierte Karte mit Grönland, den USA und Moskau](bilder/karte.jpg)

## Ablauf

```mermaid
flowchart LR
  D[Drehbuch als Daten] --> C[Zeichnen auf Canvas]
  A[Archivmaterial] --> C
  G[Geodaten] --> C
  C --> H[Headless Chrome, Bild für Bild]
  H --> F[FFmpeg]
  T[Sprachausgabe EN und TR] --> F
  F --> V[4K-Video]
```

- **Zeichnen im Browser:** Karten, Kapitelkarten und Texte entstehen auf einem HTML-Canvas. Ein Node.js-Programm ruft jedes Bild einzeln ab und gibt es an FFmpeg weiter.
- **Parallel rechnen:** Das Video wird in Abschnitte geteilt, die mehrere Prozesse gleichzeitig zeichnen. Nach einem Abbruch geht es an derselben Stelle weiter.
- **Nur Änderungen neu rechnen:** Nach einer Korrektur werden die betroffenen Abschnitte neu erzeugt und ohne Qualitätsverlust in das fertige Video eingesetzt.
- **Sprachen:** Ton auf Englisch und Türkisch, dazu Titel, Beschreibungen und Vorschaubilder in 22 Sprachen.

| Kapitelkarte | Archivaufnahme |
|---|---|
| ![Kapitelkarte Iceworm](bilder/kapitel.jpg) | ![Fahrzeuge auf dem Eis, Film der US-Armee](bilder/archiv.jpg) |

Archivaufnahme: Film der US-Armee, gemeinfrei. Kartendaten: Natural Earth.

## Umgang mit den Inhalten

Grundlage sind Gerichtsakten, Berichte von Behörden und freigegebene Dokumente. Vorwürfe werden als Vorwürfe benannt, Opfer bleiben anonym. Mit KI erzeugte Szenen sind im Bild als Rekonstruktion gekennzeichnet.

## Technik

JavaScript (HTML-Canvas, Node.js, Headless Chrome), Python, FFmpeg, Google Cloud Text-to-Speech.

## Entwicklung

Entwickelt mit Unterstützung von KI.
