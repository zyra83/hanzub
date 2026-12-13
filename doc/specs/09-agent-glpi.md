# Agent GLPI

Statut : Implémentée (non testée en réel : à valider en VM)

## Objectif
Le poste remonte son inventaire au serveur GLPI du parc dès le premier démarrage :
l'agent GLPI est installé, configuré (serveur, tag) et son service est actif.
Logique reprise du playbook `ansocs` (partie Linux uniquement).

## Outils et versions
- `glpi-agent` : `1.21` (variable `glpi_agent_version`, à vérifier sur la page des releases GitHub)
- Serveur : `http://192.168.137.137` (variable `glpi_server`)
- Tag d'inventaire : `parc-bip` (variable `glpi_tag`)

## Source d'installation
Installeur Perl officiel de la release GitHub :
`https://github.com/glpi-project/glpi-agent/releases/download/<version>/glpi-agent-<version>-linux-installer.pl`
téléchargé dans `/tmp`, puis exécuté avec `--install --server=… --tag=… --type=typical --runnow --no-question`.
Perl est installé en APT au préalable (l'installeur en dépend).

## Configuration
Après l'installation, le playbook écrit `/etc/glpi-agent/conf.d/00-install.cfg`
(`server = {{ glpi_server }}`, `tag = {{ glpi_tag }}`) et redémarre `glpi-agent` uniquement si
le fichier change. Changer `glpi_server` ou `glpi_tag` s'applique donc aussi aux postes déjà installés.

## Contraintes d'installation
- Non interactif (`--no-question`), en root, sous `ansible-pull` (voir `CLAUDE.md`).
- Idempotent : l'installeur n'est lancé que si `/usr/bin/glpi-agent` est absent, le fichier de
  configuration n'est réécrit que s'il diffère ; 2e exécution à 0 `changed`.
- Téléchargement avec nouvelles tentatives (réseau tout juste monté au premier boot).
- Variables dans `vars:` de `install-tools.yml`, pas en dur dans les tâches.
- Tag `minimal` : l'agent fait partie du socle du parc.

## Critères d'acceptation
- `glpi-agent --version` répond ; `systemctl is-enabled glpi-agent` et `is-active` renvoient `enabled` / `active`.
- Le poste apparaît dans GLPI avec le tag `parc-bip`.
- Après changement de `glpi_server`, le fichier de configuration est mis à jour et le service redémarré.
- 2e exécution du playbook : 0 `changed`.

## Hors périmètre
- Version Windows (MSI) du playbook `ansocs`.
- Mise à jour de l'agent vers une version plus récente (le garde `creates` ignore une version déjà installée).
- Configuration avancée (TLS/CA du serveur, authentification, planification).
