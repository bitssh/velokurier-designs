# Velokurier Website: 3 Designrichtungen (Stand 21.12.2026)

Kopie des Design-Canvas https://claude.ai/artifact/PZ14ER5gkcqgfA3EU6XcYz, Version 1797026491-6c23.

## So öffnen

Doppelklick auf **index.html**. Von dort führen Links zu allen Seiten. Oder direkt:

- `A_Flyer-Pop.html`, `B_Stadtplan.html`, `C_Nachtfahrt.html`: die Seiten am Desktop
- `*_Handy_dunkel.html` (hell/dunkel per Schalter im Header; `*_Handy_hell.html` liegt noch im Ordner): die Seite im Handy-Rahmen (390 x 844), darin scrollen
- `Routenplaner.html`: der gemeinsame Routenplaner allein

Funktioniert in Chrome, Edge und Firefox ohne Internet und ohne Server. Der Routenplaner,
das Handy-Menü und der Schalter Hell / Dunkel / System funktionieren. Das Anfrageformular
verschickt nichts (nur Entwurf).

Tipp: Fenster schmaler ziehen oder in den Entwicklertools (F12) die Handy-Ansicht wählen,
dann zeigt die Desktop-Seite ihr Handy-Layout.

## Ordner

- `assets/`: Fotos, Logos, Waschbär, pinkes Rad, die zwei OpenStreetMap-Karten für B (© OpenStreetMap-Mitwirkende, ODbL)
- `fonts/`: Schriften lokal (Archivo, Barlow, Barlow Semi Condensed, Big Shoulders Display, Inter, JetBrains Mono; SIL Open Font License)
- `project/`: die Original-Canvas-Dateien (`.dc.html`, `canvas.json`). Die brauchen den Canvas und
  zeigen im Browser direkt geöffnet keine Bilder und alle Menüs auf einmal. Nicht direkt öffnen.
- `bilder/`: Waschbär als Vektor, pinkes Rad freigestellt (Quelldateien)

Die `.html`-Seiten enthalten eine kleine Nachbildung der Canvas-Laufzeit (mit Preact, MIT-Lizenz).
Sie sind Ansichtskopien, nicht der Code für die echte Website.

Einziger Unterschied zum Canvas: In C werden auf schmalen Bildschirmen das Desktop-Menü und
"Kurier buchen" ausgeblendet, wie es das Design vorsieht. Im Canvas-Quelltext von C überstimmt
eine Inline-Angabe (display) diese Ausblend-Regeln; das wird dort noch korrigiert.

## Neu am 21.12.2026: Logo als Vektor

Aus `data/archive-2024/site/images/velologo.jpg` nachgezeichnet, Hintergrund transparent (in `assets/`):

- `velologo.svg`: Originalfarben (grünes Kettenblatt, weiße Schrift mit schwarzem Rand)
- `velologo-sw.svg`: schwarz-weiß, Kettenblatt und Kurbeln schwarz
- `velologo-text.svg`: nur die Schrift, ganz schwarz

In Design A steht das Logo statt der Überschrift "Der Fahrradkurier für Kassel." im grünen Kopfbereich
(hell und dunkel gleich): am Desktop (`A_Flyer-Pop.html`) `velologo-sw.svg`, am Handy
(`A_Flyer-Pop_Handy_dunkel.html` und `_hell.html`) `velologo-text.svg`. Das Logo im Header ist unverändert.
Die Canvas-Dateien in `project/` sind unverändert.
