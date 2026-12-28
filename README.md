# Documentaries from files and archives: video from data

JavaScript and Python project that turns a script, archive material and geodata into finished documentaries in 4K at 50 frames per second.

Personal project by Mehmet Emir Zeyrek for his own English YouTube channel. The channel has been online since December 2026, with seven episodes so far. This repository presents the project; the source code is not public.

![Animated map with Greenland, the USA and Moscow](bilder/karte.jpg)

## How it works

```mermaid
flowchart LR
  D[Script as data] --> C[Drawing on canvas]
  A[Archive material] --> C
  G[Geodata] --> C
  C --> H[Headless Chrome, frame by frame]
  H --> F[FFmpeg]
  T[Speech output EN and TR] --> F
  F --> V[4K video]
```

- **Drawing in the browser:** maps, chapter cards and text are drawn on an HTML canvas. A Node.js program fetches every frame and passes it on to FFmpeg.
- **Parallel rendering:** the video is split into segments that several processes draw at the same time. After an interruption it continues where it stopped.
- **Only changes are rendered again:** after a correction the affected segments are regenerated and inserted into the finished video without loss of quality.
- **Languages:** audio in English and Turkish, plus titles, descriptions and thumbnails in 22 languages.

| Chapter card | Archive footage |
|---|---|
| ![Chapter card Iceworm](bilder/kapitel.jpg) | ![Vehicles on the ice, US Army film](bilder/archiv.jpg) |

Archive footage: US Army film, public domain. Map data: Natural Earth.

## How the content is handled

The videos are based on court files, reports by public authorities and released documents. Allegations are named as allegations, victims stay anonymous. AI-generated scenes are labelled as a reconstruction on screen.

## Technologies

JavaScript (HTML canvas, Node.js, headless Chrome), Python, FFmpeg, Google Cloud Text-to-Speech.

## Development

Developed with AI assistance.
