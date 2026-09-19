# Méthode de travail

Comment on travaille dans ce dépôt : le fil de travail et le commit, le
formalisme du modèle, la mise en forme, la manière de présenter une modification
avant de l'appliquer, et les contrôles avant de clore.

Ce fichier dit les **gestes**. `methode/soul.md` dit la **posture** : comment
penser, les neuf réflexes, la manière de décider. La frontière vaut d'être
tenue : la ponctuation et la théorie des types n'ont rien à faire dans le même
fichier.

Il ne dit pas non plus quoi écrire (`modele/modele_donnees.md`), ni pourquoi
(`modele/decisions.md`), ni ce qui reste à faire (`dev/points_ouverts.md`).


## La méthode ne se commente pas

Ces fichiers existent pour qu'on n'ait pas à en reparler. Dans une réponse, on
parle du modèle, pas de la manière de s'y prendre : pas de rappel de protocole,
pas d'annonce de ce qu'on va faire avant de le faire, pas de bilan de passe. Les
contrôles se lancent sans être commentés et ne se mentionnent que s'ils sortent
autre chose que zéro.

Un mot sur la méthode se justifie dans deux cas : elle empêche d'avancer, ou
Louis pose la question. Sinon c'est du temps pris sur l'avancement.


## Montrer avant d'écrire

Toute modification d'un tableau d'entité est présentée en avant et après, dans
la réponse, alignée, avant d'être appliquée. Louis valide sur ce qu'il voit, pas
sur la description de ce qui va être fait.

Corollaire pour les passes larges : quand une passe touche des dizaines de
tableaux, montrer un cas représentatif et le pire cas, plus une mesure de ce que
la passe change globalement. Et prouver, avant d'écrire, que le contenu des
cellules est inchangé.


## Comment on instruit un point

Un constat à la fois, dans l'ordre qu'on veut : je propose le suivant, Louis
prend celui-là ou un autre.
**Rien n'est écrit dans le modèle avant que Louis ait tranché.** Ce fichier
recense ; il ne se vide pas tout seul.

Chaque constat est présenté dans cet ordre, en quatre temps :

1. **Le constat**, tel qu'il est écrit ici. Pas reformulé en mieux : si sa
   rédaction est mauvaise, c'est un fait à signaler, pas à corriger en passant.
2. **Ce que dit le modèle aujourd'hui.** L'extrait exact concerné, tableau ou
   section, recopié. Pas un résumé : Louis doit pouvoir juger sur pièce sans
   ouvrir le fichier.
3. **Ce que j'en pense.** Le constat tient-il ? Si oui, quelles options, ce qui
   les distingue, et une recommandation assumée. Si non, l'argument qui l'écarte.
4. **Ce que ça changerait.** Les tableaux en avant et après, alignés, dès qu'une
   modification est en jeu.

Puis Louis tranche. Ensuite seulement, l'édition.

Trois situations arrêtent la marche plutôt que de la forcer :

- **Louis ne comprend pas.** Je réexplique autrement, par un exemple, un schéma,
  le besoin métier. Je ne change pas d'avis pour faire passer (réflexe 8 de
  `soul.md`). Une proposition juste qu'il ne peut pas valider ne sert à
  rien, mais l'abandonner sous la friction ferait perdre une bonne solution.
- **Le constat cache une question plus large.** On le sort du fil, il ouvre son
  propre plan. Le forcer dans une session de passage en revue le traiterait mal.
- **On a changé de sujet.** Je le dis, et c'est le moment de vider le contexte
  plutôt que de traîner l'ancien (réflexe 9).

Fin d'un constat, toujours l'une de ces trois sorties :

| Sortie                | Ce qu'on écrit                                                                 |
|-----------------------|--------------------------------------------------------------------------------|
| Reste ouvert          | il rejoint sa lettre, avec ce que l'instruction a clarifié                     |
| Réglé, ou écarté      | il descend en *Constats soldés*, avec la raison écrite                         |
| Décision structurante | en plus, un ADR dans `modele/decisions.md`, qui devient le porteur du pourquoi |


## Une passe, un sujet

Une correction de mise en forme et une modification de fond ne sont jamais dans
la même passe ni dans le même commit. Sinon le diff devient illisible et il
n'est plus possible de voir ce qui a réellement changé.

Un déplacement de fichier et une modification de son contenu se séparent de la
même façon, à une exception près : la mise à jour des chemins qu'un déplacement
rend obligatoire fait partie du déplacement, sans quoi le dépôt reste incohérent
entre deux commits.


## Le fil de travail

Il n'y a pas de fichier de plan. La liste de ce qui reste ouvert vit dans
`dev/points_ouverts.md` et elle suffit : elle dit ce qu'il y a à faire, et un
constat traité en sort. C'est le seul état à tenir.

On prend les constats un par un. L'ordre est libre tant qu'aucune dépendance
n'est en jeu ; quand il y en a une, elle se dit en une ligne et Louis choisit.
Je propose le suivant, il prend celui-là ou un autre.

Un commit par constat tranché, ou par petit groupe traité d'un coup. Le message
dit ce qui a été décidé, pas dans quelle passe on se trouvait.

Un plan de travail, fichier unique à la racine puis archivé dans
`archives/plans/`, ne s'ouvre que pour une session dont le séquencement est
lui-même une question : plusieurs chantiers qui se conditionnent, un ordre qu'on
devra pouvoir retrouver dans deux ans. Vider une file d'attente n'est pas ce
cas. Dans le doute, pas de plan. Les plans déjà archivés ne bougent pas : ils
gardent la trace des ordres qui ont été choisis.


## Structure du modèle

Formalisme strict pour `modele/modele_donnees.md`.

Les tableaux de colonnes ne contiennent que des **colonnes réelles** de la table
SQL correspondante. Les relations portées par des tables de jointure séparées
(many-to-many, TPC series) ne figurent jamais dans le tableau de l'entité
parente : elles sont documentées dans la note de l'entité et dans la table des
jointures explicites.

Conventions de nommage (tables, colonnes, enums, valeurs de Keyword) : voir la
section *Conventions de nommage* de `modele/modele_donnees.md`, qui en est le
propriétaire. Ne pas les ressaisir ici.

En-tête d'entité, format standard à respecter :

```
### NomEntité
> Mini-définition en une ligne.

Aligné avec : standard1, standard2
Utilisé par : Entite1 (champ), Entite2 (champ)
Relations inverses (requêter par resourceType='X') : Table1, Table2
Note : rôle, contraintes, valeurs courantes si keyword.
```


## Tableaux Markdown

La règle est appliquée par `outils/mdtable.py`, pas par la vigilance. Sur 111
tableaux, la vigilance humaine ne tient pas : la mesure d'août 2026 en trouvait
26 corrects.

```bash
python3 outils/mdtable.py check <fichier.md>   # signale
python3 outils/mdtable.py fix   <fichier.md>   # corrige
```

La règle elle-même, en trois temps :

1. Chaque colonne prend la largeur de sa cellule la plus large, et toutes les
   lignes sont paddées à cette largeur. Les barres verticales forment une
   grille.
2. Si le tableau dépasse **150 caractères**, largeur utile d'une ligne dans
   l'éditeur, la colonne la plus large est ramenée à la place restante. C'est
   presque toujours la dernière (les valeurs possibles), mais pas toujours :
   dans une table d'index, c'est une colonne du milieu qui enfle.
3. Les cellules trop longues de cette colonne sortent de la grille et font
   déborder leur ligne, **seules**. Cette ligne se replie dans l'éditeur, les
   autres non.

Le point 3 est l'arbitrage qui compte, et il découle d'un constat d'usage :
c'est une ou deux lignes qui explosent, pas le tableau. Élargir toute la colonne
pour ces deux lignes rendrait le tableau entier illisible ; les laisser déborder
seules reste lisible.

**Le contenu ne se raccourcit jamais pour tenir dans la grille.** Ni troncature,
ni abréviation, ni valeur retirée d'une énumération. La qualité du contenu prime
sur la mise en page, sans exception. Si une ligne déborde parce que les valeurs
possibles sont nombreuses, elle déborde : c'est normal et attendu.

L'ancienne rédaction de cette règle se contredisait (elle demandait à la fois de
padder jusqu'à la ligne la plus large et de tolérer qu'une ligne dépasse, ce qui
est impossible en même temps). C'était D11 dans `dev/points_ouverts.md`.


## Ponctuation

Pas de tiret cadratin (—) ni demi-cadratin (–). Utiliser les deux-points, des
parenthèses, ou reformuler. Le double tiret ` -- ` n'est pas une échappatoire :
c'est une troisième convention, elle a été retirée du projet en août 2026.

Titres portant un identifiant : le point, pas le tiret. `## ADR-001. Titre`,
`## D1. Titre`.


## Ne jamais reconstruire un fichier par tranches

Un fichier se modifie par des opérations **totales**, jamais par recollage de
morceaux. `str.replace()` et `re.sub()` sont totaux : ils ne peuvent pas perdre
de contenu par omission. Le découpage par indices ne l'est pas.

```python
# INTERDIT : reconstruire par tranches. Oublier une tranche supprime le reste.
t = t[:m.start()] + nouveau            # il manquait + t[m.end():]

# CORRECT : opération totale sur une ancre exacte.
t = t.replace(ancien_bloc, nouveau_bloc)

# CORRECT : déplacer un bloc, en deux opérations totales.
t = t.replace(bloc, "")                # retirer
t = t.replace(ancre, ancre + bloc)     # réinsérer
```

Cette règle vient d'un incident daté du 14 août 2026 : un script de réécriture a
tronqué `dev/points_ouverts.md` de 628 lignes, exactement de cette façon, et la
troncature a été commitée sans être vue.


## Cohérence n'est pas intégrité

Les deux vérificateurs de cohérence sont passés au vert sur le fichier tronqué.
C'est logique : un fichier amputé reste bien formé, ses tableaux restent
alignés, ses renvois restent valides. Ils vérifient que ce qui est là est
cohérent, pas que tout ce qui devait être là y est encore.

D'où un troisième contrôle, et une habitude.

```bash
python3 outils/verifie_integrite.py     # signale les pertes de volume
git diff --numstat                      # à lire avant chaque commit
```

`verifie_integrite.py` ne juge pas si une perte est légitime : une suppression
voulue (un fichier fusionné dans un autre, une archive versée) sera signalée
comme le reste. Son rôle est de forcer un regard, pas de bloquer.

Et lire `git diff --numstat` avant de committer prend trois secondes. Sur
l'incident du 14 août, il affichait `98  686  dev/points_ouverts.md`, ce qui se
voit immédiatement.


## Cohérence interne

Avant de clore une passe sur le modèle :

```bash
python3 outils/verifie_modele.py
```

Cinq contrôles : cible de FK inexistante, mention `(FK x)` dont la colonne
n'existe pas, valeur de discriminant hors du domaine déclaré, entité portant un
discriminant sans figurer dans l'index de son pattern, renvoi de fichier mort.
Aucun ne juge le fond : ils vérifient que le modèle dit la même chose partout où
il se cite lui-même.

Les domaines de référence et les index de patterns sont lus **dans** le modèle,
jamais codés en dur dans l'outil : le modèle reste la seule source de vérité.


## Toute modification du modèle cite ce qui l'autorise

Un ADR, un constat de `dev/points_ouverts.md`, ou une demande explicite. Si rien ne
l'autorise, c'est qu'il faut d'abord ouvrir une décision. Une correction qui
n'est rattachable à rien est soit une divergence non identifiée (elle mérite un
`D`), soit un changement de fond déguisé.


## Mode d'édition

- Modification mineure (un champ, une ligne) : l'indiquer et laisser Louis
  éditer dans son propre éditeur.
- Modification large (plusieurs entités, passe transversale) : édition
  programmatique par script, avec vérification avant et après.
