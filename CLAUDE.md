# sea-mains — consigne pour un agent de code

sea-mains, ce sont les mains de SEA : nos agents pilotent les apps de bureau (Windows, macOS, Linux). C'est notre clone de [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop)
(Apache-2.0), relié à lui par le remote `vercel` pour reprendre ses corrections.

## Deux couches, jamais mélangées

- **Le moteur** (`crates/`, `src/`, `skills/`, `tests/`, `probes/`, `npm/`, `apps/`, `.github/workflows/`) reste
  celui de Vercel, avec ses propres règles : `AGENTS.md`, à suivre à la lettre pour toute ligne de Rust (anglais,
  400 lignes par fichier, pas de commentaire en ligne, tests par système). On n'y touche que pour corriger un défaut,
  à la source, comme ils le feraient eux-mêmes.
- **Notre couche** vit dans des fichiers que le moteur n'a pas : ce `CLAUDE.md`, `.github/README.md` (la page du
  dépôt, en français) et chaque fichier que nous ajoutons pour SEA. Elle est en français, commentée, un petit fichier par fonction.

Ainsi, `git fetch vercel && git merge vercel/main` reprend leurs corrections sans conflit.

## Comment on travaille (Clément)

- Corriger à la source : jamais de patch, d'override ni de rafistolage.
- Seulement ce qui est demandé, une chose à la fois.
- Les commentaires, `.github/README.md` et ce fichier se mettent à jour dans le même commit que le code.
- Réponses en français, courtes ; dernière ligne : « Commentaires : vérifiés · README : <chemins mis à jour> ».

@AGENTS.md
