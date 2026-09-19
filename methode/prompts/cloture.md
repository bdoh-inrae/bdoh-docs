# Prompt de clôture

À la fin d'une session, avant de fermer la conversation. Le but est qu'un autre
Claude puisse reprendre sans rien deviner, et que rien de ce qu'on a dit ne soit
perdu.

---

On s'arrête là. Avant de fermer :

- lance les trois vérificateurs, et lis `git diff --numstat` ;
- vérifie que le tableau de *Triage* de `dev/points_ouverts.md` est vrai : tout
  ce qui est ouvert y figure, **y compris ce qu'on a ouvert en discutant
  aujourd'hui** ;
- vérifie que chaque point tranché est bien parti dans `dev/points_fermes.md`
  avec sa raison écrite, et que chaque modification du modèle cite ce qui
  l'autorise ;
- une ligne de journal **seulement** si un événement a touché le fichier de
  points lui-même : renumérotation, changement de lettre, déménagement. Pas pour
  une fermeture, elle porte déjà sa date et sa raison ;
- commite ce qui ne l'est pas.

Puis dis-moi, en quelques lignes : ce qu'on a tranché, ce qui reste, et ce que tu
prendrais au prochain coup.

Si un rangement de fichiers te semble s'imposer, ne le fais pas maintenant :
ouvre-lui un point. La fin de session est le mauvais moment pour toucher à la
structure, on est tous les deux pressés d'en finir.
