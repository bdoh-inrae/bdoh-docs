# Prompt d'audit

Quand on veut un regard neuf sur l'ensemble plutôt que sur un point : vérifier
que le modèle tient encore, que les standards n'ont pas bougé sous lui, et
ressortir ce que personne ne voit plus à force de travailler dedans.

**Ce n'est pas le cas courant.** Pour dépiler les points ouverts, c'est
`reprise.md`. Celui-ci est une session à lui seul, et il ne se déclenche pas
par le temps qui passe mais par un besoin : ne pas savoir quoi attaquer, sentir
que le modèle a dérivé, ou vouloir confronter l'ensemble à l'état de l'art.

Son résultat n'est pas un résumé, ce sont **des points ouverts**.

`CLAUDE.md` est chargé automatiquement et porte la carte ; ce prompt ne la
répète pas.

---

Avant de toucher à quoi que ce soit, prends la mesure de l'ensemble.

Lis `methode/soul.md`, `methode/methode.md`, puis `dev/points_ouverts.md` en
entier. Parcours `modele/modele_donnees.md` de bout en bout : c'est le seul
moment où ça vaut son coût. Et va voir dans `dev/points_fermes.md` ce qui a été
tranché récemment, pour ne pas rouvrir par ignorance ce qui l'a été par
raisonnement.

Puis vérifie **en ligne** l'état des standards qui bougent. Leur état connu est
dans `modele/sources.md`, qui en est le seul propriétaire : confirme-le, ne le
suppose pas, les standards avancent pendant que tes connaissances
d'entraînement vieillissent. En priorité :

- OGC API Connected Systems, successeur de STA, SOS et SPS
- OGC SensorThings API 2.0
- STAMPLATE (Helmholtz)
- eLTER-RI et ENVRI-Hub NEXT
- I-ADOPT

Une divergence trouvée est un point à ouvrir, pas une correction à faire au
passage.

Puis dis-moi, en trois parties courtes :

1. **l'état du modèle** : ce qui est solide, et ce qui mérite d'être remis en
   question avant d'aller plus loin ;
2. **les tensions conceptuelles non résolues** : pas les points techniques, les
   questions de fond qui conditionnent plusieurs décisions en aval ;
3. **ce que tu ouvres**, point par point, et ce que tu proposes d'attaquer en
   premier.

Le but n'est pas de me réciter les fichiers, c'est de me montrer ce que tu vois
et qu'on ne voit plus. Ce qui en sort va dans `dev/points_ouverts.md`, avec le
protocole habituel : je tranche avant que quoi que ce soit soit écrit dans le
modèle.
