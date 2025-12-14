# NordicCloud Internal Tools

> **ARCHIVED** - Ce repo est obsolète suite au départ de Julien Mercier (mars 2024)

## Description

Outils internes pour l'administration de l'infrastructure NordicCloud Solutions.

- Backup automatisé des bases de données clients
- Monitoring VPN entreprise
- Scripts d'analyse de logs

## Stack Technique

- PostgreSQL 14 (datacenter Amsterdam)
- OpenVPN 2.5.x
- Python 3.11

## Configuration

Voir `config/db_config.example.ini` pour la configuration de la base de données.

**Note** : Les credentials de production sont stockés dans AWS Secrets Manager (région `eu-west-1`).

## Historique

- **2024-03-15** : Dernier commit avant fermeture du repo
- **2024-01-20** : Migration du datacenter Toulouse → Amsterdam
- **2023-11** : Création du repo

---

**Maintainer** : Julien Mercier (j.mercier@nordiccloud.com) - *Plus avec l'entreprise*
