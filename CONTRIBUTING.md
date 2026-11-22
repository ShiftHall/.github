# Contribuer

## Branches

- `feat/<sujet>` : nouvelle fonctionnalité
- `fix/<sujet>` : correctif
- `chore/<sujet>` : outillage, dépendances, configuration
- `docs/<sujet>` : documentation seule

La branche `main` doit rester déployable en permanence.

## Commits

Format : `type(scope): sujet`

Types acceptés : `feat`, `fix`, `chore`, `docs`, `test`, `refactor`, `perf`,
`build`, `ci`.

Le scope correspond au rôle du dépôt (`backend`, `gateway`, `web`, `infra`,
`docs`, …). Un commit traite un seul sujet.

## Pull requests

- une PR répond à une issue : la lier dans la description (`Closes #123`) ;
- taille cible : moins de 400 lignes modifiées ;
- la checklist du template de PR doit être remplie ;
- une relecture est attendue avant fusion.

> Le plan GitHub actuel ne permet pas d'imposer la revue ni la CI côté serveur.
> Ces règles relèvent donc de la discipline d'équipe.

## Règles

- aucun secret, token, clé ou fichier `.env` dans le dépôt ;
- aucun trailer `Co-authored-by`, `Signed-off-by` automatique ou mention d'un
  outil de génération dans les messages de commit ;
- toute décision structurante donne lieu à un ADR.
