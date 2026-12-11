# Kalo

Kalorienzähler fürs iPhone (für mich und meine Freundin), als Home-Bildschirm-App. Live: https://nico9399.github.io/kalo/
Allgemeine Regeln stehen in der CLAUDE.md im Ordner darüber (falls vorhanden). Details: README.md.

## Aufbau
- Im Kern eine HTML-Datei (`index.html`), ohne Lovable gebaut.
- Lebensmittel: BLS 4.0 lokal in `bls.json` (CC BY 4.0, Quelle nennen), Markenprodukte über Open Food Facts.
- Barcode-Scanner mit ZXing (lokal). `sw.js` für offline: Cache-Version bei Änderungen hochzählen.
- Rezepte aus „Unser Kochbuch“ werden über Supabase nur gelesen (Login mit Kochbuch-Account). Keine geheimen Schlüssel oder Passwörter ins Repo.
- Daten nur auf dem Gerät, Backup als JSON.

## Design
- Apple-Richtlinien: Kontrast ≥ 4,5:1, Dynamic Type, Tippflächen ≥ 44 pt, „Bewegung reduzieren“ beachten.

## Nicht gewünscht
KI-Foto-Analyse (Kosten), Wochenplan aus dem Kochbuch, CSV-Export.
Als Web-App nicht möglich: Apple Health, Push ohne Server, automatisches iCloud-Backup.
