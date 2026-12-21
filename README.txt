GRAND THEFT HOUSE VI – gemeinsame, geschuetzte Online-Version

Dateien in das GitHub-Repository grand-theft-house hochladen und die
bestehenden Dateien index.html, sw.js, manifest.webmanifest und
apple-touch-icon.png ersetzen.

Die App verlangt jetzt eine Anmeldung mit dem gemeinsamen Supabase-Account.
Beide Handys verwenden dieselbe E-Mail-Adresse und dasselbe Passwort.
Der Spielstand wird online gespeichert und auf beiden Handys geteilt.

WICHTIG: Vor dem Einsatz muss in Supabase die bisherige anonyme Tabellen-
richtlinie entfernt und durch die unten angegebene authenticated-Richtlinie
ersetzt werden. Sonst ist die Datenbank weiterhin oeffentlich erreichbar.

SQL in Supabase SQL Editor ausfuehren:

drop policy if exists "Allow shared game access" on public.game_state;
create policy "Authenticated shared game access"
on public.game_state for all to authenticated
using (true) with check (true);

Auf dem iPhone: Website in Safari oeffnen, Teilen -> Zum Home-Bildschirm.
Auf Android: Website in Chrome oeffnen, Menue -> Installieren / Zum Startbildschirm.
