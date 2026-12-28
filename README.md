# color-lab
Color Lab — Bild-Farbpalette & Präzisions-Colorpicker (DE / EN)

Ein schlankes, zweisprachiges Browser-Werkzeug (100 % Client-Side, ohne Server-Upload), mit dem sich aus jedem Bild, Logo oder Screenshot sofort die 6 wichtigsten Hauptfarben extrahieren und beliebige Einzelpixel per Zoom-Lupe auslesen lassen.
🔗 Live-Demo: https://larissawimmer.github.io/color-lab/

Funktionen im Überblick

• Bild-Upload, Zwischenablage & Beispielgrafik: Bilder per Drag & Drop, Dateiauswahl oder direkt per Strg + V einfügen – oder mit einem Klick die integrierte Circuit-Beispielgrafik testen.
• Automatische 6-Farben-Palette: Erkennt die 6 dominanten Farben inklusive verständlicher Farbnamen für Laien, HEX- und RGB-Werten sowie 1-Klick-Kopierfunktion.
• Präzisions-Colorpicker mit Zoom-Lupe & Zoom-Stufen: Freies Auslesen einzelner Pixel auf Desktop und Touchscreens mit vergrößerter Lupe, Fadenkreuz und Zoom-Steuerung.
• Live-UI-Vorschau & dynamischer Kontrast-Fallback: Zeigt direkt, wie die gewählte Palette in einer echten UI-Karte wirkt, und passt Button-Kontraste (#142e62) automatisch an helle Pick-Farben an.
• 1-Klick-Export: Komplette Palette als einfache HEX-Liste oder als fertige :root-CSS-Variablen kopieren.

Tech-Stack & Qualitätssicherung

• Architektur: Single-File Web-App (HTML5, CSS3, Vanilla JavaScript, HTML5 <canvas>), null externe Abhängigkeiten, vollständige Datenhoheit im Browser.
• UI/UX & Typografie: Konsistentes Dark-Mode-Design (#03060C / #070D15), strikte 3×3-Typografie-Hierarchie (Poppins), genormte 42px-Buttons und mobile-optimiertes Responsive-Layout.
