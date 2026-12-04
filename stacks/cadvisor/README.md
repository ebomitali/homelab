# cAdvisor

cAdvisor (Container Advisor) legge da Docker la memoria, la CPU e la rete di ogni container
e le espone come metriche Prometheus. In questo homelab le metriche servono a
Prometheus (stack `grafana`) per il grafico della memoria di n8n nella dashboard
"Memoria dell'host (demo)".

Metriche dell'host (RAM totale, disponibile, swap) non vengono da qui: arrivano da
`node-exporter`, che è nello stack `grafana`. cAdvisor copre solo i container.

## Come funziona

```
cAdvisor (stack cadvisor)  --/metrics-->  Prometheus (stack grafana)  -->  Grafana
     cadvisor:8080                          scrape job "cadvisor"
```

Prometheus raggiunge cAdvisor per nome di servizio sulla rete `homelab`. Lo scrape
job è in `stacks/grafana/prometheus.yml`, non in questo stack.

Le metriche usate dalla dashboard hanno l'etichetta `name` con il nome del container:

- `container_memory_working_set_bytes{name="n8n"}`: memoria in uso, quella che Docker
  considera per i limiti di memoria.
- `container_memory_rss_bytes{name="n8n"}`: memoria residente (RSS).

## Scelte di configurazione

**Immagine con versione fissa.** `gcr.io/cadvisor/cadvisor:v0.55.1`, come da regole del
repo (nessun `latest`). Le versioni nuove si adottano cambiando il tag e rifacendo
`docker compose up -d`.

**Nessuna porta pubblicata, nessuna label Traefik.** cAdvisor ha una pagina web sulla
porta 8080, ma non serve a nessuno nel homelab: il suo output è per Prometheus. Non
essendo esposta, non c'è una superficie d'attacco in più sulla LAN.

**Rete `homelab`.** Come tutti i servizi del repo, così Prometheus lo trova per nome.

**`--docker_only=true`.** cAdvisor non cerca i cgroup di sistema o i processi
dell'host: legge solo i container Docker. Per l'host ci sono già le metriche di
node-exporter, quindi non serve duplicarle.

**`--housekeeping_interval=30s`.** Ogni 30 secondi cAdvisor aggiorna le statistiche.
Il default (10s) consuma più CPU senza un beneficio visibile su uno scrape ogni 15s.

**`--store_container_labels=false`.** Non copia le label dei container nelle metriche.
Le label Docker possono contenere dati variabili e aumentano la cardinalità delle serie
in Prometheus.

**Nessun volume dati.** cAdvisor non salva niente su disco: le statistiche vivono in
memoria e si ricostruiscono da Docker al riavvio. Per questo non c'è una cartella in
`data/`.

## Mount e perché servono

| Mount | Serve a |
|---|---|
| `/:/rootfs:ro` | Lettura del filesystem dell'host per i dati dei container. Solo lettura. |
| `/sys:/sys:ro` | Statistiche dei cgroup (memoria, CPU). Solo lettura. |
| `/var/lib/docker/:/var/lib/docker:ro` | Percorsi dei container e dei layer. Solo lettura. |
| `/var/run/docker.sock:/var/run/docker.sock:ro` | Nomi dei container, usati per l'etichetta `name`. |
| `/run/containerd/containerd.sock:/run/containerd/containerd.sock:ro` | Socket di containerd, usato dal driver Docker di cAdvisor per registrare i container (vedi sotto). |

Il socket di containerd è montato solo come file, non come directory. Senza di esso,
nel log compare `Registration of the docker container factory failed` e nessun
container appare nelle metriche (solo `id="/"`). Il percorso è quello di default di
cAdvisor, quindi non serve il flag `--containerd`.

## Il socket Docker: un compromesso da conoscere

Montare `docker.sock` dà accesso all'API di Docker. Un container con il socket può
creare o fermare altri container, quindi nei fatti ha privilegi di root sull'host.

- Il suffisso `:ro` **non limita l'API**. Impedisce solo di modificare il file del
  socket; le chiamate all'API passano lo stesso.
- Il rischio è accettato perché cAdvisor è un'immagine pinnata e ufficiale, non è
  esposta sulla rete, e l'accesso al socket serve solo a leggere i nomi dei container.

Se si volesse ridurre il rischio, si può mettere davanti al socket un proxy che
consente solo le chiamate in lettura (es. `docker-socket-proxy`), con cAdvisor che
punta al proxy. Non è stato fatto ora per tenere lo stack semplice.

## Deploy

Dalla cartella dello stack, come gli altri stack gestiti da riga di comando:

```
cd stacks/cadvisor
docker compose up -d
```

Lo stack non richiede `.env`: non ci sono segreti né variabili di dominio.

## Verifica

Dal server, controllare le metriche di n8n:

```
docker exec prometheus wget -qO- http://cadvisor:8080/metrics | grep 'container_memory_working_set_bytes{.*name="n8n"'
```

Oppure in Prometheus, con la query `container_memory_working_set_bytes{name="n8n"}`
(lo stato dello scrape è in Status → Targets, job `cadvisor`).

## Note

- Lo stack non è gestito da Portainer: vive nel repo e si aggiorna dalla riga di comando.
- Se n8n cambia nome container, il pannello della dashboard va aggiornato, perché il
  filtro usa `name="n8n"`.
