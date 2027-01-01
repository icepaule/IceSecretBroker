# IceSecretBroker

KI-Agenten benutzen Passwörter, ohne sie zu sehen. `secret-run` holt Werte aus [Infisical](https://infisical.com) und gibt sie nur an den Prozess weiter, der sie braucht.

```mermaid
flowchart LR
  A[KI-Agent] -->|"secret-run -e VAR=NAME -- befehl"| S[secret-run]
  S -->|Machine Identity| I[(Infisical)]
  I --> S
  S -->|Umgebung oder stdin| B[Befehl]
  B -->|Ausgabe| F[Maskierung]
  F --> A
```

## Benutzung
```sh
secret-run list                                  # nur Namen und Beschreibung
secret-run -e SSHPASS=NAME -- sshpass -e ssh user@host
secret-run -s NAME -- befehl                     # Wert auf stdin
secret-run set NAME "Kommentar" --random         # neu anlegen, nie überschreiben
```

## Einrichtung
1. In Infisical eine Machine Identity (Universal Auth) mit Leserecht anlegen.
2. `bin/secret-run` nach `/usr/local/bin`, `sbin/secret-run-setup` nach `/usr/local/sbin`.
3. Das CA-Zertifikat Deiner Infisical-Instanz als `/usr/local/share/secret-run/ca.crt` ablegen.
4. `secret-run-setup` als root starten.
5. Für Claude Code: `claude-code/CLAUDE.md` und `claude-code/managed-settings.json` nach `/etc/claude-code/`.

`secret-run set` braucht Schreibrecht der Identity.

## Grenzen
Die Maskierung schützt vor Versehen, nicht vor Absicht: Wer einen Befehl frei wählen kann, kann einen Wert umkodiert ausgeben. Die Zugangsdatei ist für freigegebene Benutzer lesbar, und die Sperre in `managed-settings.json` betrifft nur die Datei-Werkzeuge des Agenten, nicht jede Shell. Deshalb gehört in das Projekt nur, was der Agent wirklich braucht.

## Lizenz
MIT
