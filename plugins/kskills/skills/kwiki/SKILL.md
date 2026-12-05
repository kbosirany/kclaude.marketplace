---
name: kwiki
description: >-
  Méthode des wikis LLM de Kevin (kwiki.perso, kwiki.inrae) : couches raw/,
  wiki/, AGENTS.md. Use when ingesting a source into a wiki, answering a
  question from one, linting it, or creating a new wiki.
---

# kwiki : la méthode des wikis LLM

Un wiki LLM est une base de connaissance en Markdown que l'agent écrit et
tient à jour ; l'humain choisit les sources, pose les questions et valide.
Le savoir est compilé une fois, à l'ingestion, puis entretenu : il ne se
redécouvre pas à chaque question. Patron d'origine :
<https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f>.

Cette page est la seule source de la méthode. Ce qui est propre à un wiki
(son but, ses sections, ses scripts, ses décisions) va dans son
`AGENTS.md`. Lire cet `AGENTS.md` avant toute opération.

## Les trois couches

| Couche | Rôle | Qui écrit |
| --- | --- | --- |
| `raw/` | sources, vérité de terrain | l'humain ou un script d'ingestion |
| `wiki/` | pages de synthèse liées | l'agent |
| `AGENTS.md` | schéma : but, sections, règles locales | l'humain et l'agent |

- `raw/` est immuable : l'agent le lit et ne le retouche jamais à la main.
  Un script d'ingestion peut y réécrire son propre fichier de données
  (instantané daté). Les saisies manuelles de l'humain (corrections,
  validations) y vivent aussi, dans des fichiers à part.
- `wiki/` appartient à l'agent. L'humain le lit, et corrige en passant par
  `raw/` ou en le demandant.
- `AGENTS.md` évolue avec l'usage : chaque règle nouvelle y est datée.
  `CLAUDE.md` contient seulement `@AGENTS.md`.

Arborescence d'un wiki :

```
AGENTS.md            schéma
raw/<section>/       sources d'une section
wiki/index.md        catalogue, lu en premier
wiki/log.md          journal, en ajout seul
wiki/<section>/      pages d'une section
R/ ou scripts/       scripts d'ingestion, s'il y en a
```

## Sections générées

Quand une section dérive d'un fichier de données (JSON, YAML), le fichier
est le produit et les pages en sont des vues. Un script lit `raw/`, écrit
les pages et met à jour l'index et le log. Pour une telle section :

- relancer le script au lieu d'éditer ses pages : la prochaine exécution
  écraserait la retouche ;
- corriger une erreur dans le fichier de saisie manuelle de `raw/`, ou
  dans le script ;
- chaque page générée porte `genere_par:` dans son frontmatter.

L'`AGENTS.md` du wiki nomme ses sections générées et la commande à lancer.

## Conventions de page

Une page = un fichier `.md` dans `wiki/<section>/`. Son nom de fichier est
l'identifiant de la chose décrite (nom du dépôt, de l'outil, du concept),
unique dans le wiki.

Frontmatter YAML, lisible par Obsidian et Dataview :

```yaml
---
titre: kpkg.r
type: depot          # depot, famille, synthese, source, concept, reponse
sources:
  - raw/depots/krepo.json
maj: 2026-12-05      # date de la dernière modification du fond
statut: valide       # ou a-valider
genere_par: R/render_depots.R # pages générées seulement
tags: []
---
```

Corps : un titre `#`, un paragraphe qui dit ce qu'est la chose, puis des
sections `##`. Chaque affirmation tirée d'une source la cite (chemin dans
`raw/` ou URL). Une affirmation rédigée par l'agent sans source porte la
mention « à valider » à côté d'elle, et la page passe en
`statut: a-valider`. Seul l'humain lève cette mention.

Liens :

- dans un même wiki, `[[nom-de-page]]` ou `[[nom-de-page|texte]]` ;
- d'un wiki vers un autre, chemin depuis la racine du coffre Obsidian :
  `[[kwiki.perso/wiki/depots/kpkg.r|kpkg.r]]` ;
- chaque page reçoit au moins un lien entrant (l'index compte).

Diagrammes : blocs ` ```mermaid `, que GitHub, GitLab et Obsidian
affichent. Les identifiants de nœud n'ont ni point ni tiret.

## `wiki/index.md`

Catalogue de toutes les pages, par section. L'agent le lit en premier pour
répondre, et le met à jour à chaque ingestion.

```markdown
# Index

## Dépôts (`wiki/depots/`)

- [[carte-des-depots]] : carte des dépôts par famille (48 dépôts)
- [[kpkg.r]] : crée un package R avec mes conventions (maj 2026-12-05)
```

Une ligne par page : lien, deux-points, résumé d'une ligne, et entre
parenthèses ce qui aide à choisir (date, nombre de sources). Une section
générée réécrit seulement son bloc, entre
`<!-- debut:<section> -->` et `<!-- fin:<section> -->`.

## `wiki/log.md`

Journal chronologique en ajout seul : les entrées nouvelles vont en bas.

```markdown
## [2026-12-05] ingest | Carte des dépôts

- sources : raw/depots/krepo.json
- pages : 47 créées, 0 supprimées ; index mis à jour
- à suivre : 12 rôles à valider
```

En-tête exact : `## [AAAA-MM-JJ] ingest|query|lint | titre`. Les dernières
entrées : `grep "^## \[" wiki/log.md | tail -5`.

## Opérations

### ingest : intégrer une source

1. Déposer la source dans `raw/<section>/`, ou lancer le script
   d'ingestion de la section.
2. Lire la source et dire à l'humain ce qu'elle apporte et ce qu'elle
   contredit.
3. Écrire ou mettre à jour la page de la source, puis chaque page qu'elle
   touche (entités, concepts, synthèses). Une source en touche souvent dix.
4. Mettre à jour `wiki/index.md`.
5. Ajouter l'entrée `ingest` au log.

Fini quand chaque affirmation nouvelle est dans une page qui cite la
source, chaque page touchée a son `maj:` du jour, et l'index liste chaque
page créée.

### query : répondre depuis le wiki

1. Lire `wiki/index.md`, puis les pages qu'il désigne.
2. Répondre en citant les pages (`[[...]]`) et, au besoin, les sources.
3. Si la réponse a de la valeur au-delà de la conversation (comparaison,
   décision, synthèse), la classer en page `type: reponse`, l'ajouter à
   l'index et noter l'entrée `query` au log.

Si le wiki ne sait pas, le dire, puis proposer une source à ingérer.

### lint : contrôle de santé

Passer chaque point sur tout le wiki, puis noter l'entrée `lint` au log
avec ce qui a été corrigé et ce qui reste :

- contradictions entre pages ;
- affirmations périmées par une source plus récente ;
- pages orphelines (aucun lien entrant) et liens cassés ;
- notions citées sans page à elles ;
- renvois manquants entre pages liées ;
- frontmatter incomplet, `maj:` absent ;
- mentions « à valider » anciennes, à remonter à l'humain ;
- respect du sens unique entre wikis (section suivante).

Proposer ensuite les questions et sources qui combleraient les manques.

## Plusieurs wikis : le sens unique

Kevin tient deux wikis, séparés par la propriété des données et leur droit
de stockage, pas par le sujet :

- `kwiki.perso`, privé sur GitHub : ce qui lui appartient ;
- `kwiki.inrae`, privé sur la forge INRAE : le contenu professionnel.

« kwiki » nomme le système : ce skill et le coffre Obsidian. Le coffre
est le dossier `kwiki/` sous la racine des clones (`D:\Git` sur Windows,
`~/Git` sur Ubuntu) ; ce n'est pas un dépôt. Il contient les clones
`kwiki.perso/` et `kwiki.inrae/`, et `.obsidian/`, hors des dépôts.
Aucun chemin absolu n'entre dans un dépôt : un clone marche pareil sur
chaque machine.

Les liens vont dans un seul sens :

- `kwiki.inrae` peut lier vers des pages de `kwiki.perso` ;
- `kwiki.perso` nomme un élément pro (son nom, et ce que son `AGENTS.md`
  autorise en plus) et s'arrête là : le contenu pro reste sur la forge,
  dans `kwiki.inrae`.

Chaque wiki pointe vers une page de l'autre au lieu d'en recopier le
texte : une seule source par fait.

## Créer un wiki

1. Créer le dépôt avec `raw/`, `wiki/index.md`, `wiki/log.md`,
   `AGENTS.md` et `CLAUDE.md` (`@AGENTS.md`).
2. Écrire l'`AGENTS.md` : le but, un renvoi à ce skill, les sections et
   leurs scripts, ce qui peut y entrer ou non, les décisions datées.
3. Placer le clone dans le coffre `<racine>/kwiki/`.
