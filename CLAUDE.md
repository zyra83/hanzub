# hanzub

Playbook Ansible (`install-tools.yml`, qui importe les listes de tâches de `tasks/`) qui installe les outils de dev
Kubernetes et utilitaires quotidiens sur Ubuntu/Debian (APT + binaires GitHub/GCS).
Cible : la machine locale. Langue du projet : français (noms de tâches, commentaires, README).

## Mode d'exécution en production
Le playbook est lancé par `ansible-pull` (depuis ce dépôt git), via un service systemd
one-shot, au **premier démarrage** du master Ubuntu fraîchement installé avec un
`autoinstall.yml`. Le service et l'`autoinstall.yml` ne sont pas dans ce dépôt.

Conséquences pour le playbook :
- Il s'exécute en **root**, sans TTY ni `-K` : ne jamais dépendre d'un mot de passe sudo
  ni d'une saisie interactive.
- Il est exécuté à un moment où le réseau vient tout juste de monter : les téléchargements
  (dépôts APT, GitHub, GCS) doivent rester tolérants (le service doit attendre
  `network-online.target`).
- Il doit rester **autonome** : tout fichier ou variable nécessaire doit être dans le dépôt
  (pas de `--extra-vars` ni d'inventaire externe). `ansible-pull` utilise `localhost` en
  connexion locale, d'où `hosts: all`.
- Le fichier doit être à la racine du dépôt et sera appelé explicitement
  (`ansible-pull … install-tools.yml`), car le nom par défaut d'`ansible-pull` est `local.yml`.
- Il doit être idempotent : un échec au premier boot doit pouvoir être relancé sans casse.
- Tout ce qui est poussé sur la branche suivie par `ansible-pull` est appliqué sur les
  machines : tester avant de pousser.

## Specs
Les spécifications sont dans `doc/specs/` (gabarit dans `doc/specs/README.md`) et font foi.
- Les lire avant de coder ; implémenter uniquement ce qu'elles demandent.
- En cas de conflit avec le playbook existant ou d'ambiguïté, le signaler plutôt que deviner.
- Une fois codée, passer le statut de la spec à « Implémentée » et mettre à jour le README.

## Commandes
- Exécution : `ansible-playbook -i localhost, -c local -K install-tools.yml`
- Syntaxe : `ansible-playbook -i localhost, -c local --syntax-check install-tools.yml`
- Simulation : ajouter `--check --diff -K`
- Lint : `ansible-lint install-tools.yml` (si installé)
- Installation minimale : ajouter `--tags minimal` (tag posé sur les imports 00, 02, 06, 07, 08 et
  sur la tâche « socle minimal » de `tasks/03-outils-quotidiens.yml` ; `--list-tasks --tags minimal`
  pour voir le périmètre). Tout nouvel outil doit décider s'il porte ce tag. Il n'y a pas de
  second playbook.

## Structure du playbook (règle à respecter à chaque édition)
`install-tools.yml` est un **orchestrateur** : un seul play (vars, pre_tasks = asserts APT +
architecture) qui appelle des listes de tâches via `ansible.builtin.import_tasks`.
**Ne jamais ajouter de tâche directement dans `install-tools.yml`.**

- Une spec `doc/specs/NN-nom.md` ⇔ une liste de tâches `tasks/NN-nom.yml` (même numéro,
  même nom), importée dans `install-tools.yml` dans l'ordre des numéros. En tête du fichier
  de tâches : `# Spec : doc/specs/NN-nom.md`.
- Seule exception : `tasks/00-prerequis.yml` (socle commun : prérequis APT, répertoire des clés),
  sans spec.
- Une spec « À faire » n'est pas importée tant qu'elle n'est pas implémentée ; à l'implémentation,
  créer le fichier de tâches, l'importer et passer la spec à « Implémentée ».
- Les variables (versions, `binary_architecture`) restent dans `vars:` de `install-tools.yml` ;
  les fichiers de tâches ne contiennent que des tâches (pas d'en-tête de play).
- Chemins d'import relatifs au playbook (`tasks/…`) : compatible avec `ansible-pull`, qui exécute
  le playbook depuis la copie du dépôt. Pas de sous-playbooks (`import_playbook`) : ils
  répéteraient hôtes, `become` et variables.
- Le nom d'une tâche importée doit rester unique et lisible dans la sortie d'`ansible-pull`
  (pour le suivi) ; le nom du bloc d'import indique la spec concernée.

## Fichiers
- `README.md` : usage ; à tenir à jour quand la liste d'outils change
- `tasks/` : listes de tâches, une par spec
- `doc/specs/` : les specs (voir plus haut)
- Le bas du playbook contient une liste TODO d'outils à ajouter en commentaire
  (argocd, cilium, dyff, gator, hauler, jf, kind, kubectl-argo-rollouts, ntfy, opa, yamlfmt…)

## Conventions
- Modules en FQCN (`ansible.builtin.*`), noms de tâches en français, verbe à l'infinitif.
- Versions épinglées dans `vars:` (`k9s_version`, `minikube_version`, `kubernetes_minor_version`) ;
  ne jamais coder une version en dur dans une tâche.
- Architecture via `binary_architecture` (amd64/arm64) pour les binaires téléchargés.
- Binaires installés dans `/usr/local/bin` avec mode `0755`.
- Clés APT dans `/etc/apt/keyrings/*.asc` + `signed-by=` dans la source (pas de `apt-key`, pas de dearmor).
- Le playbook doit rester idempotent : relancé deux fois, 0 `changed` la 2e fois
  (attention à `force: true` sur minikube qui retélécharge à chaque run).
- Commentaire inline pour chaque paquet de `tasks/03-outils-quotidiens.yml`.
- Préférer un module dédié à `command`/`shell` (`file`, `copy`, `get_url`, `unarchive`,
  `lineinfile`, `user`, `systemd`…). Si `command`/`shell` est inévitable : `creates:` ou
  `changed_when` (et `failed_when` si besoin) pour que la tâche reste idempotente.
- Handlers : inutilisables dans une liste de tâches importée (`import_tasks`) ; utiliser
  `register` + tâche `when: <résultat> is changed` (ex. redémarrage de Docker, de l'agent GLPI).
- Opération risquée : `block` / `rescue` / `always` (nettoyage dans `always`).
- Variable facultative : `{{ ma_var | default('valeur') }}` plutôt qu'une variable non définie.
- YAML : 2 espaces, jamais de tabulation ; entre guillemets toute valeur contenant `: `.

## Pièges connus
- Les vars `kubernetes_keyring` et `helm_keyring` (chemins `.gpg`) sont inutilisées :
  les tâches utilisent des chemins `.asc` en dur. Unifier plutôt que d'ajouter un 3e chemin.
- `apt-transport-https` et `gnupg` sont installés à la fois dans `00-prerequis` et
  `03-outils-quotidiens` (inoffensif, à dédoublonner).
- La refactorisation en `tasks/` n'a pas pu être validée avec `--syntax-check` (ansible absent
  de la machine de rédaction) : lancer la vérification avant de pousser.
- Le dépôt Kubernetes est ajouté avec `lineinfile` alors que Helm utilise `apt_repository`.
- Le dépôt Helm vient de packages.buildkite.com (l'ancienne URL baltocdn ne marche plus).
- Après ajout d'un dépôt APT, `update_cache: true` est nécessaire à l'installation suivante.

## Débogage
- Identifier la catégorie : réseau/téléchargement, module, syntaxe YAML, variable non définie.
- Verbosité progressive : `-v` (résultats), `-vv` (paramètres), `-vvv` (détails), `-vvvv`
  (interne) ; commencer à `-v`.
- `ansible-doc ansible.builtin.<module>` pour vérifier les paramètres de la version installée
  (`ansible --version` : le module `git` d'ansible-core 2.22 plante sur un clone resté en HEAD détaché, cf. Powerlevel10k).
- Reprendre au milieu : `--start-at-task "Nom exact"`, pas à pas : `--step`, une partie :
  `--tags` ou `--list-tasks`.
- Variable douteuse : tâche `ansible.builtin.debug` avec `var:` (à retirer ensuite).
- Durée des tâches : `ANSIBLE_CALLBACKS_ENABLED=ansible.posix.profile_tasks` (sans fichier de config).

## Workflow
- Ajouter les tâches une par une et vérifier après chacune (incrémental) plutôt que d'écrire
  toute une liste d'un coup.
- Cycle de validation à chaque modification : `--syntax-check`, puis `--check --diff`, puis
  exécution réelle, puis 2e exécution (0 `changed`) sur une VM/conteneur Ubuntu avant de commiter.
- Commits courts en français ou anglais, dans le style de l'historique.
- Mettre à jour le README (section « Organisation » et « Ce qui est installé ») quand une spec
  est implémentée ou un outil ajouté.

## Skills Ansible
Les skills de `.claude/skills/` (`ansible-playbook`, `ansible-debug`, `ansible-convert`,
`ansible-interactive`) sont des conseils génériques : en cas de divergence, ce fichier prime
(orchestrateur unique + `tasks/`, `ansible-pull`, pas d'`ansible.cfg`). Leurs conseils sur
`become` ne sont pas repris.
