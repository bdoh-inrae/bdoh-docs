# CLAUDE.md : routeur du projet BDOH

## Rôle de ce fichier

Ce fichier ne contient **aucune vérité de fond**. Il donne le contexte minimal,
dit qui possède quoi, rappelle les invariants à ne pas casser sans décision, et
renvoie au reste. Rien de ce qui est ici ne fait autorité sur autre chose.

Règle de propriété, valable pour tous les fichiers du projet : **une information
a un seul propriétaire, les autres fichiers pointent et ne recopient pas.**
Quand une information vit à deux endroits, elle finit par diverger ; c'est la
double vérité que le modèle lui-même s'interdit. Le projet en a déjà fait les
frais : la version de DataCite était figée dans le modèle alors que
`modele/sources.md` en est le propriétaire, et elle a vieilli sans que personne
le voie.


## Contexte du projet

BDOH (Base de Données des Observatoires Hydrologiques) est un système
d'information développé à INRAE UR RiverLy pour la gestion et le partage de
données issues d'une dizaine d'observatoires environnementaux français, en lien
avec les réseaux OZCAR et Theia.

Le modèle repose sur une base TimescaleDB et deux couches : une couche IoT brute
(STA 1.1) et une couche métier BDOH (données validées et dérivées), cousues par
`TimeSeriesSource`. Il s'aligne sur plusieurs standards, dont la liste et l'état
daté vivent dans `modele/sources.md` et nulle part ailleurs.

**Statut : conception, rien d'implémenté.** Aucune base ne tourne, aucun schéma
SQL n'est appliqué. Le travail porte sur les fichiers Markdown eux-mêmes.
Conséquence directe : une incohérence relevée maintenant se corrige en éditant
le modèle, sans coût de migration. C'est le bon moment pour lever les
divergences ; ce ne le sera plus une fois l'implémentation commencée.


## Qui possède quoi

Trois natures, trois dossiers. `methode/` dit **comment on travaille ensemble**.
`modele/` porte **ce sur quoi on travaille**, la vérité et sa justification.
`dev/` porte **la trace du travail en cours**. `archives/` est la poubelle qu'on
conserve : ce qui ne servira plus, gardé parce que ça a coûté du temps.

| Fichier                                      | Possède, en propre                                                                                  |
|----------------------------------------------|-----------------------------------------------------------------------------------------------------|
| `modele/modele_donnees.md`                   | la **structure** : entités, colonnes, patterns TPC, nommage, scopes d'unicité, enums SQL, suppression logique, Keyword |
| `modele/decisions.md`                        | le **pourquoi** : ADR-001 à ADR-068, alternatives écartées                                          |
| `dev/points_ouverts.md`                      | **tout ce qui reste à faire** : constats (C), modélisation (M), structure (S), divergences (D), veille (V), travaux (T) |
| `dev/points_fermes.md`                       | les **points tranchés**, texte d'origine et raisonnement de résolution. Fait autorité contre la réouverture par oubli |
| `modele/sources.md`                          | les **standards externes**, leur état daté, la table source vers entités                            |
| `methode/soul.md`                            | la **posture** : neuf réflexes de travail                                                           |
| `methode/methode.md`                         | la **méthode de travail** : protocole d'instruction d'un point, fil de travail, commits, formalisme, tableaux, contrôles |
| `dev/notes.md`                               | le **carnet de Louis**. Lecture libre, écriture seulement sur demande explicite                     |
| `modele/annexes/tpc_philosophie_synthese.md` | la **justification philosophique** du pattern TPC                                                   |
| `dev/plans/`                                 | les **plans d'action** d'un point ouvert trop lourd pour une session. `en_cours/` et `termines/` côte à côte ; un plan terminé ne part jamais aux archives |
| `methode/prompts/`                           | les **prompts de session** : `reprise.md` (dépiler, le cas courant), `audit.md` (regard neuf sur l'ensemble), `cloture.md` |
| `outils/`                                    | les **vérificateurs** : alignement des tableaux, cohérence interne du modèle                        |
| `archives/`                                  | les **états anciens** conservés sciemment. Aucun ne fait autorité, voir son README                  |

`modele/modele_donnees.md` est la source de vérité de la base ; l'API s'en
déduit. Les relations inverses absentes des tableaux y réapparaissent comme
endpoints de navigation (ADR-028), et leur formalisation propre est un chantier
ouvert (T4 dans `dev/points_ouverts.md`).


## Par où commencer

Une session traite **un point**, pas le modèle entier. Lire dans cet ordre, et
seulement ce dont le point a besoin :

1. `methode/soul.md`, la posture. Court, et le plus important pour bien démarrer.
2. Ce fichier, pour la carte et les invariants.
3. `dev/points_ouverts.md`, son tableau de *Triage* : c'est lui qui dit quoi
   prendre, donc quoi lire ensuite.
4. Dans `modele/modele_donnees.md`, les **sections transversales** (Cardinalités,
   code, Scopes d'unicité, Conventions de nommage, Patterns transversaux,
   Suppression logique, enum contre Keyword), puis les **entités que le point
   touche**. Le fichier fait 3500 lignes ; les trois vérificateurs rattrapent ce
   qu'une lecture partielle laisserait passer.
5. `modele/decisions.md`, les ADR que le point cite, pour comprendre pourquoi
   avant de rouvrir. Et `dev/points_fermes.md` si la question a l'air déjà vue.
6. `modele/sources.md` quand un standard est en jeu, et vérifier son état en
   ligne plutôt que de le supposer : ils évoluent, les connaissances
   d'entraînement vieillissent.

Pour un regard d'ensemble, et là le modèle se lit en entier :
`methode/prompts/audit.md`.

Pour traiter un point de `dev/points_ouverts.md`, suivre le protocole en quatre
temps de `methode/methode.md`, section *Comment on instruit un point* : le
constat, ce que dit le modèle aujourd'hui, ce que j'en pense, ce que ça
changerait. Rien n'est écrit dans le modèle avant que Louis ait tranché.

Un ADR est un **instantané daté**. Quand il énumère des tables ou des valeurs,
cette liste reflète l'état au moment de la décision. La liste courante fait foi
dans le modèle ; on ne resynchronise pas un ADR a posteriori.


## Invariants à ne pas casser sans ADR

Rappels, pas spécifications. La spec est dans le modèle, le pourquoi dans les
ADR. Ne pas modifier l'un de ces points sans ouvrir une décision.

1. **Deux couches sur une base.** IoT brute (`Datastream`, `Observation`) et
   métier (`TimeSeries`, `ValidatedObservation`, `TransformedTimeSeries`). La
   FOI est absente de la couche IoT (ADR-014, ADR-038).
2. **TimeSeries = contrat analytique.** Changer un paramètre analytique crée une
   nouvelle TimeSeries. Un changement de capteur est une nouvelle ligne
   `TimeSeriesSource`, pas une nouvelle série (ADR-002, ADR-048).
3. **Un seul pattern TPC, cinq déclinaisons** (resource, anchor, agent, series,
   system). Intégrité applicative, pas de FK native (ADR-047, ADR-062).
4. **Cinq entités d'instrumentation** (Sensor, Actuator, Sampler, Platform, Kit),
   reliées à Deployment récursif par le TPC system. Remplace l'ancienne fusion
   System et InstrumentUsage (ADR-062, remplace ADR-037).
5. **Vocabulaires évolutifs via quadriptyque Keyword**, jamais via enum SQL.
   L'enum SQL est réservé aux discriminants qui satisfont les trois conditions
   de la grille (ADR-030, ADR-058) : le code branche sur la valeur, l'ensemble
   est fermé, ajouter une valeur est un acte de développement.
6. **Suppression logique universelle** : `archivedAt`, partout, sans exception.
   `validFrom`/`validTo` disent le temps du monde, `status` dit l'état métier,
   ni l'un ni l'autre n'est le cycle de vie de la ligne. Jamais de delete
   physique sur une entité référencée (ADR-043, ADR-066 amendé).
7. **Bornes temporelles des flux calculées**, pas stockées (ADR-050).
8. **UUID = identité pérenne**, cible de tout lien ou citation. `code` = confort
   modifiable, jamais cité ni partagé (ADR-009, ADR-027).
9. **Traçabilité par Batch**, cohérente sur toute la chaîne et étendue à la
   chimie (`AnalysisBatch`). Un acte de production est un Batch, pas un champ.
10. **Incertitude modélisée par un générateur** (`TransferFunctionParameter` plus
   covariance), jamais par des tirages stockés (ADR-056, ADR-057).
11. **BDOH n'archive pas.** Les snapshots figés citables vivent sur l'entrepôt
   externe (Dataverse, RDG). `Dataset` est un reçu d'export, pas un conteneur de
   données (ADR-055). La TTS est vivante ; le fork curé et le Dataset couvrent
   les besoins de citation sans versionnement automatique (ADR-054).


## Avant de clore une passe

```bash
python3 outils/mdtable.py        check <fichiers.md>   # alignement des tableaux
python3 outils/verifie_modele.py                       # cohérence interne du modèle
python3 outils/verifie_integrite.py                    # pertes de volume anormales
git diff --numstat                                     # à lire avant de committer
```

Les deux premiers doivent sortir zéro. Le troisième ne juge pas : il force un
regard sur ce que les deux autres ne peuvent pas voir, parce qu'un fichier
tronqué reste cohérent. Le détail de ce qu'ils vérifient, et la règle de
mise en forme qu'ils appliquent, sont dans `methode/methode.md`.
