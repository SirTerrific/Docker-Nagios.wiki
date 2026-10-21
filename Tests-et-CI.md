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

`.github/workflows/build.yml` se déclenche sur `push`, `pull_request` et `workflow_dispatch`, sur `ubuntu-24.04`. Étapes :

1. construction de l'image `nagios-ci:<run_id>` ;
2. démarrage du conteneur `nagios-ci-<run_id>` ;
3. extraction de la version attendue depuis la ligne `ENV NAGIOS_BRANCH` du Dockerfile, puis exécution de `tests/smoke.sh` ;
4. en cas d'échec : `docker logs` et les 50 dernières lignes de `nagios.log` ;
5. dans tous les cas : suppression du conteneur et de l'image.

### Exécution locale avec act

Le même workflow peut être lancé localement avec [act](https://github.com/nektos/act), en utilisant une image de runner compatible :

```sh
act push -P ubuntu-24.04=catthehacker/ubuntu:act-24.04
```

act a besoin d'un accès au démon Docker de l'hôte. Le test de fumée passe par un conteneur curl justement pour ne pas dépendre d'un port publié par le conteneur du runner.

## Scripts hérités

- `.travis.yml` clone le dépôt upstream `JasonRivers/Docker-Nagios` et lance `./build.sh`. Il date de Travis CI et ne teste pas ce fork.
- `build.sh` construit l'image `nagios` et la démarre sur le port 8080, sans aucune vérification.

Ces deux fichiers sont exclus du contexte Docker par `.dockerignore`.

Voir aussi [[Mise à jour des versions|Mise-a-jour-des-versions]] pour le test de migration sur des volumes existants.
