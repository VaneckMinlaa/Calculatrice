# Calculatrice

Calculatrice découpée en microservices, conçue comme support d'apprentissage de l'intégration et du déploiement continus : un service Spring Boot par opération, une passerelle, un annuaire Eureka, PostgreSQL, Docker Compose et un pipeline GitLab CI (build, tests, déploiement par webhook sans SSH).

## Architecture

```mermaid
flowchart LR
    client[Client / Front Angular] --> gw[calculatrice-gateway<br/>:8080]
    gw -->|/api/calculatrice/add| add[addition-service :8081]
    gw -->|/subtract| sub[subtraction-service :8082]
    gw -->|/multiply| mul[multiplication-service :8083]
    gw -->|/divide| div[division-service :8084]
    gw -->|/modulo| mod[modulo-service :8085]
    add & sub & mul & div & mod -.enregistrement.-> eureka[Eureka :8761]
    add & sub & mul & div & mod --> pg[(PostgreSQL<br/>calculatrice_db)]
```

| Composant | Port | Rôle |
| --- | --- | --- |
| `calculatrice-gateway` | 8080 | Spring Cloud Gateway : reçoit `/api/calculatrice/{opération}` et réécrit vers `/api/{opération}` |
| `Calaculatrice-eureka-service` | 8761 | Annuaire de services Eureka |
| `microservices/*-service` | 8081 à 8085 | Une opération chacun : addition, soustraction, multiplication, division, modulo |
| `calculatrice-commons` | – | DTO partagés `CalculationRequest` et `CalculationResponse` |
| `postgres-db` | 5432 | Base `calculatrice_db` |

**Pile technique :** Java 17, Spring Boot 3.4, Spring Cloud (Gateway, Netflix Eureka), Maven, PostgreSQL 15, Docker Compose, GitLab CI.

## API

Chaque opération accepte un `POST` avec deux nombres :

```bash
curl -X POST http://localhost:8080/api/calculatrice/add \
  -H "Content-Type: application/json" \
  -d '{"a": 12, "b": 30}'
```

La réponse contient `result`, `operationType` et, en cas d'erreur (division par zéro par exemple), `error`.

## Démarrage rapide

Avec Docker :

```bash
git clone https://github.com/VaneckMinlaa/Calculatrice.git
cd Calculatrice/calculatrice
cp env.template .env
docker compose up -d --build
sh health-check.sh
```

Le `Makefile` regroupe les mêmes actions (`make setup`, `make build`, `make start`, `make health`, `make logs`, `make stop`). Sous Windows, les scripts `.bat` et `.ps1` font la même chose (`setup.bat`, `START_ALL_SERVICES.bat`, `stop-services.bat`).

## Intégration et déploiement continus

Le pipeline [`.gitlab-ci.yml`](.gitlab-ci.yml) comporte trois étapes :

1. **build** : compilation et packaging Maven de tous les modules, JAR conservés comme artefacts ;
2. **test** : tests Maven contre un service PostgreSQL 15 ;
3. **deploy** : appel d'un webhook (`DEPLOY_WEBHOOK_URL`) avec l'identifiant du pipeline et l'URL des artefacts ; le serveur cible récupère et déploie lui-même, sans accès SSH depuis le runner.

Les scripts `calculatrice/scripts/deploy-{dev,staging,prod}.sh` et `rollback.sh` gèrent le déploiement par environnement. Détails : [calculatrice/DEPLOYMENT_GUIDE.md](calculatrice/DEPLOYMENT_GUIDE.md).

## Organisation du dépôt

```text
calculatrice/
  calculatrice-gateway/          Passerelle Spring Cloud Gateway
  Calaculatrice-eureka-service/  Annuaire Eureka
  calculatrice-commons/          DTO partagés
  microservices/                 Un service par opération
  scripts/                       Déploiement par environnement, retour arrière
  docker-compose*.yml, Makefile  Lancement local
Docs/                            Architecture, démarrage, tests
Calculatrice_Frond_End           Front Angular (référence de sous-module, voir ci-dessous)
.gitlab-ci.yml                   Pipeline
```

`Calculatrice_Frond_End` est enregistré comme sous-module Git, mais le fichier `.gitmodules` manque : le dossier reste vide après un clonage.

## Auteur

Vaneck Minla'a Dongmo Mintidem, étudiant ingénieur à l'Université de Technologie de Troyes, orienté DevOps et Cloud.
