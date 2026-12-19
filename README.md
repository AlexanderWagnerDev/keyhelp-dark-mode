# KeyHelp Dark Mode

This repository provides a custom **dark mode CSS theme** for the KeyHelp control panel.  
A CSS theme that turns the KeyHelp interface into a dark, neutral gray style with clearly readable text and a customized code editor.

## Features

- Dark background for the whole panel  
- Styled header, sidebar, cards and panels  
- Unified table design for system information and lists  
- Dark form inputs, selects and textareas  
- Proper styling for disabled buttons and inputs  
- Customized colors for the built‑in Ace and CodeMirror code editors  
- Dark native controls and scrollbars (Chrome, Edge, Firefox, Safari)  
- Improved tabs, breadcrumbs, badges and tooltips  

## Installation

1. Log in to your **KeyHelp admin panel**.  
2. Go to: `Settings → Appearance → White Label → Edit (All languages)`  
3. Open the **“Additional CSS”** textarea.  
4. Copy the contents of `style.css` from this repository and paste it into that field.  
5. Save the changes and reload the panel in your browser.  

If the theme does not show up immediately, clear the template cache (via the toolbox, if available) and perform a hard reload in your browser.

## Files

- `style.css` – main stylesheet containing all dark mode adjustments for KeyHelp.  
- `style.min.css` – minified version of `style.css`, generated automatically by a GitHub workflow on every change to `main`. Use it if you want to keep the “Additional CSS” field small.

## Customization

The main colors are defined as CSS variables in the `:root` block at the top of `style.css`, so most adjustments only need a change there (a few one-off shades, such as the code syntax colors, are set directly in their rules):

- `--bg-*` – background colors (page, cards, tables, hover states)  
- `--text-*` – text colors  
- `--accent-*` – link and button accent colors  
- `--input-*` – form field colors  
- `--success`, `--danger`, `--warning`, `--info` – alert colors  

Code syntax colors can be changed in the `ACE EDITOR` and `CODEMIRROR EDITOR` sections.

---

# KeyHelp Dark Mode

Dieses Repository stellt ein benutzerdefiniertes **Dark‑Mode‑CSS‑Theme** für das KeyHelp‑Control‑Panel bereit.  
CSS‑Theme, das die KeyHelp‑Oberfläche in einen dunklen, neutralen Graustil mit gut lesbaren Texten und angepasstem Code‑Editor versetzt.

## Funktionen

- Dunkles Hintergrunddesign für das gesamte Panel  
- Angepasster Header, Sidebar, Cards und Panels  
- Einheitliches Tabellendesign für Systeminformationen und Listen  
- Dunkle Formularfelder, Selects und Textareas  
- Angepasste Darstellung von deaktivierten Buttons und Eingabefeldern  
- Eigene Farben für die integrierten Code‑Editoren Ace und CodeMirror  
- Dunkle native Bedienelemente und Scrollbars (Chrome, Edge, Firefox, Safari)  
- Überarbeitete Tabs, Breadcrumbs, Badges und Tooltips  

## Installation

1. Im **KeyHelp‑Adminbereich** anmelden.  
2. Navigieren zu: `Einstellungen → Erscheinungsbild → White Label → Bearbeiten (Alle Sprachen)`  
3. Das Textfeld **„Zusätzliches CSS“** öffnen.  
4. Den Inhalt der Datei `style.css` aus diesem Repository in dieses Feld einfügen.  
5. Änderungen speichern und das Panel im Browser neu laden.  

Falls die Änderungen nicht sofort sichtbar sind, ggf. den Template‑Cache leeren (über die Toolbox, falls vorhanden) und einen Hard‑Reload im Browser durchführen.

## Dateien

- `style.css` – Hauptstylesheet mit allen Dark‑Mode‑Anpassungen für KeyHelp.  
- `style.min.css` – minifizierte Version der `style.css`, wird bei jeder Änderung auf `main` automatisch von einem GitHub‑Workflow erzeugt. Praktisch, wenn das Feld „Zusätzliches CSS“ möglichst klein bleiben soll.

## Anpassung

Die wichtigsten Farben sind als CSS‑Variablen im `:root`‑Block am Anfang der `style.css` definiert, daher reicht für die meisten Anpassungen eine Änderung dort (einzelne Farbtöne, z. B. die Syntax‑Farben der Code‑Editoren, stehen direkt in den jeweiligen Regeln):

- `--bg-*` – Hintergrundfarben (Seite, Cards, Tabellen, Hover‑Zustände)  
- `--text-*` – Textfarben  
- `--accent-*` – Akzentfarben für Links und Buttons  
- `--input-*` – Farben der Formularfelder  
- `--success`, `--danger`, `--warning`, `--info` – Farben der Hinweise/Alerts  

Syntax‑Farben lassen sich in den Abschnitten `ACE EDITOR` und `CODEMIRROR EDITOR` ändern.
