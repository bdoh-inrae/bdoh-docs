---
titre: Dépiler l'audit de juillet 2026
ouvert: 2026-09-18
clos:
statut: ouvert
---

# Ce que ce fichier est

Le plan de travail courant. Un seul à la fois, toujours nommé `plan.md`, toujours
à la racine. Il donne l'ordre dans lequel on traite les choses, et pourquoi cet
ordre. Il ne possède aucune vérité de fond : les constats vivent dans
`modele/chantier.md`, ici il n'y a que la séquence.

Sa forme et son cycle de vie (en-tête, structure interne, clôture en trois
gestes, archivage daté dans `archives/plans/`) sont décrits dans
`methode/methode.md`, section *Le plan de travail*.


# Le problème que ce plan traite

En juillet 2026, un audit du modèle v12 a été produit sur claude.ai, dans
`archives/audit_modele_v12.md`. Il n'a jamais été relu. Il porte vingt constats,
déjà triés par sévérité et effort, et dit lui-même que chacun est destiné à être
versé dans le chantier.

Le plan du 14 août 2026 a fait ce versement (sa tâche T1), mais **c'était du
rangement, pas de l'instruction** : les vingt constats sont dans
`modele/chantier.md`, section *Constats versés depuis l'audit de juillet 2026*,
texte d'origine intact, sans tri ni jugement. L'archive a été supprimée, son
texte reste lisible dans l'historique git (`git show
1be1904^:archives/audit_modele_v12.md`).

Conséquence : le chantier possède une boîte de réception de vingt items jamais
ouverte, et son tableau de triage est donc incomplet. Tant qu'elle n'est pas
dépilée, on ne sait pas ce qu'on a.

Ce plan la dépile. Il se termine quand la section a disparu.


# Ce qui est acté

Décisions prises dans l'échange du 18 septembre 2026, à ne pas rouvrir sans
raison neuve.

| Sujet              | Décision                                                                                                |
|--------------------|---------------------------------------------------------------------------------------------------------|
| Périmètre          | les vingt constats de l'audit, jusqu'à disparition de la section. Ni M9 ni T3 dans ce plan              |
| Ordre              | vérifiable avant arbitrable : ce qui se tranche par lecture passe avant ce qui demande une décision     |
| Sort de S6         | lu et qualifié ici ; s'il ouvre une question plus large, il sort du fil et ouvre son propre plan        |
| M9                 | attend la fin de ce plan. L'audit peut contenir des éléments qui le concernent, les lire d'abord        |
| Texte des constats | celui de l'audit, mot pour mot. Un constat mal rédigé est un fait à signaler, pas à corriger en passant |


# Ordre des étapes, et pourquoi cet ordre

**Vérifiable avant arbitrable.** Les étapes 1 et 2 se tranchent par simple
lecture, sans décision de fond : elles sortent du fil ce qui n'aurait jamais dû
y rester. Les étapes 3 à 5 demandent un arbitrage à chaque constat, selon le
protocole en quatre temps de `modele/chantier.md`, section *Comment on instruit
un constat*.

**Le fond en dernier, mais pas par confort.** Les trois constats de fond (C7,
M11, S6) sont en étape 5 parce que ce sont les seuls qui peuvent déborder sur un
autre plan. Les placer en premier risquerait de faire dérailler le dépilage dès
le début et de laisser dix-sept items dans la boîte.

**Un constat instruit quitte la section.** Il rejoint sa lettre dans le chantier
s'il reste ouvert, ou les *Constats soldés* s'il est réglé ou écarté, avec la
raison écrite. Rien n'est écrit dans le modèle avant que Louis ait tranché.


# Étapes

## Étape 1. Recoupements avec la passe d'août

Trois constats de l'audit ressemblent, par leur titre, à des divergences déjà
traitées en août. Le rapprochement a été fait de l'extérieur, sur les titres, et
n'a jamais été vérifié dans le texte. Lecture pure, aucune décision de fond.

- [ ] C13 (colonnes en TitleCase) contre D8, clos. D8 dit déjà « Ce constat est
      C13 de l'audit de juillet » : à confirmer sur le texte, pas sur la note
- [ ] C14 (trois tables de jointure sans tableau de colonnes) contre D5
- [ ] C17 (index *Utilisé par* et *Relations inverses* divergents) contre D7, clos

**Critère de fin** : chacun des trois est soit versé dans les *Constats soldés*
avec le renvoi vers la divergence qui l'a réglé, soit maintenu ouvert avec ce
qu'il dit de plus que la divergence.

## Étape 2. Collision d'identifiants

Deux entrées versées depuis l'audit ne sont pas des constats mais des notes de
renvoi, et leurs identifiants sont déjà pris dans le chantier par des constats
différents. Elles n'ont pas été renumérotées au versement, pour ne pas casser le
lien avec le texte d'origine.

- [ ] `M4` de l'audit contre M4 du chantier (soldé). Voir aussi la ligne
      *M4 et la chaîne labo : voir M9*
- [ ] `V1` de l'audit contre V1 du chantier (ouvert, OGC API Connected Systems)

**Critère de fin** : plus aucun identifiant en double dans `modele/chantier.md`,
et ce que ces deux notes apportaient est soit versé dans le constat homonyme,
soit écarté avec la raison.

## Étape 3. Les constats documentaires

Dix constats de sévérité moyenne ou faible et d'effort faible. Protocole en
quatre temps pour chacun, mais la plupart devraient se révéler être des
divergences documentaires (donc des `D`) ou se solder directement.

| ID  | Constat                                                               | Sévérité |
|-----|-----------------------------------------------------------------------|----------|
| C8  | Index de suppression logique divergent des tables (`Site`, `Bundle`)  | moyenne  |
| C9  | `Deployment` cumule `status` et `validFrom`/`validTo`                 | moyenne  |
| C10 | Scope d'unicité de `Deployment.code` incompatible avec son ancrage    | moyenne  |
| C11 | ADR-013 et ADR-023 sans trace dans le modèle ni statut « remplacée »  | moyenne  |
| C12 | `Memory.mediaUrl` en cardinalité 0..* dans un tableau de colonnes     | faible   |
| C15 | Vocabulaire `status` hétérogène dans la famille Batch                 | faible   |
| C16 | Notes « code unique par Station » contre scope « unique par ancre »   | faible   |
| C18 | Obligation de l'agent variable selon les batchs, sans règle           | faible   |
| M12 | `Person.email` obligatoire : intenable pour les personnes historiques | faible   |
| M14 | `transferfunctionset_function` supprimable, mais porteuse d'histoire  | faible   |

- [ ] C8
- [ ] C9
- [ ] C10
- [ ] C11
- [ ] C12
- [ ] C15
- [ ] C16
- [ ] C18
- [ ] M12
- [ ] M14

Note : C9, C10 et C18 touchent `Deployment` et la famille Batch, comme C19 déjà
ouvert dans le chantier. S'ils convergent vers la même question, le dire plutôt
que les instruire trois fois.

**Critère de fin** : les dix ont quitté la section, et `python3
outils/verifie_modele.py` sort toujours zéro.

## Étape 4. Les points de modélisation

Deux constats de sévérité moyenne qui demandent un arbitrage sur le modèle,
sans être des questions doctrinales.

- [ ] M10. `ControlObservation` : ni corrigeable ni supprimable
- [ ] M13. Acyclicité et ancrage racine : invariants manquants sur les récursifs

Note : M13 recoupe S3 (inventaire des invariants applicatifs), déjà ouvert. Si
l'invariant manquant doit être écrit quelque part, c'est probablement là.

**Critère de fin** : les deux ont quitté la section, chacun rattaché à un ADR
nouveau ou existant.

## Étape 5. Les trois constats de fond

Les seuls qui touchent la structure et non la documentation. Une session dédiée
chacun, dans cet ordre.

- [ ] C7. `Person.orcid` en colonne : double vérité avec `Identifier`. La même
      erreur a déjà été corrigée sur `Algorithm` (ADR-052 amendé) et évitée sur
      `Bundle` et `Dataset` : l'exception n'a aucune raison écrite
- [ ] M11. `person_organization` sans temporalité. **Débloque D5**, la dernière
      divergence ouverte du plan d'août, qui se referme avec lui et pas avant
- [ ] S6. État métier et cycle de vie de l'enregistrement : deux axes confondus
      dans `status`. Seule sévérité élevée de l'audit, et tension doctrinale.
      S'il ouvre une question plus large, il sort du fil et ouvre son plan

**Critère de fin** : C7 et M11 sont tranchés et gravés, D5 est close. S6 est soit
tranché, soit sorti vers son propre plan avec la question écrite noir sur blanc.

## Étape 6. Ménage du chantier

Ce que le dépilage rend faux dans `modele/chantier.md`, et qui ne se voit qu'une
fois la section vide.

- [ ] le paragraphe *Ordre suggéré* du triage est périmé : il renvoie à T1 et T2,
      clos tous les deux, et dit « les `D*` d'abord » alors qu'il n'en reste
      qu'un, lui-même bloqué
- [ ] le tableau de triage reflète le nouvel état : les constats sortis de la
      boîte y apparaissent avec leur sévérité et leur effort, la ligne `audit`
      disparaît
- [ ] la section *Constats versés depuis l'audit de juillet 2026* est supprimée,
      vide
- [ ] `mis_a_jour:` de l'en-tête passe à la date de clôture
- [ ] le journal en fin de fichier reçoit les lignes de ce plan

**Critère de fin** : un lecteur qui ouvre `modele/chantier.md` et lit le seul
tableau de triage sait ce qui reste à faire, sans exception.

## Étape 7. Clôture

- [ ] `python3 outils/mdtable.py check` sur les fichiers touchés, sortie zéro
- [ ] `python3 outils/verifie_modele.py`, sortie zéro
- [ ] `python3 outils/verifie_integrite.py`, et lecture de `git diff --numstat`
- [ ] renseigner `clos:` et passer `statut:` à `clos`
- [ ] écrire le *Bilan* : ce qui a été fait, ce qui a été abandonné et pourquoi,
      ce qui déborde sur le plan suivant
- [ ] `git mv plan.md archives/plans/2026-09-18_depiler-audit-juillet.md`

**Critère de fin** : le plan est archivé, et le plan suivant peut s'ouvrir sur
M9 sans rien traîner.
