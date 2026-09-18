---
titre: Dépiler l'audit de juillet 2026
ouvert: 2026-09-18
clos: 2026-09-18
statut: clos
---

# Ce que ce fichier est

Le plan de travail courant. Il donne l'ordre des passes et pourquoi cet ordre,
rien de plus : les constats vivent dans `modele/chantier.md`. Sa forme et son
cycle de vie sont dans `methode/methode.md`, section *Le plan de travail*.


# Le problème que ce plan traite

Un audit du modèle v12, produit en juillet 2026, porte vingt constats. Le plan
du 14 août les a versés dans `modele/chantier.md` sans les lire : c'était du
rangement, pas de l'instruction. Le chantier possède donc une boîte de réception
de vingt items, et son tableau de triage est incomplet tant qu'elle est là.

Ce plan la vide. Il se termine quand la section a disparu.


# Ce qui est acté

| Sujet              | Décision                                                                                                                      |
|--------------------|-------------------------------------------------------------------------------------------------------------------------------|
| Périmètre          | les vingt constats, jusqu'à disparition de la section. Ni M9 ni T3 ici                                                        |
| Ordre              | ce qui se tranche par lecture d'abord, puis le bon marché, puis la racine, puis ses conséquences                              |
| Texte des constats | celui de l'audit, mot pour mot. Un constat mal rédigé est un fait à signaler, pas à corriger en passant                       |
| Reclassement       | un constat qui se révèle documentaire change de lettre et devient un `D`, avec sa ligne de journal                            |
| Récidive           | une divergence que le modèle peut vérifier sur lui-même devient un contrôle de `verifie_modele.py`, pas une correction ponctuelle |


# Ordre des passes, et pourquoi cet ordre

**Le vérifiable avant l'arbitrable.** La passe 1 ne demande aucune décision :
elle sort du fil ce qui n'aurait jamais dû y rester.

**La racine avant ses feuilles.** S6 est la cause annoncée de C8, C9 et C15 :
l'audit l'écrit lui-même. Les instruire avant lui reviendrait à trancher trois
fois à la main ce qu'un ADR tranche d'un coup, puis à rouvrir les mêmes tables.
S6 passe donc avant eux (réflexe 3 de `methode/SOUL.md`). Sa clause de sortie
reste : s'il ouvre une question plus large, il quitte ce plan et prend le sien.

**Le bon marché avant la racine.** Les sept constats indépendants et le couple
C7 / M11 ne dépendent de rien et coûtent peu. Ils passent avant S6 pour que la
boîte soit aux trois quarts vide avant d'aborder le seul sujet qui peut déborder.
M11 est prioritaire dans ce lot : il ferme D5, dernière divergence ouverte du
plan d'août.

**L'outil avant la vigilance.** Quand une divergence est une auto-citation que le
modèle peut vérifier (index contre tableaux, domaine contre *Utilisé par*), on
écrit le contrôle plutôt que la correction. Sinon elle revient.

**Un constat instruit quitte la section.** Il rejoint sa lettre s'il reste
ouvert, ou les *Constats soldés* avec la raison écrite. Rien n'est écrit dans le
modèle avant que Louis ait tranché.

**Critère de fin commun à toutes les passes**, un compteur qui ne descend que :

```bash
sed -n '/^# Constats versés depuis/,/^# Constats soldés/p' modele/chantier.md | grep -c '^## '
```


# Passes

## Passe 1. Les cinq qui se tranchent par lecture (faite)

Aucune décision de fond. Trois recoupements avec la passe d'août et deux notes
de renvoi dont l'identifiant collisionne avec un constat existant.

- [x] C13, contre D8 : soldé, les trois colonnes ont disparu pour deux raisons
- [x] C14, contre D5 : réduit, et fait naître D13
- [x] C17 : vivant et plus large qu'écrit, reclassé en D14
- [x] note `M4` : versée dans M9, supprimée
- [x] note `V1`/`V2` : versée dans V1 et V2, supprimée
- [x] l'*Ordre suggéré* du triage, périmé, réécrit

**Fin** : compteur à 15.

## Passe 2. Les sept indépendants

Protocole en quatre temps pour chacun. Aucun ne dépend de S6.

| ID  | Constat                                                               | Sévérité |
|-----|-----------------------------------------------------------------------|----------|
| C10 | Scope d'unicité de `Deployment.code` incompatible avec son ancrage    | moyenne  |
| C11 | ADR-013 et ADR-023 sans trace dans le modèle ni statut « remplacée »  | moyenne  |
| C12 | `Memory.mediaUrl` en 0..* dans un tableau de colonnes                 | faible   |
| C16 | Notes « code unique par Station » contre scope « unique par ancre »   | faible   |
| C18 | Obligation de l'agent variable selon les batchs, sans règle           | faible   |
| M12 | `Person.email` obligatoire : intenable pour les personnes historiques | faible   |
| M14 | `transferfunctionset_function` supprimable, mais porteuse d'histoire  | faible   |

- [ ] C10
- [ ] C11
- [ ] C12
- [ ] C16
- [ ] C18
- [ ] M12
- [ ] M14

Notes de dépendance : C10 et C16 parlent tous deux des scopes d'unicité, à
instruire ensemble. C18 touche la famille Batch comme C15, mais sur l'agent, pas
sur `status` : il ne dépend pas de S6. M14 relève de S4 (historique des valeurs),
pas de S6. C10 recoupe C19, déjà ouvert.

**Fin** : compteur à 8, et `verifie_modele.py` sort toujours zéro.

## Passe 3. C7, puis M11 qui ferme D5

- [ ] C7. `Person.orcid` en colonne : double vérité avec `Identifier`. La note
      d'`Identifier` donne « l'ORCID d'une Person » comme exemple canonique, et
      `Person` est dans son domaine. La doctrine est appliquée sur `Algorithm`,
      évitée sur `Bundle` et `Dataset` : l'exception n'a aucune raison écrite
- [ ] M11. `person_organization` sans temporalité. Le trancher ferme D5, et donne
      à la table le tableau de colonnes qui lui manque

**Fin** : compteur à 6, D5 close, la section `D` ne contient plus que D13 et D14.

## Passe 4. S6, la seule sévérité élevée

- [ ] S6. État métier et cycle de vie de l'enregistrement : deux axes confondus
      dans `status`. Une session dédiée. S'il ouvre une question plus large, il
      sort du fil et prend son propre plan, avec la question écrite noir sur blanc

**Fin** : S6 est tranché et gravé dans un ADR, ou sorti avec sa question écrite.

## Passe 5. Les trois conséquences de S6, et leur contrôle

À instruire après S6, dont ils sont des cas d'application.

- [ ] C8. Index de suppression logique divergent des tableaux (`Site`, `Bundle`)
- [ ] C9. `Deployment` cumule `status` et `validFrom`/`validTo`
- [ ] C15. Vocabulaire `status` hétérogène dans la famille Batch
- [ ] contrôle 6 de `verifie_modele.py` : les trois listes de la section
      *Suppression logique* contre les colonnes réelles des tableaux
- [ ] contrôle 7 : le domaine `resourceType` de chaque table TPC contre son
      champ *Utilisé par* (solde D14 et empêche sa récidive)

**Fin** : compteur à 1, et les deux contrôles neufs sortent zéro.

## Passe 6. M10 et M13

- [ ] M10. `ControlObservation` : ni corrigeable ni supprimable
- [ ] M13. Acyclicité et ancrage racine : invariants des récursifs, à verser au
      registre INV de S3

**Fin** : compteur à 0.

## Passe 7. Ménage et clôture

- [ ] le tableau de triage reflète le nouvel état, la ligne `audit` disparaît
- [ ] la section *Constats versés depuis l'audit de juillet 2026* est supprimée
- [ ] `mis_a_jour:` du chantier à la date de clôture, journal complété
- [ ] `mdtable.py check`, `verifie_modele.py` : zéro. `verifie_integrite.py` et
      `git diff --numstat` lus
- [ ] `clos:` renseigné, `statut: clos`, section *Bilan* écrite
- [ ] `git mv plan.md archives/plans/2026-09-18_depiler-audit-juillet.md`

**Fin** : le plan est archivé, et le suivant peut s'ouvrir sur M9 sans rien traîner.


# Bilan

Passe 1 faite : cinq constats sortis de la boîte de réception sans arbitrage
(C13, C14, C17 reclassé en D14, et les deux notes de renvoi `M4` et `V1`/`V2`).

Le plan est clos là, et le mécanisme du plan avec lui pour ce genre de travail.
La justification d'un ordre de passes coûtait plus que l'ordre ne rapportait sur
une file d'attente dont les items sont indépendants. La suite se dépile
directement depuis `modele/chantier.md`, un constat à la fois, dans l'ordre
qu'on veut. Voir `methode/methode.md`, section *Le fil de travail*.
