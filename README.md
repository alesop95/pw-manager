# pw-manager

Un gestore di password ospitato in proprio, basato su [Vaultwarden](https://github.com/dani-garcia/vaultwarden), server open source compatibile con le applicazioni Bitwarden. [Caddy](https://caddyserver.com/) fa da reverse proxy con TLS automatico e un piccolo container tiene aggiornato il DNS dinamico di [deSEC](https://desec.io/). Il secondo fattore è affidato a [Ente Auth](https://ente.io/auth/), separato dal vault.

![Architettura dello stack](assets/stack-architecture.svg)

Il repository contiene solo ciò che serve a installarlo. Nomi host, token e valori dell'istanza restano fuori da git.

## Installazione

Servono Docker con Compose e un nome host su deSEC che punti alla macchina.

```
cp .env.example .env
docker compose up -d
```

Prima dell'avvio va compilato `.env`. Le registrazioni sono chiuse per impostazione: per creare il primo utente si mette `SIGNUPS_ALLOWED=true`, si crea l'utente e la si riporta a `false`.

## Backup e controllo

`scripts/vw-backup.sh` copia il database, lo cifra con age e lo carica su uno spazio di archiviazione remoto con rclone. `scripts/status.sh` riassume lo stato dei servizi. Entrambi leggono i valori da `scripts/vw.conf`, da creare a partire da `scripts/vw.conf.example`.

La descrizione del progetto è in [alesop95.github.io/projects](https://alesop95.github.io/projects/personal/pw-manager/).
