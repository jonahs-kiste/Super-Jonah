# Super Jonah – Hinweise für Claude

Dieses Spiel gehört **Jonah**. Jonah ist ein Kind und arbeitet meistens selbst am Tablet mit
Claude Code in der Cloud. Mit ihm auf Deutsch sprechen, in einfachen Worten, mit „du", gern mit
Emojis. Der Plan des Spiels steht in `README.md` und `meldungen/29.md`.

## Session-Manager

Die Arbeit wird vom Session-Manager „Session Manager für Jonah's Kiste" geführt (Regeln im Repo
`Jonah-Minecraft-`, Datei `SESSION-MANAGER.md`). Stand, Fragen und „fertig" per `send_message`
an den Manager melden und in `meldungen/<nr>.md` festhalten.

## Regeln fürs Spiel

- Das ganze Spiel steckt in **einer Datei**: `index.html` (keine fremden Bibliotheken außer der
  Google-Schrift, kein Build-Schritt).
- Jede neue Version: `GAME_VERSION` in `index.html` um **+1** erhöhen (steht oben im Spiel und
  wird für das Auto-Update gelesen; die Zeile muss `const GAME_VERSION = N;` bleiben).
- Commit-Nachrichten auf Deutsch, Format: `vNNN: Kurzer Satz, was neu ist`, darunter eine
  Erklärung (was Jonah wollte, was geändert wurde, wie getestet wurde).
- Neue Funktionen als deutschen Stichpunkt oben in die Liste „Was das Spiel kann" der
  `README.md` setzen.
- Keine persönlichen Daten ins Repo (kein Nachname, kein Alter, keine E-Mail, keine Adresse
  oder Schule) – das Repo und die Spiel-Seite sind öffentlich.
- Texte im Spiel: Deutsch, kindgerecht, gern mit Emojis.
- Eigenes, originales Spiel: keine Figuren, Namen, Bilder oder Musik aus fremden Spielen/Filmen.
- Testen mit Playwright/Chromium (vorinstalliert), quer und hochkant (Tablet). Test-Skripte
  gehören ins Scratchpad, nicht ins Repository. Screenshots anschauen, bevor gepusht wird.
- Spielstände liegen im `localStorage` (Schlüssel `superjona1`) von Jonahs Gerät – Änderungen
  müssen alte Spielstände weiter laden können.
- Jeder Push auf `main` wird über GitHub Pages veröffentlicht.
