# GGM naar OpenMetadata — Beheerhandleiding

Scripts en bronbestanden om het **Gemeentelijk Gegevensmodel (GGM)** te laden in een self-hosted **OpenMetadata Community Edition**-omgeving via de REST API.

---

## Inhoudsopgave

| Hoofdstuk | Onderwerp |
|---|---|
| [1. Overzicht](1.-Overzicht) | Het laadproces in vier stappen |
| [2. Bestandsoverzicht](2.-Bestandsoverzicht) | Scripts en bronbestanden |
| [3. Scenario A — Nieuwe gemeente](3.-Scenario-A-Nieuwe-gemeente) | Zelfde GGM-versie, nieuwe omgeving |
| [4. Scenario B — Nieuwe GGM-versie](4.-Scenario-B-Nieuwe-GGM-versie) | Bijwerken naar een nieuwe GGM-release |
| [5. Validatie](5.-Validatie) | Controleer het resultaat na elke run |
| [6. Hulpcommando's](6.-Hulpcommandos) | OpenMetadata API-commando's |
| [7. Bekende foutpatronen](7.-Bekende-foutpatronen) | Fouten en oplossingen |
| [8. Naamconventies](8.-Naamconventies) | Objecttypen, attributen en disambiguatie |
| [9. Attributenlaag](9.-Attributenlaag) | Child glossary terms per objecttype |
| [10. Relaties tussen objecttypen](10.-Relaties-tussen-objecttypen) | Getypeerde relaties: broader/narrower, partOf/hasPart, relatedTo |
| [11. Checklist](11.-Checklist) | Snelle samenvatting per scenario |
| [12. Nieuw in v1.1.0](12.-Nieuw-in-v1.1.0) | EAID-matching, herkomstmetadata, runrapport, overstappen |
| [13. Nieuw in v1.2.0](13.-Nieuw-in-v1.2.0) | Getypeerde relaties, lokale afwijkingen, overstappen |
| [14. Nieuw in v1.3](14.-Nieuw-in-v1.3) | v1.3.0: de `.qea` als bron, omschrijvingen die het GGM volgen, overstappen; v1.3.1: correctie domeinmapping |
| [Back-up en restore](Back-up-en-restore) | Back-ups met een losse MySQL-client 8.3 of hoger |

---

## Vereisten

- Python 3.9+
- `sudo apt install python3-requests python3-yaml` (of via pip: `pip install requests pyyaml --break-system-packages`)
- Self-hosted **OpenMetadata 2.x** Community Edition (getest op 2.1.1; eerdere versies van de pipeline op 2.0.2–2.1.0). Aanbevolen: 2.1.1 of hoger. Laad een nieuwe GGM-versie in een servicewindow, zie [15. Upgrade naar GGM 3.0](15.-Upgrade-naar-GGM-3.0-met-OpenMetadata-2.1). Voor de upgrade van OpenMetadata zelf: zie [Back-up en restore](Back-up-en-restore)  
  ⚠️ Versie 1.x wordt **niet** ondersteund — de `relatedTerms` API is gewijzigd tussen 1.x en 2.x
- Een bot/service-account met `Create`/`EditAll`/`ViewAll`-rechten op: Domain, Glossary, GlossaryTerm, Classification en Tag. Voor de eerste run ook `Create`/`EditAll` op Type, om de custom properties aan te maken (of doe de eerste run met een admin-token)
- Back-ups van de OpenMetadata-database met een losse MySQL-client 8.3 of hoger, niet met de mysqldump uit de OpenMetadata-containers; zie [Back-up en restore](Back-up-en-restore)

### Linux-systeemvereiste voor Elasticsearch

OpenMetadata gebruikt Elasticsearch als zoek-backend. Op een standaard Linux-installatie moet de volgende instelling worden verhoogd, anders start Elasticsearch niet:

```bash
# Permanent instellen (overleeft reboot)
echo "vm.max_map_count=262144" | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```

Zonder deze instelling geeft de Domains-pagina in de UI "No Domains Yet" terwijl de domeinen via de API wél zichtbaar zijn. Zie [7. Bekende foutpatronen](7.-Bekende-foutpatronen) voor meer details.

## Snel starten

```bash
git clone https://github.com/FritsdeGroot/ggm-naar-openmetadata.git
cd ggm-naar-openmetadata

python3 extract_ggm_qea.py --versie v3.0.0

export OM_HOST="http://<jouw-openmetadata-ip>:8585"
export OM_JWT_TOKEN="<jwt-token-van-de-bot>"

python3 ggm_naar_openmetadata_domains.py --versie v3.0.0
python3 ggm_objecttypen_naar_openmetadata.py --versie v3.0.0 --alle --met-attributen --met-relaties
```
