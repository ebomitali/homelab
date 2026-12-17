# Stack `grafana`

Dashboard e raccolta di metriche e log dell'homelab. Lo stack contiene sei container,
tutti sulla rete `homelab`, senza porte pubblicate sull'host. Solo Grafana è esposta,
tramite Traefik, su `https://grafana.${DOMAIN}`.

```
node-exporter  --/metrics-->  Prometheus  -->  Grafana  <--  Loki  <--  Alloy  <--  /var/log
cadvisor       --/metrics-->     ^
                                 └── scrape anche di sé stesso
```

| Container | Immagine | Ruolo | Esposto via Traefik |
|---|---|---|---|
| `grafana` | `grafana/grafana:13.0.14` | Dashboard | sì |
| `prometheus` | `prom/prometheus:v3.16.0` | Raccolta metriche | no |
| `node-exporter` | `prom/node-exporter:v1.13.1` | Metriche dell'host | no |
| `cadvisor` | `gcr.io/cadvisor/cadvisor:v0.55.1` | Metriche dei container | no |
| `loki` | `grafana/loki:3.7.11` | Archivio dei log | no |
| `alloy` | `grafana/alloy:v1.22.0` | Lettura e invio dei log | no |

File dello stack:

- `docker-compose.yml`: i sei servizi.
- `prometheus.yml`: job di scrape (prometheus, node, cadvisor).
- `config.alloy`: sorgenti e destinazione dei log.
- `provisioning/`: datasource e dashboard caricati all'avvio di Grafana.
- `.env` / `.env.example`: `DOMAIN`, `DATA_ROOT`, `GRAFANA_ADMIN_PASSWORD`.

Dati (volumi) in `data/grafana`, `data/prometheus`, `data/loki`, `data/alloy`.
`cadvisor` non ha dati su disco.

## Deploy

Dalla cartella dello stack, come gli altri stack gestiti da riga di comando:

```
cd stacks/grafana
docker compose up -d
```

## Verifica

- Grafana: `https://grafana.${DOMAIN}`, login `admin`.
- Prometheus, Status → Targets: i job `prometheus`, `node` e `cadvisor` devono essere `UP`.
- Prometheus, query `container_memory_working_set_bytes{name="n8n"}`: deve restituire una serie.

---

## grafana

Interfaccia web (dashboard). È l'unico container dello stack raggiungibile dal browser.

- Esposto con label Traefik su `grafana.${DOMAIN}`, `entrypoints=websecure`, `tls=true`, porta interna 3000.
- `GF_SERVER_ROOT_URL` è `https://grafana.${DOMAIN}`, così i link generati sono corretti dietro Traefik.
- Registrazione utenti disabilitata (`GF_USERS_ALLOW_SIGN_UP=false`); telemetria e controllo versioni disabilitati.
- Password dell'admin da `GRAFANA_ADMIN_PASSWORD`, nel `.env`. Lo stack non parte senza.
- Datasource (Prometheus, Loki) e dashboard vengono da `provisioning/`, in sola lettura.
- Dipende da `prometheus` e `loki` (`depends_on`), ma non ne verifica la salute.

## prometheus

Raccoglie le metriche con scrape ogni 15 secondi e le conserva per 30 giorni
(`--storage.tsdb.retention.time=30d`).

- Configurazione in `prometheus.yml`, montata in sola lettura.
- Job `prometheus`: sé stesso su `localhost:9090`.
- Job `node`: `node-exporter:9100`.
- Job `cadvisor`: `cadvisor:8080`. Serve per il grafico della memoria dei container, per esempio n8n.
- Nessuna porta pubblicata: raggiunge i target per nome di servizio sulla rete `homelab`.
- Dati in `data/prometheus`.

## node-exporter

Metriche dell'host: RAM, swap, CPU, disco, rete.

- Il filesystem dell'host è montato in sola lettura su `/host` (`/:/host:ro,rslave`) e il comando è `--path.rootfs=/host`. Le metriche (es. `/proc/meminfo`) sono quelle dell'host, non del container.
- Nessun volume dati.
- Consumato solo da Prometheus, job `node`.

## cadvisor

Legge da Docker memoria, CPU e rete di ogni container e le espone come metriche Prometheus.
Le metriche dell'host (RAM totale, disponibile, swap) non vengono da qui, ma da `node-exporter`.

Le metriche della dashboard hanno l'etichetta `name` con il nome del container:

- `container_memory_working_set_bytes{name="n8n"}`: memoria in uso, quella che Docker considera per i limiti di memoria.
- `container_memory_rss_bytes{name="n8n"}`: memoria residente (RSS).

**Immagine con versione fissa.** `gcr.io/cadvisor/cadvisor:v0.55.1`, come da regole del
repo (nessun `latest`). Le versioni nuove si adottano cambiando il tag e rifacendo
`docker compose up -d`.

**Nessuna porta pubblicata, nessuna label Traefik.** cAdvisor ha una pagina web sulla
porta 8080, ma non serve a nessuno nel homelab: il suo output è per Prometheus. Non
essendo esposta, non c'è una superficie d'attacco in più sulla LAN.

**`--docker_only=true`.** Legge solo i container Docker, non i cgroup di sistema o i processi
dell'host. Per l'host ci sono già le metriche di node-exporter.

**`--housekeeping_interval=30s`.** Ogni 30 secondi aggiorna le statistiche. Il default (10s)
consuma più CPU senza un beneficio visibile su uno scrape ogni 15s.

**`--store_container_labels=false`.** Non copia le label dei container nelle metriche.
Le label Docker possono contenere dati variabili e aumentano la cardinalità delle serie.

**Nessun volume dati.** Le statistiche vivono in memoria e si ricostruiscono da Docker al riavvio.

Mount:

| Mount | Serve a |
|---|---|
| `/:/rootfs:ro` | Lettura del filesystem dell'host per i dati dei container. Solo lettura. |
| `/sys:/sys:ro` | Statistiche dei cgroup (memoria, CPU). Solo lettura. |
| `/var/lib/docker/:/var/lib/docker:ro` | Percorsi dei container e dei layer. Solo lettura. |
| `/var/run/docker.sock:/var/run/docker.sock:ro` | Nomi dei container, usati per l'etichetta `name`. |
| `/run/containerd/containerd.sock:/run/containerd/containerd.sock:ro` | Socket di containerd, usato dal driver Docker di cAdvisor per registrare i container. |

Il socket di containerd è montato come file, non come directory. Senza di esso, nel log
compare `Registration of the docker container factory failed` e nessun container appare nelle
metriche (solo `id="/"`). Il percorso è quello di default, quindi non serve `--containerd`.

**Il socket Docker: un compromesso da conoscere.** Montare `docker.sock` dà accesso all'API
di Docker. Un container con il socket può creare o fermare altri container, quindi nei fatti
ha privilegi di root sull'host.

- Il suffisso `:ro` **non limita l'API**: impedisce solo di modificare il file del socket.
- Il rischio è accettato perché l'immagine è pinnata e ufficiale, non è esposta sulla rete, e
  l'accesso serve solo a leggere i nomi dei container.
- Per ridurlo si può mettere davanti al socket un proxy che consente solo chiamate in lettura
  (es. `docker-socket-proxy`). Non è stato fatto per tenere lo stack semplice.

Verifica dal server:

```
docker exec prometheus wget -qO- http://cadvisor:8080/metrics | grep 'container_memory_working_set_bytes{.*name="n8n"'
```

Note:

- Se n8n cambia nome container, il pannello della dashboard va aggiornato, perché il filtro usa `name="n8n"`.
- Il pannello "Memoria dell'host (demo)" filtra anche su `grafana|prometheus|loki|alloy|node-exporter|cadvisor`: aggiornarlo se si aggiungono container.

## loki

Archivio dei log. Riceve i log da Alloy e li rende interrogabili da Grafana.

- Configurazione di default dell'immagine: `-config.file=/etc/loki/local-config.yaml`.
- Dati in `data/loki`, montati su `/loki`.
- Nessuna porta pubblicata. Riceve su `loki:3100` dalla rete `homelab`, usato da Alloy e da Grafana.

## alloy

Legge i file di log dell'host e li spedisce a Loki.

- Configurazione in `config.alloy`, montata in sola lettura: legge `/var/log/*.log` (job `varlog`, label `host=homelab`) e invia a `http://loki:3100`.
- `/var/log` dell'host è montato in sola lettura.
- Le posizioni di lettura dei file sono in `data/alloy`, così dopo un riavvio non vengono reinviati tutti i log già spediti (`--storage.path=/var/lib/alloy/data`).
- Dipende da `loki` (`depends_on`).
