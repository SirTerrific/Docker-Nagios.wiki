# Tests et intégration continue

## Test de fumée : `tests/smoke.sh`

Usage : `bash tests/smoke.sh <conteneur> [version-attendue]`. Le script vérifie un conteneur **déjà démarré** à partir de l'image.

Les requêtes HTTP partent d'un conteneur `curlimages/curl` qui partage l'espace réseau du conteneur testé (`--network container:<nom>`). Le test fonctionne ainsi sans publier de port, aussi bien sur un runner GitHub que sous `act`. Variables utilisables : `NAGIOSADMIN_USER`, `NAGIOSADMIN_PASS`, `CURL_IMAGE`.

Vérifications, dans l'ordre :

1. Attente qu'Apache réponde (au plus 60 essais espacés de 2 s).
2. `nagios --version` correspond à la version attendue, si elle est fournie.
3. `nagios -v nagios.cfg` affiche `Total Errors:   0`.
4. Les services runit `apache`, `nagios`, `nsca`, `postfix` et `rsyslog` sont en état `run:`.
5. Codes HTTP : `/nagios/` sans authentification → 401. Avec authentification → 200 pour `/nagios/`, `status.cgi?host=all`, `/nagios/nagiostv/` et `/cgi-bin/show.cgi?host=localhost` (nagiosgraph).
6. `status.cgi` liste `localhost`.
7. Protection CSRF de `cmd.cgi` (Nagios ≥ 4.5.13) :
   - un POST d'ajout de commentaire sans cookie est rejeté (« Invalid or missing CSRF cookie ») ;
   - un GET sur le formulaire renvoie le cookie `NagFormId` ;
   - un POST avec ce cookie et le champ `nagFormId` est accepté.
8. Pipe de commandes : le commentaire accepté apparaît dans `status.dat` (au plus 30 s d'attente), et le commentaire rejeté n'y apparaît pas.

Le script affiche `PASS:`/`FAIL:` pour chaque contrôle, se termine par `ALL TESTS PASSED` ou `SOME TESTS FAILED`, et renvoie un code de sortie non nul en cas d'échec.

## Workflow GitHub Actions `build-test`

`.github/workflows/build.yml` se déclenche sur `push`, `pull_request`, `workflow_dispatch` et chaque lundi à 04:00 UTC (`schedule`), sur `ubuntu-24.04`. Étapes :

1. construction de l'image `nagios-ci:<run_id>` ;
2. démarrage du conteneur `nagios-ci-<run_id>` ;
3. extraction de la version attendue depuis la ligne `ENV NAGIOS_BRANCH` du Dockerfile, puis exécution de `tests/smoke.sh` ;
4. test de migration : `bash tests/migrate.sh nagios-ci:<run_id>` démarre `jasonrivers/nagios:latest` sur des volumes neufs, puis l'image construite sur les mêmes volumes, et relance le test de fumée ;
5. en cas d'échec : `docker logs` et les 50 dernières lignes de `nagios.log` ;
6. dans tous les cas : suppression du conteneur et de l'image.

### Permissions du token

Le workflow déclare `permissions: contents: read` au niveau racine : le `GITHUB_TOKEN` est en lecture seule par défaut.

### Publication sur ghcr.io

Le job `publish` dépend de `build-test`. Il ne s'exécute que sur `refs/heads/master`, pour un `push`, le `schedule` hebdomadaire ou un `workflow_dispatch` : les pull requests ne publient rien. Il reçoit `contents: read` et `packages: write`. Étapes :

1. connexion à `ghcr.io` avec `GITHUB_TOKEN` et l'acteur du workflow ;
2. construction de l'image `ghcr.io/<dépôt en minuscules>` avec `docker build --pull` et trois tags : `latest`, la version extraite de `ENV NAGIOS_BRANCH` (par exemple `4.5.14`) et un tag immuable `<version>-AAAAMMJJ-<sha7>` ;
3. `docker push` des trois tags.

### Exécution locale avec act

Le même workflow peut être lancé localement avec [act](https://github.com/nektos/act), en utilisant une image de runner compatible :

```sh
act push -P ubuntu-24.04=catthehacker/ubuntu:act-24.04
```

act a besoin d'un accès au démon Docker de l'hôte. Le test de fumée passe par un conteneur curl justement pour ne pas dépendre d'un port publié par le conteneur du runner.

## Dépendances et sécurité

`.github/dependabot.yml` configure Dependabot pour proposer chaque semaine des mises à jour de l'image de base Docker et des actions GitHub (écosystèmes `docker` et `github-actions`, répertoire `/`).

`SECURITY.md` indique que seule la dernière image construite depuis `master` est supportée. Les vulnérabilités se signalent par le signalement privé de GitHub, sans ouvrir d'issue publique. Celles de Nagios Core lui-même vont à nagios.org ou à l'upstream.

## Fichiers hérités supprimés

`.travis.yml`, `build.sh`, `_config.yml` et `.dockerignore` ont été retirés du dépôt : ils venaient du projet d'origine et ne testaient pas ce fork. La CI repose uniquement sur GitHub Actions.

Voir aussi [Mise à jour des versions](Mise-a-jour-des-versions) pour le test de migration sur des volumes existants.
