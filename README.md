# KlausurSprint – Vercel-Projekt

Das Projekt ist für Vite, React, Tailwind CSS und Vercel vorbereitet.

## Einmaliger Schritt
1. Öffne `src/App.jsx`.
2. Lösche den Platzhalter.
3. Kopiere den vollständigen Code aus der Copilot-Page **Klausur Lern-App** hinein.
4. Achte darauf, dass die Page mit `export default function KlausurLernApp()` exportiert wird.

Die Imports `@/components/ui/card` und `@/components/ui/button` funktionieren bereits.

## Lokal testen
```bash
npm install
npm run dev
```

## Build prüfen
```bash
npm run build
```

## Auf Vercel veröffentlichen
1. Ordner zu GitHub hochladen.
2. In Vercel: **Add New > Project**.
3. GitHub-Repository auswählen.
4. Framework Preset: **Vite**.
5. Build Command: `npm run build`.
6. Output Directory: `dist`.
7. **Deploy**.

Der Kartenfortschritt wird über `localStorage` im jeweiligen Browser gespeichert.
