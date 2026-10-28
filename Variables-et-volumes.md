# Variables d'environnement et volumes

## Variables d'environnement

Toutes les variables sont déclarées par `ENV` dans le `Dockerfile`. Pour savoir si un `-e` passé à `docker run` a un effet, il faut regarder **à quel moment** la variable est lue.

| Variable | Défaut | Lue | Effet |
|---|---|---|---|
| `NAGIOSADMIN_USER` / `NAGIOSADMIN_PASS` | `nagiosadmin` / `nagios` | au démarrage | Crée `htpasswd.users` **seulement s'il n'existe pas**. Un avertissement est écrit sur stderr si le mot de passe vaut encore `nagios`. Les droits CGI restent accordés à `nagiosadmin` dans `cgi.cfg`. |
| `MAIL_RELAY_HOST` | vide | au démarrage (postfix) | Définit `relayhost` dans `main.cf`. |
| `MAIL_INET_PROTOCOLS` | vide | au démarrage (postfix) | Définit `inet_protocols`. |
| `NAGIOS_FQDN` | `nagios.example.com` | build **et** démarrage | Au build : `mailname` de postfix et `ServerName` d'Apache. Au démarrage : `mydestination` et `/etc/mailname`. |
| `NAGIOS_TIMEZONE` | `UTC` | build **et** démarrage | Au build : `use_timezone` ajouté à `nagios.cfg`. Au démarrage : `TZ` d'Apache. Avec un volume `etc` existant, le fuseau de Nagios reste celui écrit dans son `nagios.cfg`. |
| `NAGIOS_HOME`, `NAGIOS_USER`, `NAGIOS_GROUP`, `NAGIOS_CMDUSER`, `NAGIOS_CMDGROUP`, `APACHE_RUN_*` | `/opt/nagios`, `nagios` | build | Chemins et comptes figés dans les binaires compilés. Ne pas les changer à l'exécution. |
| `NAGIOS_BRANCH` … `NAGIOSTV_VERSION` | voir Dockerfile | build | Versions des composants (voir [Mise à jour des versions](Mise-a-jour-des-versions)). |

## Volumes

| Chemin | Contenu |
|---|---|
| `/opt/nagios/etc` | Configuration Nagios, `htpasswd.users`, `nsca.cfg`, `conf.d/`, `monitor/` |
| `/opt/nagios/var` | `status.dat`, `retention.dat`, `nagios.log`, `perfdata.log`, pipe `rw/nagios.cmd` |
| `/opt/nagiosgraph/etc` | Configuration nagiosgraph (`ngshared.pm`, `nagiosgraph.conf`, …) |
| `/opt/nagiosgraph/var` | Bases RRD des graphes |
| `/opt/Custom-Nagios-Plugins` | Plugins propres au site, à référencer explicitement dans la configuration |
| `/var/log/apache2` | Journaux Apache |

Au démarrage, `start_nagios` remplit chacun des quatre premiers volumes avec l'exemple de `/orig` **s'il est vide**. Il ne modifie jamais un volume qui contient déjà des fichiers (voir [Démarrage et supervision](Demarrage-et-supervision)).

Le fichier `docker-compose.yml` montre ce modèle : cinq volumes nommés (`nagiosetc`, `nagiosvar`, `customplugins`, `nagiosgraphvar`, `nagiosgraphetc`) sur l'image `ghcr.io/sirterrific/docker-nagios:latest`. Ce fichier utilise l'ancienne clé `version: '3'` et ne déclare aucun port.

## Compatibilité avec les volumes existants

Le fork est conçu pour remplacer l'image `jasonrivers/nagios` sur les mêmes volumes, sans migration :

- **UID et GID.** L'utilisateur `nagios` est créé avec l'UID 997 et le groupe `nagios` avec le GID 1001, comme dans l'image d'origine. Si ces identifiants changeaient, les fichiers des volumes existants, comme `retention.dat` et `htpasswd.users`, appartiendraient à un utilisateur inconnu, et Nagios ne pourrait plus les écrire.
- **Chemins.** Les chemins des volumes et de la configuration (`/opt/nagios`, `/opt/nagiosgraph`) sont inchangés. Un `nagios.cfg` existant continue de pointer vers les bons fichiers.
- **Configuration préservée.** Une nouvelle image n'écrase ni `nagios.cfg`, ni `cgi.cfg`, ni les objets d'un volume existant. En contrepartie, les nouveautés des fichiers d'exemple ne sont pas propagées : il faut les reporter à la main si on en a besoin.

## Identifiants par défaut

L'interface web est accessible sur `/nagios/` avec `nagiosadmin` / `nagios`. **Changez ce mot de passe** sur toute instance exposée : modifiez `htpasswd.users` dans le volume, ou bien fournissez `NAGIOSADMIN_PASS` au tout premier démarrage.
