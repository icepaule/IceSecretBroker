# Zugangsdaten (gilt für alle Benutzer dieses Rechners)

- Passwörter, Tokens und PSKs liegen in Infisical (Projekt `infra`). Credentials immer von dort holen, nur über `secret-run` (`secret-run list` zeigt die Namen).
- Beispiel: `secret-run -e SSHPASS=NAME -- sshpass -e ssh user@host`
- Werte nie ausgeben, notieren oder in Dateien, Memory, Doku oder Commits schreiben. Stattdessen den Secret-Namen nennen.
- Wo ein SSH-Key funktioniert, zuerst den Key nutzen.
- `/etc/secret-run/` nicht lesen und nicht ändern.
- Fehlt ein Secret, den User bitten, es in Infisical anzulegen, nicht es in den Chat zu schreiben.
