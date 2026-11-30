- [x] Step 1 — feat/progress-tree-base, https://github.com/BenediktHelwig/Dorfromantik-Wertungs-App/pull/1 (Basis: main)
- [x] Step 2 — feat/base-game-complete, https://github.com/BenediktHelwig/Dorfromantik-Wertungs-App/pull/2 (Basis: feat/progress-tree-base)
- [x] Step 3 — feat/variant-sakura, https://github.com/BenediktHelwig/Dorfromantik-Wertungs-App/pull/3 (Basis: feat/base-game-complete)
- [x] Step 4 — feat/nextcloud-pwa, https://github.com/BenediktHelwig/Dorfromantik-Wertungs-App/pull/4 (Basis: feat/variant-sakura)

Kein weiterer Schritt in `dorfromantik-crew/docs/STEPS.md`.

Seit dem Merge von PR #5 (27.11.2026) ist `main` vollständig.

Nach Schritt 4:
- 30.11.2026: Korrektur der Sakura-Freischaltungen, `fix/sakura-freischaltung`,
  https://github.com/BenediktHelwig/Dorfromantik-Wertungs-App/pull/6 (Basis: main). Regeln: `docs/entscheidungen.md`,
  Abschnitt 30.11.2026.

Offen, nur durch Benedikt:
- PR #6 testen, mergen und die App auf dem Server aktualisieren. Vorher die Daten sichern, Hinweise zu Altdaten stehen
  im Pull Request.
- Die Oberfläche ist für die Korrektur nicht im Browser geprüft, vor allem die zwei Felder für Heiße Quellen.
- Android prüfen (installiert auf TrueNAS, auf iOS genutzt).

Hinweise für spätere Arbeiten:
- Die Vue-Komponenten haben keine automatischen Tests (nur `src/flow.js`, `pwa/sw.js` und die Integrationstests gegen den Container).
- Nach neuen Datenbank-Migrationen oder Änderungen am Einrichtungs-Skript den Entwicklungs-Container mit `docker compose down -v` neu aufsetzen.
- Die Sperre beim Beenden ist für das Basisspiel nur mit offener Gabelungsfrage getestet, nicht mit „Restliche Felder“.
