# Back-up en restore van OpenMetadata

Deze pagina beschrijft hoe je de database van een OpenMetadata-installatie met de
GGM-lading veilig back-upt en de back-up controleert, en hoe je upgradet naar
OpenMetadata 2.0.9, waarin de database van MySQL 8.0 naar 8.4 gaat. Getest met
OpenMetadata 2.0.2, 2.0.5 en 2.0.9 (Docker Compose, MySQL) en GGM 2.5.1.

## Advies: OpenMetadata 2.0.9 of hoger

Vanaf 2.0.9 is de database-image van OpenMetadata gebaseerd op MySQL 8.4.13 (LTS).
MySQL 8.0 is end-of-life, en een 8.0-database kan alleen via 8.4 naar een latere
versie. Daarmee verdwijnt ook de fout in de mysqldump hieronder: met 2.0.9 geeft
mysqldump in de container een geldige dump van `glossary_term_entity` (getest
22-11-2026: 20 MB, geen ongeldige regels).

**Let op bij het upgraden:** een gewone `docker compose up -d` met de nieuwe image
zet je data om naar MySQL 8.4, en dat is niet terug te draaien. Volg daarom
[Upgraden naar 2.0.9 of hoger](#upgraden-naar-209-of-hoger-mysql-80--84).

## Tot en met 2.0.8: gebruik niet de mysqldump uit de MySQL-container

De images `docker.getcollate.io/openmetadata/db` tot en met 2.0.8 bevatten MySQL 8.0.32. De
`mysqldump` uit die versie heeft een bekende fout
([MySQL-bug #110462](https://bugs.mysql.com/bug.php?id=110462)): bij tabellen met
gegenereerde kolommen schrijft hij ongeldige INSERT-statements (`VALUES ,...`).
In OpenMetadata geldt dat onder meer voor `glossary_term_entity`, de tabel met alle
GGM-termen.

Het gevolg: de dump van die tabel loopt uit tot tientallen gigabytes en is daarna
onbruikbaar. In onze test leverde 16 MB aan termen binnen een minuut meer dan 50 GB op.

OpenMetadata vraagt in de
[documentatie](https://docs.open-metadata.org/latest/deployment/backup-restore-metadata)
mysqldump 8.3 of hoger. Gebruik daarom een losse client, bijvoorbeeld de officiële
image `mysql:8.4.11`. Dat advies geldt ook vanaf 2.0.9: met een losse client met een
vaste versie hangt je back-up niet af van wat er in de database-image zit, en wisselt
hij niet ongemerkt van client.

Gemeld bij OpenMetadata: [#35194](https://github.com/open-metadata/OpenMetadata/issues/35194)
(mysqldump 8.0.32 in de db-image). De mysqldump in de ingestion-image van 2.0.2 start
niet (`libssl.so.1.1` ontbreekt), zie
[#18909](https://github.com/open-metadata/OpenMetadata/issues/18909).

## Back-up maken

De client draait als tijdelijke container in het Compose-netwerk van OpenMetadata en
schrijft de dump rechtstreeks naar een gekoppelde map.

```bash
NET=openmetadata-docker_app_net      # Compose-netwerk; controleer met: docker network ls
DOEL=/pad/naar/backups               # map voor de dump
DBU=$(docker exec openmetadata_server printenv DB_USER)
umask 077
printf 'MYSQL_PWD=%s\n' "$(docker exec openmetadata_server printenv DB_USER_PASSWORD)" > "$DOEL/.dump.env"
docker run --rm --network "$NET" --env-file "$DOEL/.dump.env" -v "$DOEL":/backup mysql:8.4.11 \
  mysqldump -h mysql -u"$DBU" --single-transaction --no-tablespaces --triggers \
  --databases openmetadata_db --result-file=/backup/openmetadata_db.sql
rm -f "$DOEL/.dump.env"
tail -1 "$DOEL/openmetadata_db.sql"  # moet eindigen op: -- Dump completed on ...
gzip "$DOEL/openmetadata_db.sql"
```

Toelichting:

- **Databasegebruiker van OpenMetadata.** In de standaardinstallatie tot en met 2.0.8
  mag `root` alleen vanuit de MySQL-container zelf inloggen (`root@localhost`). `openmetadata_user` heeft volledige rechten
  op `openmetadata_db`, en dat is genoeg voor een back-up.
- **Wachtwoord via `--env-file`.** Zo komt het niet in de proceslijst van de host.
- **`--no-tablespaces`.** Daarvoor zou het recht PROCESS nodig zijn, en dat heeft
  `openmetadata_user` niet.
- **`--result-file` in plaats van `> bestand`.** Grote hoeveelheden uitvoer via
  `docker exec` of `docker run` naar de host sturen is traag en belast de
  Docker-daemon zwaar.

Ter indicatie: na een lading van GGM 2.5.1 (947 objecttypen, 4.534 attributen,
1.344 relaties) is de dump ongeveer 570 MB SQL en 57 MB gecomprimeerd. Het maken
duurt minder dan een minuut.

## Back-up controleren

Een back-up is pas betrouwbaar als je hem hebt teruggezet. Dat kan zonder je
installatie te raken, in een tijdelijke container met dezelfde database-image als je
installatie (hier 2.0.9):

```bash
zcat /pad/naar/backups/openmetadata_db.sql.gz > /pad/naar/restore/restore.sql
docker run -d --name restoretest -e MYSQL_ROOT_PASSWORD=test \
  -v /pad/naar/restore:/restore:ro docker.getcollate.io/openmetadata/db:2.0.9
until docker logs restoretest 2>&1 | grep -q 'ready for connections.*port: 3306'; do sleep 3; done
docker exec restoretest sh -c 'mysql -uroot -ptest < /restore/restore.sql'
docker exec restoretest mysql -uroot -ptest -N -e "
  SELECT COUNT(*) FROM openmetadata_db.glossary_term_entity;
  SELECT COUNT(*) FROM openmetadata_db.entity_relationship;"
docker rm -f restoretest
```

Vergelijk de aantallen met je draaiende database. Twee aandachtspunten:

- **Uitpakken op de host.** De database-image heeft geen `zcat`.
- **Wachten op `port: 3306` in het logboek.** Bij de eerste start draait de image
  eerst een tijdelijke server zonder netwerk (`port: 0`). Een controle met
  `SELECT 1` kan op die tijdelijke server al slagen, terwijl hij daarna nog
  herstart.

## Terugzetten in de eigen installatie

Volg hiervoor de
[documentatie van OpenMetadata](https://docs.open-metadata.org/latest/deployment/backup-restore-metadata):
de back-up terugzetten in een nieuwe database en OpenMetadata daarop laten
verwijzen (`OM_DATABASE`). Na het terugzetten moet de zoekindex opnieuw worden
opgebouwd: **Settings → Applications → Search Indexing → Run Now**.

Een volledige terugzetting in de eigen installatie is in dit project gedaan als
onderdeel van de upgrade hieronder: de dump in een lege database inlezen en
OpenMetadata daarop starten.

## Upgraden naar 2.0.9 of hoger (MySQL 8.0 → 8.4)

Tussen 2.0.5 en 2.0.9 verschillen in `docker-compose.yml` alleen de versienummers
van de images, maar de database-image gaat van MySQL 8.0.32 naar 8.4.13. MySQL zet
de data om zodra de nieuwe server de oude datamap opent, en die omzetting is niet
terug te draaien. Een rechtstreekse upgrade op de plek zelf noemt MySQL
bovendien alleen voor 8.0.37 en hoger. Daarom: dumpen, een lege 8.4-database starten en de dump
inlezen. De oude datamap blijft onaangeroerd staan als terugvaloptie.

Getest op 22-11-2026 op een testomgeving en op de demo-omgeving, beide van 2.0.5
naar 2.0.9: alle termen en relaties terug, migraties zonder fouten, en een herlading
van de pipeline zonder wijzigingen. Uitgangspunt is de standaard Docker
Compose-installatie (map met `docker-compose.yml`, data in `docker-volume/db-data`).
Heb je een `docker-compose.override.yml` of `.env`, dan blijven die staan.

**1. Voorbereiden.** Maak een snapshot als dat kan. Zet geplande back-ups en
ingestion stil. Noteer de aantallen om straks mee te vergelijken:

```bash
cd ~/openmetadata-docker
docker exec openmetadata_mysql sh -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -N openmetadata_db -e "SELECT (SELECT COUNT(*) FROM glossary_term_entity), (SELECT COUNT(*) FROM entity_relationship), (SELECT COUNT(*) FROM user_entity)"' 2>/dev/null
mkdir -p ~/upgrade-2.0.9
curl -fsSL -o ~/upgrade-2.0.9/compose-2.0.9.yml https://raw.githubusercontent.com/open-metadata/OpenMetadata/2.0.9-release/docker/docker-compose-quickstart/docker-compose.yml
```

**2. Server stoppen en dumpen.** MySQL blijft draaien:

```bash
docker compose stop openmetadata-server ingestion
PW=$(docker compose config | awk '/DB_USER_PASSWORD:/{print $2; exit}')
docker run --rm --network openmetadata-docker_app_net -v ~/upgrade-2.0.9:/backup \
  -e MYSQL_PWD="$PW" mysql:8.4.11 mysqldump -h openmetadata_mysql -u openmetadata_user \
  --single-transaction --triggers --no-tablespaces --set-gtid-purged=OFF \
  --databases openmetadata_db --result-file=/backup/dump-voor-upgrade.sql
tail -1 ~/upgrade-2.0.9/dump-voor-upgrade.sql   # moet beginnen met: -- Dump completed on
```

**3. Omzetten met een lege database.** De oude datamap gaat opzij:

```bash
docker compose down                      # zonder -v
sudo mv docker-volume/db-data docker-volume/db-data-oud
cp docker-compose.yml docker-compose-oud.yml
cp ~/upgrade-2.0.9/compose-2.0.9.yml docker-compose.yml
docker compose up -d mysql
docker compose ps mysql                  # wachten tot (healthy)
docker exec openmetadata_mysql mysqld --version   # 8.4.13
```

**4. Dump inlezen en tellen.** Een lege database maakt de gebruikers opnieuw aan
met de wachtwoorden uit de Compose-configuratie:

```bash
PW=$(docker compose config | awk '/DB_USER_PASSWORD:/{print $2; exit}')
docker run --rm --network openmetadata-docker_app_net -v ~/upgrade-2.0.9:/backup \
  -e MYSQL_PWD="$PW" mysql:8.4.11 \
  sh -c 'mysql -h openmetadata_mysql -u openmetadata_user < /backup/dump-voor-upgrade.sql'
```

Tel daarna opnieuw, met de opdracht uit stap 1. De aantallen moeten gelijk zijn.

**5. Starten.** De migraties naar de nieuwe versie lopen vanzelf
(`execute-migrate-all`):

```bash
docker compose up -d
docker logs execute_migrate_all 2>&1 | tail -10
curl -s http://localhost:8585/api/v1/system/version
```

Bouw daarna de zoekindex opnieuw op (**Settings → Applications → Search Indexing →
Run Now**). Herlaad de pipeline: dat moet geen wijzigingen geven. Zet de back-ups
weer aan en controleer er direct een.

**Terug naar de oude versie:** `docker compose down`. Zet `docker-volume/db-data-oud`
terug als `docker-volume/db-data` en `docker-compose-oud.yml` als
`docker-compose.yml`, en start met `docker compose up -d`. Start nooit de oude
MySQL-image op een datamap die al door 8.4 is geopend.

Ruim de oude datamap en de dump pas op als alles een paar dagen goed werkt.
Achtergrond:
[MySQL deployment and upgrade](https://github.com/open-metadata/OpenMetadata/blob/2.0.9-release/docs/mysql-deployment.md)
in de OpenMetadata-repository.

## Bekende valkuilen

- **Een afgebroken back-up loopt in de container door.** Stop je een script dat
  `docker exec ... mysqldump` aanroept, dan blijft mysqldump binnen de container actief
  en houdt hij latere back-ups tegen (`Waiting for table flush`). Zoek hem op met
  `SHOW FULL PROCESSLIST` en stop hem met `KILL <id>`.
- **De logboektabellen groeien snel.** Na een volledige lading zijn de tabellen
  van de workflow-engine (`ACT_HI_*`), `successful_sent_change_events`,
  `audit_log_event` en `change_event` samen groter dan de GGM-inhoud zelf. Dat is
  normaal. Gecomprimeerd valt het mee. Na veel herladingen kan de dump flink groeien
  (in een testomgeving 677 MB SQL).
- **Elasticsearch en ingestion starten niet vanzelf na een herstart.** In de
  standaard `docker-compose.yml` hebben alleen `mysql` en `openmetadata-server`
  `restart: always`. Voeg `restart: unless-stopped` toe in een
  `docker-compose.override.yml`, of start na een herstart met `docker compose up -d`.
