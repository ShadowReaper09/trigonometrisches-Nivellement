# Trigonometrisches Nivellement

Digitales Feldbuch mit Auswertung für das trigonometrische Nivellement. Eine einzige Datei (`index.html`), läuft offline in jedem Browser – auf Laptop, Tablet oder Handy.

## Benutzung

`index.html` im Browser öffnen. Alle Eingaben werden bei jeder Änderung im Browserspeicher (localStorage) des Geräts gesichert. Nach der Messung das Projekt zusätzlich als JSON sichern.

## Auf dem Handy (Safari / Chrome)

Die Seite braucht eine echte Webadresse. Eine heruntergeladene Datei öffnet das iPhone nur in der Vorschau, ohne JavaScript; dort wird nichts gerechnet.

- GitHub Pages: Settings → Pages → „Deploy from a branch“, `main`, `/ (root)`. Bei privaten Repositories nur mit bezahltem GitHub-Tarif.
- Einmal online öffnen, dann in Safari „Teilen → Zum Home-Bildschirm“. Danach startet die App auch ohne Netz (`sw.js` speichert sie zwischen).
- Achtung: Die Home-Bildschirm-App hat auf dem iPhone einen eigenen Speicher, getrennt von Safari. Immer dieselbe Variante zum Messen benutzen.

## Was die App kann

- Aufstellungen **aus der Mitte** (Rückblick/Vorblick) oder **über Punkt** (mit Instrumentenhöhe i), auch gemischt
- Zenitwinkel in Lage I und II (gon oder Grad, Grad auch als `12 34 56`), Indexfehler je Visur mit Warnung über 50 mgon
- Schräg- oder Horizontalstrecke, Korrektur für Erdkrümmung und Refraktion (k und R einstellbar)
- Anschluss- und Abschlusshöhe, Widerspruch, zulässiger Widerspruch (c · √L km), Verteilung proportional zur Strecke
- Höhenprofil, Warnung wenn Wechselpunkte nicht zusammenpassen
- Mehrere Projekte, CSV-Export (Excel, deutsches Format), JSON-Sicherung und -Import, Druckansicht

## Formeln

- z = z_I + v, v = (400 gon − z_I − z_II) / 2
- e = s · sin z, h = s · cos z + K − t (bei Horizontalstrecke h = e · cot z + K − t)
- K = (1 − k) · e² / (2R)
- aus der Mitte: Δh = h_V − h_R; über Punkt: Δh = h_V + i
- w = H_Abschluss − (H_Anschluss + ΣΔh), v_i = w · L_i / ΣL
