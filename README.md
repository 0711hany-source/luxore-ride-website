# LUXORÉ RIDE

Website, Web-App, Portale und Server des Chauffeurdienstes LUXORÉ RIDE unter https://luxoreride.de. Dazu gehören zwei Apps: LUXORÉ Ride für Fahrgäste und LUXORÉ Driver für Chauffeure.

Stand dieser Datei: 14.12.2026.

## Technik

- **Web und Server:** Next.js 16 mit React 19 auf Node.js, Hosting bei Vercel. Seiten in `app/`, Fachlogik in `lib/mobility/`, Schnittstellen unter `app/api/mobility/`.
- **Datenbank:** libSQL/Turso (SQLite-kompatibel). Schema in `db/schema.ts` (derzeit 34 Tabellen), Migrationen in `drizzle/` (0000 bis 0026).
- **Konten:** eigene Konten mit E-Mail-Code, Versand über Resend. Kein fremder Anmeldedienst.
- **Karten und Routen:** Mapbox. Adresssuche zusätzlich über Geoapify.
- **Bezahlung:** bar beim Fahrer oder online in der App über Stripe.
- **Apps:** Expo / React Native im Ordner `mobile/` (eine Codebasis, zwei Varianten).

Wichtige Adressen: Startseite `/`, Web-Apps `/mobile/customer` und `/mobile/driver`, Betreiberportal `/betreiber`, Flottenportal `/disposition`, Konto `/konto`, Partnerantrag `/partner`, Hilfe `/hilfe`.

## Lokal starten

Node 24 und pnpm verwenden (ab Node 22.13 läuft das Projekt auch; dann schlägt genau ein Test fehl, `tests/database-import.test.mjs`).

1. `pnpm install --frozen-lockfile`
2. `.env.local` anlegen: `DATABASE_URL=file:work/luxore-local.db` und die benötigten Einstellungen. Alle Namen stehen mit Erklärung in `.env.example`. Echte Schlüssel gehören nie in Git.
3. `mkdir -p work`, dann `pnpm db:migrate`
4. `pnpm dev`

## Prüfen

- Web: `pnpm exec tsc --noEmit`, `node --experimental-transform-types --test tests/*.test.ts tests/*.test.mjs`, `pnpm build`
- Apps: `cd mobile && pnpm exec tsc --noEmit`
- Abläufe gegen einen lokal gestarteten Server (nur lokale Testdaten): `node scripts/local-ride-check.mjs`, `local-fleet-check.mjs`, `local-card-check.mjs`, `local-hourly-check.mjs`. Die Voraussetzungen stehen im Kopf der Skripte.

## Veröffentlichung

Die Website läuft über das GitHub-/Vercel-Projekt unter luxoreride.de. Hochgeladen wird ein geprüftes Quell-Archiv (`node scripts/package-vercel.mjs`), das Vercel mit `vercel-bootstrap.mjs` entpackt und baut. Neue Migrationen kommen vor dem Code auf die Live-Datenbank. Jeder Upload braucht eine ausdrückliche Freigabe.

Der Vercel-Hobby-Tarif erlaubt laut Anbieter keinen kommerziellen Betrieb; ein geeigneter Tarif ist vor dem offiziellen Start nötig.

## Apps

Beide Apps tragen die Version 1.0.0. Die iPhone-Fassungen wurden am 10.12.2026 bei Apple zur Prüfung eingereicht. Eine Freigabe für App Store oder Google Play ist in den Projektunterlagen nicht vermerkt (Stand 11.12.2026). Den laufenden Stand führt `docs/STORE-EINREICHUNG.md`.

Die Apps sind eigenständige native Apps: Buchung mit Adresssuche und Kartenpunkt, Live-Karte, Reservierung, Stundenbuchung, Bordservice, Chat und Bewertung in LUXORÉ Ride; Schicht, Fahrtangebote, Navigation, Kassieren, Einnahmen, Reservierungen und Flottenverwaltung in LUXORÉ Driver. Wichtige Aktionen werden per vollständiger Wischgeste bestätigt.

## Weitere Unterlagen

- `docs/PROBLEMLISTE.md` – erkannte und behobene Probleme
- `docs/STORE-EINREICHUNG.md`, `docs/APPLE-VORBEREITUNG.md`, `docs/PLAY-CONSOLE-SCHRITTE.md` – Stores
- `docs/BETREIBERPLATTFORM.md` – Abrechnung, Papiere, Wochenkontrolle, Sperren
- `docs/RESERVIERUNGEN-BEWERTUNGEN.md` – Reservierungen für Fahrer, Profilbild, Bewertungen
- `docs/PUSH-EINRICHTUNG.md` – Weck-Push für Fahrer (Firebase)
- `docs/INDEPENDENT-DEPLOYMENT.md`, `docs/ACTIVATION.md` – Einrichtung im Oktober 2026 (älterer Stand)
- `docs/ROADMAP.md`, `docs/README-VERLAUF-2026-10.md` – Verlauf bis Oktober 2026 (Archiv)
