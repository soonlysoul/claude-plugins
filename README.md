# Marketplace Claude Code `soon`

Le catalogue des plugins Claude Code de Soon. Il ne contient pas de code : chaque plugin vit dans son propre dépôt, que ce catalogue référence.

| Plugin | Rôle | Dépôt |
| --- | --- | --- |
| `plugin-nixos` | Gérer la configuration NixOS d'un poste depuis Claude Code : la trouver ou la reprendre de /etc/nixos dans un dépôt git, prouver une option avant de l'écrire, vérifier sans privilège, et s'arrêter sur la commande à lancer soi-même. Un garde refuse d'activer, d'installer impérativement et de détruire des générations. | [soonlysoul/plugin-nixos](https://github.com/soonlysoul/plugin-nixos) |
| `plugin-forge` | Crée et modifie des plugins Claude Code, du cadrage à la pull request : inventaire, interview, plan, un seul accord, travail autonome testé, bilan. | [soonlysoul/plugin-forge](https://github.com/soonlysoul/plugin-forge) |
| `plugin-engineering` | Ingénierie logicielle pilotée par preuves : profil par application, packs technologiques détectés, tâches vérifiables, implémentation et évaluation séparées, état repris hors de la conversation. | [soonlysoul/plugin-engineering](https://github.com/soonlysoul/plugin-engineering) (privé) |
| `plugin-klart` | Develops klart end to end: a pilot chains the plan's phases in fresh sessions, waits out usage limits and resumes, proves each part in its own environment, and merges each PR through a deterministic gate, behind guards that really block. | [soonlysoul/plugin-klart](https://github.com/soonlysoul/plugin-klart) (privé) |

## Installer sur un appareil

Prérequis : Claude Code 2.1.326 ou plus, et `git`. Chaque plugin a ses propres prérequis : `plugin-nixos` demande un poste NixOS, `plugin-forge` demande aussi `jq` et `gh` connecté, `plugin-engineering` demande `bash`, `jq` et `git`.

```bash
claude plugin marketplace add soonlysoul/claude-plugins
claude plugin install plugin-nixos@soon --scope user
claude plugin install plugin-forge@soon --scope user
claude plugin install plugin-engineering@soon --scope user
```

`plugin-klart` ne sert que dans le dépôt de klart : l'installer depuis ce dépôt, avec `--scope project`.

**Dépôts privés.** `plugin-engineering` et `plugin-klart` vivent dans des dépôts privés : l'appareil doit être connecté à GitHub, sans quoi leur installation et leurs mises à jour échouent. Une fois suffit :

```bash
gh auth login
gh auth setup-git
```

Sur un NixOS fraîchement installé, où ni Claude Code ni git ne sont encore déclarés, voir le [README de `plugin-nixos`](https://github.com/soonlysoul/plugin-nixos#installer).

En session : `/plugin marketplace add soonlysoul/claude-plugins`, puis `/plugin install plugin-nixos@soon`.

**Appareil sans clé SSH GitHub.** Pour un dépôt GitHub, Claude Code essaie d'abord SSH. Exportez `CLAUDE_CODE_PLUGIN_PREFER_HTTPS=1`, dans le profil du shell ou dans le bloc `env` de `~/.claude/settings.json`, pour passer directement par HTTPS. Sans cette variable, l'installation depuis `/plugin` et les mises à jour échouent sur un tel appareil.

Vérifier : `claude plugin list`, puis `claude plugin details plugin-nixos`.

## Mises à jour automatiques

Activez une fois la mise à jour automatique du catalogue : `/plugin` → Marketplaces → `soon` → *Enable auto-update*, ou dans `~/.claude/settings.json` :

```json
"extraKnownMarketplaces": {
  "soon": { "source": { "source": "github", "repo": "soonlysoul/claude-plugins" }, "autoUpdate": true }
}
```

Ensuite, dans chaque session, quelques minutes après le premier message, Claude Code relit le catalogue et met à jour les plugins installés ; il l'annonce par « Plugin updated », et `/reload-plugins` applique la mise à jour sans attendre la session suivante.

**Chaque fusion sur `main` est une publication.** Les plugins de ce catalogue n'ont pas de champ `version` dans leur `plugin.json` : Claude Code prend alors le commit de `main` pour version, et toute fusion met donc les appareils à jour. Un plugin qui garderait un champ `version` ne se mettrait à jour que lorsque ce champ change : c'est encore le cas de `plugin-forge`, le temps d'adapter son modèle.

À la main :

```bash
claude plugin marketplace update soon
claude plugin update plugin-nixos@soon
```

## Plugins retirés

Le 9 décembre 2026, `plugin-flutter`, `plugin-motion` et `plugin-orchestrator` ont quitté le catalogue, et `plugin-forge` a remplacé `plugin-plugin`. Leurs dépôts sont archivés : ils restent lisibles, mais ne changent plus. Le 14 décembre 2026, `plugin-appforge` a quitté le catalogue : Soon le garde comme plugin local, chargé depuis son dossier ; son dépôt reste en place.

Le catalogue le dit à Claude Code : `renames` renvoie `plugin-plugin` vers `plugin-forge` et les autres vers `null`, et `forceRemoveDeletedPlugins` demande de désinstaller un plugin retiré. Après `claude plugin marketplace update soon`, à la session suivante, un appareil charge donc `plugin-plugin` sous le nom `plugin-forge` et retire les autres. Si `claude plugin list` les montre encore :

```bash
claude plugin install plugin-forge@soon --scope user          # s'il manque
claude plugin uninstall plugin-plugin@soon --scope user
claude plugin uninstall plugin-appforge@soon --scope user
```

Une installation limitée à un projet (`--scope project` ou `--scope local`) se désinstalle depuis ce projet, avec la même portée.

## Désinstaller

```bash
claude plugin uninstall plugin-nixos@soon --scope user
claude plugin marketplace remove soon     # retire aussi les plugins installés depuis ce catalogue
```

## Modifier un plugin

Sur le poste de Soon, chaque plugin a son dossier dans `~/Documents/plugins/<nom du plugin>`, ce catalogue est cloné dans `~/Documents/plugins/catalogue`, et les copies de travail d'une branche vont dans `~/Documents/plugins/chantiers/`.

1. Faire le changement sur une branche du dépôt du plugin.
2. L'essayer sans rien publier : `claude --plugin-dir ~/Documents/plugins/<nom du plugin>` charge le dossier à la place de la version installée, pour cette session seulement.
3. Ouvrir une pull request, puis la fusionner sur `main`.
4. Les appareils en mise à jour automatique la reçoivent seuls (section précédente). Le catalogue n'a pas à changer, sauf si la description du plugin a changé.

## Ajouter, aligner ou retirer un plugin

Le skill `/plugin-forge:marketplace` de [`plugin-forge`](https://github.com/soonlysoul/plugin-forge) fait ce travail sur demande. Il lit l'état du catalogue sur GitHub, puis ajoute un plugin, aligne les descriptions sur les `plugin.json` ou retire et renomme un plugin. Tout part dans une seule pull request, après un plan approuvé. À la main, pour ajouter un plugin :

1. Publier le plugin dans son propre dépôt, avec un `.claude-plugin/plugin.json` dont `name` est en kebab-case et égal au nom du dépôt, sans champ `version`.
2. Ajouter une entrée dans `.claude-plugin/marketplace.json`, avec **le même `name`** que celui du `plugin.json`, et sa `description` recopiée du `plugin.json` :

   ```json
   {
     "name": "mon-plugin",
     "source": { "source": "github", "repo": "soonlysoul/mon-plugin" },
     "description": "Une ligne affichée dans /plugin."
   }
   ```

   Ni `version`, ni `ref` dans l'entrée : Claude Code suit la branche par défaut du dépôt.
3. Ajouter sa ligne au tableau et, s'il s'installe pour tout le compte, sa ligne d'installation ci-dessus, valider, puis ouvrir une pull request (plusieurs PR parallèles sur ce catalogue se gênent : les regrouper) :

   ```bash
   claude plugin validate .
   ```

   Sans champ `version`, `--strict` échoue sur l'avertissement « No version specified » : c'est attendu.

4. Sur chaque appareil : `claude plugin marketplace update soon`, puis `claude plugin install mon-plugin@soon`.

Un plugin hébergé dans un dépôt privé peut figurer ici, comme `plugin-engineering` et `plugin-klart` : chaque appareil doit alors être connecté à GitHub (`gh auth login`, puis `gh auth setup-git`).

## Licence

MIT, voir [LICENSE](LICENSE). Chaque plugin a sa propre licence dans son dépôt.
