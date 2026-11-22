# Démarrage rapide

Ce dépôt produit une **image Docker de Nagios Core** sur Ubuntu 24.04. L'image contient Nagios Plugins, nagiosgraph, NagiosTV, les clients NRPE et NCPA, le démon NSCA, postfix pour les notifications par mail, et plusieurs collections de plugins tiers, tous figés sur un commit précis. C'est un fork de `JasonRivers/Docker-Nagios`, prévu pour remplacer l'image `jasonrivers/nagios` sur les mêmes volumes.

## Organisation du dépôt

| Chemin | Rôle |
|---|---|
| `Dockerfile` | Toute la construction de l'image et les versions des composants |
| `overlay/` | Fichiers copiés tels quels à la racine de l'image : scripts runit, `start_nagios`, configuration Nagios d'exemple, correctif nagiosgraph |
| `tests/smoke.sh` | Test de fumée d'un conteneur en cours d'exécution |
| `.github/workflows/build.yml` | CI : build, test de fumée, test de migration, puis publication de l'image sur ghcr.io sur `master` |
| `.github/dependabot.yml` | Mises à jour hebdomadaires de l'image de base et des actions GitHub |
| `SECURITY.md` | Politique de sécurité : versions supportées et signalement privé des vulnérabilités |
| `docker-compose.yml` | Exemple d'utilisation avec des volumes nommés |
| `patches/` | Correctif `check_ifstatus`, non appliqué au build |

## Commandes de base

```sh
docker build -t nagios-fork .
docker run -d --name nagios -p 8080:80 nagios-fork
bash tests/smoke.sh nagios
```

L'interface est servie sur `http://localhost:8080/nagios/` (identifiants par défaut `nagiosadmin` / `nagios`). NagiosTV est sous `/nagios/nagiostv/`, et les graphes sous `/cgi-bin/show.cgi`.

L'image est publiée sur `ghcr.io/sirterrific/docker-nagios`, avec les tags `latest`, la version de Nagios Core (par exemple `4.5.14`) et un tag immuable `<version>-AAAAMMJJ-<sha7>`. La publication a lieu à chaque push sur `master`, après réussite du test de fumée et du test de migration, ainsi que chaque lundi à 04:00 UTC ou sur déclenchement manuel : cette reconstruction applique les correctifs de sécurité Ubuntu (`apt-get upgrade`).

## Quelle page lire ?

| Tâche | Page |
|---|---|
| Comprendre ou modifier une étape du build | [Construction de l'image](Construction-de-l-image) |
| Diagnostiquer un service qui ne démarre pas, comprendre le premier démarrage ou l'arrêt | [Démarrage et supervision runit](Demarrage-et-supervision) |
| Modifier la configuration Nagios livrée par défaut | [Configuration Nagios fournie](Configuration-Nagios) |
| Choisir les variables d'environnement et les volumes, réutiliser des volumes existants | [Variables d'environnement et volumes](Variables-et-volumes) |
| Travailler sur nagiosgraph, NagiosTV, NSCA, NRPE ou les plugins | [Modules complémentaires](Modules-complementaires) |
| Monter une version de Nagios ou d'un composant | [Mise à jour des versions](Mise-a-jour-des-versions) |
| Lancer ou étendre les tests, faire tourner la CI localement | [Tests et intégration continue](Tests-et-CI) |

## À retenir

- La configuration du site vit dans les volumes. Une nouvelle image ne remplace jamais un volume non vide.
- L'UID 997 et le GID 1001 de `nagios` sont figés pour rester compatibles avec l'image d'origine.
- Les versions se modifient uniquement dans les `ENV` du `Dockerfile`. Le tableau du `README.md` doit être mis à jour à la main.
