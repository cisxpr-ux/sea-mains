# sea-mains

Les mains de SEA. Nos agents IA pilotent les applications de l'ordinateur (Windows, macOS, Linux) : ils observent,
cliquent, tapent, font défiler, glissent-déposent, ouvrent des fenêtres.

## Ce que c'est

Un outil en ligne de commande qui lit l'arbre d'accessibilité du système (UI Automation sur Windows, AX sur macOS,
AT-SPI sur Linux) au lieu de regarder des pixels. Chaque bouton, champ ou menu reçoit une référence ; l'agent agit
sur cette référence, puis relit l'écran pour vérifier. Le clic tombe donc toujours sur le bon élément : le bouton
« Fermer » de cette fenêtre-là, pas un point de l'écran.

L'outil ne contient aucune IA : c'est SEA qui décide, sea-mains qui exécute.

```bash
agent-desktop snapshot --app "Bloc-notes" -i      # ce que voit l'agent, chaque élément avec sa référence
agent-desktop click @s8f3k2p9:e3                  # il clique sur l'élément e3 de cette capture
agent-desktop type @s8f3k2p9:e5 "Bonjour"         # il tape dans un champ
```

## Installer

La commande garde son nom d'origine :

```bash
npm install -g agent-desktop
```

## Crédit

sea-mains est un clone de [agent-desktop](https://github.com/vercel-labs/agent-desktop) de Vercel Labs, sous licence
[Apache-2.0](../LICENSE). Le moteur (`crates/`, `src/`, `skills/`) est leur travail ; nous le gardons relié à leur
dépôt pour reprendre leurs corrections. La documentation technique d'origine est dans [README.md](../README.md).
