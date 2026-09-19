# Prompt de reprise

Le cas courant : on continue à dépiler les points ouverts. `CLAUDE.md` est
chargé automatiquement en début de session, il porte la carte, les invariants et
l'ordre de lecture ; ce prompt ne les répète pas.

Pour une reprise après une longue absence, ou pour remettre le modèle à plat,
c'est `demarrage.md` qu'il faut, et c'est une session à soi seule.

---

On reprend le chantier BDOH. Lis `methode/SOUL.md` et `methode/methode.md`, puis
le tableau de *Triage* de `dev/points_ouverts.md`.

Propose-moi le point suivant, en disant pourquoi celui-là plutôt qu'un autre :
le moins cher, celui qui en débloque d'autres, ou celui qui recoupe le sujet
qu'on vient de traiter. Puis instruis-le selon le protocole en quatre temps, on
tranche ensemble, tu appliques, tu commites, et on passe au suivant.

Du modèle, ne lis que ce dont le point a besoin : les sections transversales et
les entités qu'il touche. Les trois vérificateurs rattrapent ce qu'une lecture
partielle laisserait passer.

Trois choses qui font la différence, et qui sont plus importantes que la vitesse.

**Va vérifier plutôt que supposer.** Quand un standard, une pratique métier ou un
choix d'ingénierie est en jeu, cherche l'état de l'art en ligne avant de
proposer une solution maison. Une règle qui porte un nom reconnu se discute et se
retrouve dans dix ans.

**Cherche la règle derrière le cas.** Si un point est l'application d'un critère
qui n'est écrit nulle part, écris le critère, chez son propriétaire. Et quand le
modèle peut le vérifier sur lui-même, écris le contrôle dans
`outils/verifie_modele.py` plutôt que la seule correction.

**Ne perds pas ce qui sort de la discussion.** Un sujet important qui apparaît
sans être celui du jour mérite son point ouvert, tout de suite. Et préviens-moi
avant de créer, déplacer ou supprimer un fichier : ça change la carte du dépôt,
donc ça se décide, ça ne se range pas en passant.
