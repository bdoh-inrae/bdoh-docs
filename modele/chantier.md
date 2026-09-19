---
titre: Chantier BDOH
sous-titre: Ce qui reste ouvert, à trancher ou à corriger
mis_a_jour: 2026-09-18
---

# Comment lire ce fichier

Ce fichier possède **tout ce qui reste à faire** sur le modèle et sur l'espace
de travail. Il n'y a qu'un seul endroit à consulter pour savoir où on en est.

Il ne possède aucune vérité de structure (elle vit dans
`modele/modele_donnees.md`), aucun pourquoi déjà décidé (dans
`modele/decisions.md`), aucun état de standard (dans `modele/sources.md`).
`CLAUDE.md` est le routeur qui renvoie ici.

Chaque constat porte un identifiant stable, dont la lettre dit sa nature et
comment il se résout :

| Lettre | Nature                                      | Se résout par                      |
|--------|---------------------------------------------|------------------------------------|
| `C`    | constat concret et vérifiable sur le modèle | décision de fond, puis ADR         |
| `M`    | point de modélisation à clarifier           | décision de fond, puis ADR         |
| `S`    | risque structurel, coût assumé à nommer     | décision de fond, puis ADR         |
| `D`    | divergence documentaire                     | édition, sans décision de fond     |
| `V`    | veille standards                            | mise à jour de `modele/sources.md` |
| `T`    | travaux d'exécution                         | exécution                          |

La frontière qui compte est entre `D` et le reste. Un `D` est un endroit où le
modèle **dit déjà** ce qu'il veut dire, mais le dit mal, deux fois, ou plus du
tout : il se corrige sans rien décider. Tout le reste demande un arbitrage.
Un constat qui, en l'instruisant, change de nature change de lettre, avec une
ligne dans le journal pour dire pourquoi.

Les renvois au modèle se font par nom d'entité ou de section, jamais par numéro
de ligne : les numéros bougent, les noms non.

Convention de rédaction héritée du projet : pas de tiret cadratin ni
demi-cadratin. Deux-points, parenthèses, reformulation.

**Note de solde.** Les constats résolus ne sont pas supprimés : ils partent dans
`modele/constats_soldes.md`, avec leur texte de résolution intégral. Ils sont hors du fil de lecture mais restent citables, et surtout ils
évitent qu'une question tranchée soit rouverte par oubli. Même principe que la
section *Décisions remplacées* de `modele/decisions.md`.


# Comment on instruit un constat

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
  `methode/SOUL.md`). Une proposition juste qu'il ne peut pas valider ne sert à
  rien, mais l'abandonner sous la friction ferait perdre une bonne solution.
- **Le constat cache une question plus large.** On le sort du fil, il ouvre son
  propre plan. Le forcer dans une session de passage en revue le traiterait mal.
- **On a changé de sujet.** Je le dis, et c'est le moment de vider le contexte
  plutôt que de traîner l'ancien (réflexe 9).

Fin d'un constat, toujours l'une de ces trois sorties :

| Sortie                | Ce qu'on écrit                                                                 |
|-----------------------|--------------------------------------------------------------------------------|
| Reste ouvert          | il rejoint sa lettre, avec ce que l'instruction a clarifié                     |
| Réglé, ou écarté      | il part dans `modele/constats_soldes.md`, avec la raison écrite                |
| Décision structurante | en plus, un ADR dans `modele/decisions.md`, qui devient le porteur du pourquoi |


# Triage

Sévérité : `élevée` (à traiter avant gel du schéma, ou risque de publication
fausse), `moyenne` (le modèle se contredit ou un cas réel n'est pas couvert),
`faible` (cosmétique ou confort). Effort : `faible` (édition ponctuelle),
`moyen` (refonte locale ou décision de fond), `élevé` (changement structurel ou
passe complète).

| ID    | Constat                                                                   | Sévérité | Effort |
|-------|---------------------------------------------------------------------------|----------|--------|
| C19   | Passage obligatoire par `Deployment` : jamais décidé, diverge de CS API   | moyenne  | moyen  |
| C20   | Convention de nommage : bonne pour l'API, pas celle de PostgreSQL         | moyenne  | faible |
| C21   | Qui porte un `code` et pourquoi : passe de vérification                   | faible   | moyen  |
| M15   | Un `Deployment` ne peut être rattaché à aucun projet ni campagne          | faible   | faible |
| M9    | Données d'expérience de terrain : valeur issue d'un fit sur série courte  | élevée   | moyen  |
| T3    | La documentation publique décrit un modèle disparu                        | élevée   | élevé  |
| S3    | Invariants applicatifs cumulés : inventaire à tenir                       | moyenne  | moyen  |
| S4    | Historique des valeurs : propriété à écrire, pas à corriger               | moyenne  | faible |
| S2    | Ancrage et lien au matériel : à confirmer soldé, ses cinq parties le sont | faible   | faible |
| V1    | OGC API Connected Systems comme cible v2                                  | veille   | -      |
| V2    | Alignement STAMPLATE et écosystème européen                               | veille   | -      |
| T4    | Modèle d'endpoints API à construire par-dessus le modèle de données       | -        | élevé  |
| T5    | Dépôt de scripts BDOH                                                     | -        | moyen  |
| T6    | Ingestion : format CSV et pipeline de validation                          | -        | élevé  |
| D13   | Deux listes de jointures qui divergent (point 2 débloqué par M14)         | faible   | faible |
| D14   | Les domaines `resourceType` divergent des index *Utilisé par*             | faible   | moyen  |
| audit | Trois constats de l'audit de juillet, pas encore instruits                | -        | -      |

Ce tableau ne sera complet qu'une fois vide la boîte de réception de l'audit de
juillet, plus bas : tant que ses constats ne sont pas instruits, on ignore leur
nature et leur sévérité. C'est donc là qu'on prend le travail en priorité. Une
fois la boîte vide, restent `M9` (seul sujet de fond, session dédiée), `C19`,
`C20`, puis `T3`.


# Forces, état de référence à ne pas casser par mégarde

- Séparation couche IoT (`Datastream`, `Observation`) et couche métier
  (`TimeSeries`, `ValidatedObservation`, `TransformedTimeSeries`), cousue par
  `TimeSeriesSource`.
- `TimeSeries` comme contrat analytique stable.
- Traçabilité par Batch (PROV-O) cohérente, désormais étendue à la chimie
  (`AnalysisBatch`).
- Séparation UUID (identité) et `code` (confort).
- Règle enum SQL contre Keyword fondée sur un critère de fond (ADR-058).
- Bornes temporelles calculées plutôt que stockées.
- Incertitude modélisée par un générateur (TransferFunctionParameter +
  covariance) plutôt que par des tirages stockés (ADR-056, ADR-057).
- Dataset comme reçu d'export, BDOH n'archive pas (ADR-055).

# C. Constats concrets

## C19. Le passage obligatoire par `Deployment` n'a jamais été décidé, et diverge de CS API

Dans BDOH, tout lien depuis une donnée vers du matériel passe par un
`Deployment` : `Datastream.deployment` est obligatoire, `ControlObservation` et
`AnalysisBatch` suivent le même chemin. Un objet d'instrumentation n'est jamais
référencé nu.

C'est une régularité réelle du modèle, mais elle n'est écrite dans aucun ADR.
Elle est apparue par accumulation, décision locale après décision locale
(ADR-037 puis ADR-062), sans que la règle générale soit énoncée ni son coût pesé.

Vérification faite le 14 août 2026 sur la spécification : **ce n'est pas ce que
fait OGC API Connected Systems**, contrairement à ce qu'on pourrait croire du
fait que la récursivité de `Deployment` en vient. Dans CS API, `System` est une
ressource de plein droit avec son propre endpoint, la hiérarchie normative est
System vers DataStream vers Observation, et `Deployment` n'est qu'un contexte
spatio-temporel optionnel.

| Question                     | CS API 1.0           | BDOH                                      |
|------------------------------|----------------------|-------------------------------------------|
| Le flux est rattaché à       | `System`             | `Deployment`                              |
| Le déploiement est           | optionnel, contexte  | obligatoire sur `Datastream`              |
| Un objet est adressable seul | oui, endpoint propre | oui comme entité, non comme cible de flux |

Ce que BDOH y gagne : un flux sait toujours où et quand il a été produit, sans
remontée de chaîne, ce qui est cohérent avec ADR-063 sur l'ancre comme propriété
d'identité. Ce que ça coûte : la question « quels flux ce capteur a-t-il
produits » demande de passer par les déploiements, et un export CS API devra
reconstituer le lien direct flux vers System.

**À instruire** : le choix est probablement bon, mais il doit être énoncé et
tranché explicitement, avec son coût d'export, plutôt que rester une régularité
implicite. Sujet lié à V1 (CS API comme cible v2).

## C20. La convention de nommage est cohérente, mais ce n'est pas celle de PostgreSQL

Question posée le 14 août 2026 : cette convention est-elle solide, compréhensible
de l'extérieur, conforme aux pratiques de base de données ? Réponse en deux
temps, parce qu'elle n'est pas la même selon la couche.

**Comme modèle conceptuel et comme API, elle est bonne.** `TitleCase` pour les
entités est la convention de la documentation STA, ODM2 et SensorML : un lecteur
venant de ces standards lit `Observatory` et `TimeSeries` sans effort.
`camelCase` pour les attributs est la convention JSON, donc celle de l'API, et
celle qu'emploie STA lui-même (`phenomenonTime`, `unitOfMeasurement`,
`resultTime`). De ce point de vue, la convention est non seulement défendable,
elle est meilleure que `snake_case` pour l'interopérabilité.

**Comme schéma SQL, ce n'est pas la pratique courante, et le coût n'a jamais été
nommé.** La convention PostgreSQL est `snake_case` minuscule partout. La raison
est mécanique, pas esthétique : PostgreSQL replie tout identifiant non protégé en
minuscules.

```sql
CREATE TABLE Observatory (anchorType text);   -- cree "observatory"."anchortype"
SELECT anchorType FROM Observatory;           -- fonctionne, mais lit anchortype
CREATE TABLE "Observatory" ("anchorType" text);  -- respecte la casse
SELECT "anchorType" FROM "Observatory";          -- il faut citer, partout, toujours
```

Conserver la casse impose donc de mettre des guillemets doubles autour de
**chaque** identifiant, dans chaque requête, chaque vue, chaque migration, chaque
script d'administration. Un oubli ne lève pas toujours d'erreur : il peut viser
silencieusement un identifiant replié différent. Les outils (`psql \d`,
`pg_dump`, un client graphique) affichent les noms cités. Les ORM demandent une
correspondance explicite champ par champ.

**Ce que le modèle affirme aujourd'hui**, dans sa section *Nature du fichier* :
« Chaque tableau décrit les colonnes réelles d'une table SQL. » Si le schéma
physique finit en `snake_case`, cette phrase devient fausse.

**Trois issues possibles, aucune tranchée ici.**

| Issue                                              | Ce qu'elle implique                                                                           |
|----------------------------------------------------|-----------------------------------------------------------------------------------------------|
| Garder la casse en base, avec guillemets partout   | cohérence parfaite doc / base / API, au prix d'une discipline de citation permanente et de pièges connus |
| Schéma physique en `snake_case`, mapping par l'ORM | pratique standard, aucun piège SQL ; le modèle devient un modèle **logique** et doit le dire  |
| Statu quo sans décision                            | le plus coûteux : la question se posera au premier `CREATE TABLE`, sans arbitrage écrit       |

La deuxième est la plus courante dans les projets qui rencontrent ce cas, et
elle ne coûte presque rien tant que rien n'est implémenté : il suffit d'écrire
une phrase dans la convention et une règle de dérivation (`anchorType` devient
`anchor_type`). Mais c'est un choix, pas une évidence, et il touche l'affirmation
la plus fondamentale du fichier modèle.

**Point secondaire**, à trancher avec le reste : la distinction `TitleCase` pour
les entités contre `snake_case` pour les jointures sans identité propre est
inhabituelle. Elle porte une vraie information (ces tables ne sont pas des
entités référençables) et c'est un argument valable, mais un lecteur extérieur
n'a aucune raison de la deviner. Elle est documentée, ce qui suffit peut-être.

**Matière neuve au 19 septembre 2026**, à verser au point secondaire. Deux cas
concrets sont apparus en instruisant M11 et M14, et ils ne sont pas traités
pareil :

- `person_organization` est devenue `Affiliation`, entité nommée, parce qu'elle a
  gagné des attributs propres et qu'elle relie deux entités dans le temps. La
  règle de nommage des associations datées demande alors un nom de rôle.
- `transferfunctionset_function` a gagné `archivedAt` et porte déjà
  `validFrom`/`validTo`, donc elle relie elle aussi deux entités dans le temps,
  mais elle a gardé son nom en `snake_case`. Non tranché, faute de nécessité.

Le modèle a donc aujourd'hui deux associations datées nommées différemment sans
critère écrit qui les sépare. Louis demande explicitement (19 septembre 2026) que
la nomenclature soit reprise d'ensemble pour l'uniformiser et l'aligner sur des
bonnes pratiques reconnues, plutôt que cas par cas. C'est le même travail que le
reste de ce constat, à faire en une fois.

**À instruire avant le premier `CREATE TABLE`**, pas avant. Rien n'est implémenté,
donc rien ne presse ; mais l'arbitrage devient coûteux dès la première migration.

## C21. Qui porte un `code`, et pourquoi : passe de vérification

Ouvert le 19 septembre 2026, en instruisant C10. La section *code* liste les
entités qui portent un slug et celles qui n'en portent pas, chacune de ces
dernières avec sa raison écrite. Les porteurs, eux, n'ont jamais été justifiés un
par un : la liste s'est constituée par ajouts successifs.

`Deployment` en est sorti le jour même, et son cas a fait apparaître le critère
qui manquait :

> Un `code` se justifie quand l'objet est **désigné** par les gens, c'est-à-dire
> quand quelqu'un le tape pour le retrouver. Il ne se justifie pas quand l'objet
> est **situé** par ses autres colonnes, auquel cas le slug est une coordonnée
> redondante de plus, et obligatoire il se remplit de "truc-1", "truc-2".

Une passe rapide sur les 23 porteurs, avant le retrait de `Deployment`, donne 21
cas nets, un cas limite et un cas à retirer. Elle vaut ce que vaut une passe
rapide : c'est justement ce qu'il faut refaire proprement.

**À instruire** : reprendre chaque porteur avec le critère ci-dessus, écrire la
justification là où elle manque, et trancher le seul cas limite identifié,
`Datastream`. Un Datastream est dérivable de son Deployment et de sa property,
donc situé au sens du critère ; mais on le navigue vraiment, donc désigné en
pratique. Les deux lectures se défendent, et c'est exactement le genre de cas que
le critère doit savoir trancher pour valoir quelque chose.

Cousin de C20 sans le recouvrir : C20 possède la **façon d'écrire** les noms
(casse, conventions PostgreSQL), C21 possède **qui en a besoin**.


# M. Points de modélisation à clarifier

## M9. Données d'expérience de terrain : une valeur issue d'un fit sur une série courte

**Statut : ouvert, diagnostic posé, forme du chaînon à trancher. Sévérité moyenne
(cas réel non couvert, aujourd'hui traité dans Excel hors traçabilité), effort
moyen (un patron existant à décliner, pas une refonte).**

### Le cas
Certaines grandeurs d'observatoire ne sont ni des mesures de capteur en continu
ni des analyses d'échantillon : elles résultent d'un calcul sur une série courte
de points mesurés pendant une expérience de terrain. Exemple type : la
perméabilité du sol par essai piézométrique (slug test). On perturbe le niveau,
un piézo enregistre la décrue pendant quelques minutes, on ajuste une loi
(exponentielle décroissante) sur ces points, et le paramètre du fit (la
perméabilité) est la valeur qu'on veut dans une série. Chaque expérience produit
UN point ; la série de perméabilité en accumule au fil des campagnes.
Aujourd'hui ce calcul est fait à la main (tableur), sans traçabilité : ni les
points bruts, ni la loi, ni l'expérimentateur ne sont conservés nulle part.

### Le diagnostic : provenance par série contre provenance par point
La distinction structurelle qui tranche, implicite dans le modèle mais jamais
énoncée avant cette réflexion :
- Une **TransformedTimeSeries** a une provenance PAR SÉRIE : le
  TransformationBatch dérive la série entière d'autres séries identifiées. Son
  contrat est « je suis dérivée de ces séries par cette procédure ».
- Une **TimeSeries lab_sample** a une provenance PAR POINT : chaque valeur a sa
  propre chaîne d'actes (Specimen, AnalysisBatch, AnalysisObservation),
  indépendante du point voisin. La série n'est dérivée de rien : elle accumule
  des résultats d'actes distincts.

La perméabilité a une provenance par point (douze expériences par an, chacune
avec son propre mini-flux et son propre fit). C'est donc structurellement une
donnée de type chimie, pas une donnée de transformation.

### Piste écartée : le trou Datastream vers TTS (à ne pas rouvrir)
Une première réflexion avait envisagé d'autoriser un Datastream comme entrée de
transformationbatch_inputseries, pour produire la série de perméabilité comme
une TTS. Écarté après examen : une TTS alimentée point par point par des batchs
successifs pointant chacun vers un Datastream d'entrée différent n'a plus de
contrat de dérivation lisible (l'inventaire de ses sources devient hétérogène et
croissant). Ce serait forcer une provenance par point dans un mécanisme de
provenance par série. Percerait en outre un second pont IoT vers métier à côté
de TimeSeriesSource, pour un gain nul une fois le bon patron identifié.
L'argument « la perméabilité est dérivée, donc TTS » ne tient pas non plus : une
concentration ICP-MS est tout autant le produit d'une chaîne de calcul interne,
et vit en TimeSeries. Le critère TS contre TTS n'est pas brut contre calculé,
c'est : dérivée d'autres séries métier (TTS) contre alimentée par des actes (TS).

### Direction envisagée : décliner le patron chimie
Parallèle terme à terme avec la chaîne d'échantillonnage :

| Chimie                           | Expérience de terrain                    |
|----------------------------------|------------------------------------------|
| SamplingBatch (prélèvement)      | l'acte expérimental (manip piézo)        |
| Specimen (support physique)      | mini-Datastream (points bruts de décrue) |
| AnalysisBatch (mesure, appareil) | le fit (Algorithm, loi d'ajustement)     |
| AnalysisObservation (valeur)     | la valeur de perméabilité                |
| TimeSeries lab_sample            | TimeSeries de perméabilité               |

Éléments déjà en place, aucun changement requis :
- Le mini-Datastream (série courte de plein droit, points bruts conservés :
  sans eux la valeur fittée est invérifiable, contraire à la mission de
  reproductibilité). Ses Observations arrivent par un ObservationBatch qui porte
  déjà l'expérimentateur (agentType=Person) et la date.
- L'Algorithm pour la loi de fit (swhid, reproductibilité, exécutable par un
  runner BDOH ou une app terrain : remplace le tableur artisanal).

Ce qui manque, le chaînon de provenance par point :
1. Un troisième type d'acquisition sur TimeSeries, à côté de sensor_continuous
   et lab_sample (nom candidat : field_experiment), pour la série qui accumule
   les valeurs d'expériences.
2. L'acte qui relie chaque valeur à son expérience : l'équivalent
   d'AnalysisBatch, prenant un Datastream (les points bruts) là où AnalysisBatch
   prend un Specimen, portant l'Algorithm du fit, le deployment de l'instrument,
   l'agent, la date, et produisant la valeur versée dans la série. Deux formes
   possibles, à trancher :
   - un nouvel objet frère (ExperimentBatch), symétrique d'AnalysisBatch,
     cohérent avec « chaque acte est un batch » (ADR-064) ;
   - un élargissement d'AnalysisBatch (entrée Specimen OU Datastream), écarté
     a priori : tord la sémantique de labo d'un objet existant, travers déjà
     rencontré et refusé ailleurs.

### Questions à instruire à la reprise
- La forme du chaînon (ExperimentBatch dédié, forme pressentie) et l'objet
  valeur produit : réutiliser AnalysisObservation ou créer un équivalent ?
  Inventorier ce qu'AnalysisObservation porte (LOD, LOQ, qualityFlag...) et ce
  qui a un sens pour un paramètre fitté (incertitude du fit, R², résidus ?
  parallèle possible avec CalibrationParameter et TransferFunctionParameter,
  qui portent déjà des lois d'incertitude).
- Le mini-Datastream expérimental : Datastream ordinaire (rien à changer) ou
  besoin d'un marqueur (son deployment et sa courte durée suffisent-ils à le
  distinguer d'un flux pérenne ?).
- L'ancrage de la série d'expériences : par point (chaque expérience a son
  lieu) ou par série (une série par station, comme lab_sample) ? Le patron
  chimie suggère par série, avec le lieu fin porté par l'acte.
- Lien avec la calibration : une calibration est aussi un fit sur une série
  courte contre étalon (même motif « points + loi = paramètres »). Une fois
  ExperimentBatch conçu, vérifier si CalibrationBatch devrait stocker ses
  points bruts de la même façon (aujourd'hui il ne garde que les paramètres),
  sans forcer l'unification si les besoins divergent.

## M15. Un `Deployment` ne peut être rattaché à aucun projet ni campagne

Relevé le 19 septembre 2026, en instruisant C10. `Project` est défini comme
« Projet **ou campagne** ayant financé ou porté une ressource », et ses exemples
sont des campagnes (`camp-yzr-2023-metaux`). Mais `HistoricalProject`, la table
qui rattache une ressource à un projet, n'accepte que `Observatory`, `Site`,
`Station`, `TimeSeries`, `TransformedTimeSeries` et `Datastream` dans son
domaine. `Deployment` en est absent.

Conséquence : on ne peut pas écrire « ce déploiement appartient à la campagne
bateau 2024 ». Le seul cadre d'un déploiement est `parentDeployment`, c'est-à-dire
la racine de sa propre hiérarchie. Pour une campagne mobile (bateau, drone,
bouée), c'est probablement suffisant, puisque la racine porte le matériel
principal et la période. Pour une campagne qui déploierait du matériel en
plusieurs endroits sans lien physique entre eux, il n'y a rien.

`SamplingBatch` ne joue pas ce rôle : c'est l'acte de prélèvement qui regroupe
des Specimens, pas un cadre de déploiement.

**À instruire** : le besoin existe-t-il vraiment, et si oui, se traite-t-il en
ajoutant `Deployment` au domaine de `HistoricalProject` (geste minimal, cohérent
avec le reste) ou faut-il autre chose. Ne pas ajouter la valeur au domaine avant
d'avoir un cas réel : le modèle résiste à modéliser ce dont personne n'a besoin.


# S. Risques structurels

Choix de fond, souvent délibérés. Le but est de nommer le coût accepté et de
combler ce qui n'est pas spécifié, pas d'annuler.

## S2. Ancrage et lien au matériel des objets analytiques (lien matériel gravé, ancrage TS/TTS restant)

### A. Ancrage : ACTÉ et gravé
- `Datastream` : anchorType/anchorId dérivés du Deployment courant à la création,
  puis figés, jamais saisis. Le Deployment est la source unique du lieu, le flux
  n'en porte qu'une copie de lecture non éditable. Double vérité levée, lecture
  rapide conservée.
- `Deployment`, `Datastream`, `Specimen` acceptent les trois échelles d'ancrage
  (Observatory | Site | Station). Aucune entité n'a d'ancrage restreint.

### B. Lien au matériel et éclatement de System : ACTÉ et gravé (ADR-062)
Le chantier « lien au matériel » a été tranché et gravé, sous une forme
différente de la proposition initiale (samplerType vers System|Person). Ce qui a
été fait :
- `System` éclaté en cinq entités TPC : Sensor, Actuator, Sampler, Platform, Kit
  (ADR-062, remplace la fusion d'ADR-037). Métadonnées alignées SensorML / SMS /
  PIDINST. `equipment` réabsorbé dans Sampler. `Actuator` ajouté (SOSA) pour la
  préparation de labo. `Kit` (propre à BDOH) pour regrouper du matériel sans
  portage physique, composition portée par la récursivité de Deployment.
- Le lien objet analytique vers matériel pointe vers un `Deployment` (pas vers
  un System nu), uniformément : `Datastream.deployment`, `ControlObservation.deployment`,
  `AnalysisBatch.sensor`, `Specimen.deployment`. Le Deployment porte l'objet, le
  lieu et la période. La proposition initiale d'un `samplerType` polymorphe
  System|Person a été écartée au profit de ce lien vers Deployment : plus simple,
  et cohérent avec ce que Datastream faisait déjà.
- `specimen_deployment` (table de jointure M2M) remplacée par la colonne
  `Specimen.deployment` (un seul Deployment, Kit composite si plusieurs objets).
  La relation un Deployment vers plusieurs Specimens se lit par requête inverse.
- C.1 (note d'ancrage périmée de Specimen) corrigée dans la foulée.

### C. Ancrage de TimeSeries et TransformedTimeSeries (clos, gravé ADR-063)
Tranché et gravé. L'ancre est une propriété d'identité (pas un cache, pas de
champ de mode), fixée à la création : dérivée de l'amont s'il existe, saisie
sinon, et cohérente par construction sur toute la chaîne Datastream vers
TimeSeries vers TimeSeriesSource. Relier des objets d'ancres différentes est
refusé (condition de jonction). Une TimeSeriesSource ne coud que des flux de
la même ancre, une TransformedTimeSeries n'agrège que des entrées de
la même ancre : pas d'agrégation multi-stations (non-besoin BDOH confirmé).
Lecture directe de anchorId, jamais de remontée de chaîne. L'idée d'un champ
`anchorMode` est explicitement abandonnée (après création, un seul régime figé).
Le comportement « sticky » est absorbé par ce cadrage : l'ancre ne change jamais
sauf correction d'erreur. Invariants applicatifs (garde de cohérence à la
jonction, propagation d'une correction) portés dans S3. Voir ADR-063 et la
section Pattern TPC anchor du modèle.

### D. Articulation préparation/mesure au labo (clos, gravé ADR-064)
Tranché et gravé. La chaîne de laboratoire est complète et alignée ODM2 :
SamplingBatch (prélèvement), PreparationBatch (préparation : filtration, broyage,
dilution, produisant un Specimen enfant via l'Actuator ou le Sampler pointé par
son deployment), AnalysisBatch (mesure). Le FK derivedFrom est remplacé par la
jointure specimen_parents rattachée au PreparationBatch (filiation, y compris
composite). CalibrationBatch historise les calibrations. Facility ancre les
instruments de labo. Voir ADR-064.

Reste secondaire, non gravé : l'application effective des corrections de
calibration aux données brutes, qui serait une transformation entre Datastream
et TimeSeries (pas au niveau TransformedTimeSeries). À modéliser si le besoin de
rejouer les corrections dans BDOH se confirme.

### E. Machine / Service / Algorithm (clos, gravé ADR-065)
Tranché et gravé. Trois rôles séparés : Algorithm (code intriqué, reproductibilité),
Service (agent logiciel responsable, documentaire, prov:SoftwareAgent), Machine
(hardware d'exécution, documentaire, jamais agent). agentType devient Person,
Service, Organization ; Machine en sort. Le hardware automatique (préleveur,
capteur) est un outil, pas un agent. Voir ADR-065.

### Ordre de reprise suggéré
1. Ancrage TS/TTS (partie C) : trancher la forme (champ ou règle) et graver.
2. Articulation Actuator au labo (partie D) : question de terrain d'abord.
3. Renommage Machine (partie E) : chantier autonome.

## S3. Invariants applicatifs cumulés : inventaire à tenir
Beaucoup de contraintes vivent uniquement en applicatif plus job périodique :
ancrage flux/Deployment, ancrage Specimen/Deployment, unicité "une seule location
courante", chaîne ControlObservation vers System vers Deployment, exclusion
runner/algorithme, etc. La correction du modèle dépend de la complétude de ces
règles et de l'exécution des jobs. La base seule ne décrit plus un état valide.
**Piste :** tenir un inventaire unique et exhaustif des invariants applicatifs,
avec pour chacun déclencheur, requête de détection, action, fréquence. Ajouter
des tests qui injectent des violations et vérifient leur détection.

Invariants déjà identifiés à porter (liste vivante, non exhaustive) :
- Suppression physique interdite sur toute entité référencée (prevent_physical_delete).
- Intégrité de chaque lien TPC (resourceType/Id, anchorType/Id, agentType/Id,
  seriesType/Id, systemType/Id) : la cible existe et est du bon type.
- Cohérence d'ancre sur la chaîne Datastream vers TimeSeries vers
  TimeSeriesSource (ADR-063) : à l'ajout d'une
  TimeSeriesSource, le Datastream cousu a la même ancre que la TimeSeries ; à la
  création d'une TTS, ses TimeSeries d'entrée partagent une ancre. Jonction
  refusée sinon.
- Propagation d'une correction d'ancre (ADR-063) : une correction d'ancre sur un
  objet amont, acte explicite et rare, doit se répercuter sur les ancres figées
  des objets en aval. Pas de synchronisation permanente : ne se déclenche qu'à la
  correction.
- Ordre d'écriture : un Datastream est créé et ancré avant d'être cousu à une
  TimeSeries via TimeSeriesSource (l'invariant de cohérence lit son ancre figée).
- Sur un Deployment en cascade, seul le Deployment racine porte anchorType/anchorId ;
  les enfants les laissent vides et héritent par remontée de parentDeployment.
- Non-chevauchement des périodes dans un TFSet : à un instant donné, une seule
  TransferFunction s'applique (`transferfunctionset_function`). Relevé en
  instruisant M14, conforme à la règle d'HydroPortail sur les courbes de tarage.
- Acyclicité des cinq FK auto-référentes (voir M13).

## S4. Historique des valeurs : propriété à écrire, pas à corriger
Le recalcul d'une `TransformedTimeSeries` écrase les valeurs dans
`Transformation`. C'est un choix assumé (ADR-054, fork curé manuel, archive sur
Dataverse). L'audit le confirme comme cohérent, mais souligne deux choses non
écrites : la propriété "BDOH conserve l'état courant, pas la trajectoire" n'est
pas formulée noir sur blanc dans le modèle, et le fork curé dépend du curateur
qui pense à forker avant de recalculer une série déjà exportée dans un Dataset.
**Pistes :**
- Écrire explicitement la propriété dans le modèle (note sur `Transformation` ou
  `TransformedTimeSeries`) : état courant seulement, reproductibilité d'un état
  passé via l'archive externe.
- Optionnel, si l'audit interne devient un besoin : marquer comme immuables les
  valeurs déjà exportées dans un `Dataset`, ou déclencher le fork automatiquement
  avant recalcul d'une série référencée par un export.

# D. Divergences documentaires

Des endroits où le modèle, ou un fichier qui le cite, se contredit lui-même.
Aucune ne demande de décision de fond : la bonne réponse est déjà quelque part
dans le projet, elle n'est simplement pas partout.

Les divergences D1 à D8 sont détectées automatiquement par
`outils/verifie_modele.py`. Le critère de clôture de cette section est que
l'outil sorte zéro.

## D13. La liste des jointures exemptées de suppression logique diverge de l'index

Trouvée en instruisant C14, le 18 septembre 2026. Le modèle tient deux listes de
tables de jointure, et elles ne disent pas la même chose.

| Table                             | Index des jointures explicites | Liste des exemptées (*Suppression logique*) |
|-----------------------------------|--------------------------------|---------------------------------------------|
| `person_organization`             | oui                            | oui                                         |
| `transformationbatch_inputseries` | oui                            | oui                                         |
| `bundle_series`                   | oui                            | oui                                         |
| `specimen_parents`                | oui                            | **absente**                                 |
| `transferfunctionset_function`    | oui                            | **absente**                                 |
| `dataset_resource`                | oui                            | **absente**                                 |
| `specimen_deployment`             | **absente, table supprimée**   | oui                                         |

Deux faits distincts, dont un seul est purement documentaire :

1. `specimen_deployment` a été supprimée par ADR-062 et remplacée par une
   colonne. La citer comme exemptée est un résidu, même famille que D6 (`Memory`
   citait `System`, entité supprimée par le même ADR). Se corrige par suppression
   de la mention.
2. Les trois absentes ne sont pas un oubli de rédaction à corriger en silence :
   `transferfunctionset_function` est justement l'objet de **M14**, qui soutient
   qu'elle ne doit **pas** être exemptée parce qu'elle porte de l'histoire. La
   liste doit donc être réécrite après M14, pas avant, sous peine de graver une
   exemption que M14 conteste.

**Conclusion.** Le point 1 se corrige tout de suite. Le point 2 attend M14. Le
fond de l'exemption des jointures relève de S4.

**Débloqué le 19 septembre 2026** : M14 est soldée, et elle a réécrit la liste
des exemptées avec un critère au lieu d'une énumération. Il reste à vérifier que
les deux listes de jointures disent enfin la même chose, ce qui est maintenant
une simple relecture.

**Avancement, second temps.** `person_organization` a quitté la liste des
exemptées : devenue `Affiliation` par ADR-067, elle porte son propre
`archivedAt`. Il ne reste dans le point 2 que `transferfunctionset_function`,
qui attend M14.

**Avancement au 18 septembre 2026.** Le point 1 est réglé : la réécriture de la
section *Suppression logique* par ADR-066 a fait disparaître la mention de
`specimen_deployment`, qui n'existe plus nulle part dans le modèle. La liste des
exemptées y nomme désormais les jointures réellement présentes, et dit
explicitement que `person_organization` (M11) et `transferfunctionset_function`
(M14) ne sont pas tranchées. Le point 2 reste donc ouvert, comme prévu.

**Trouvé en passant, à instruire avec ce constat.** `bundle_series` est absente
de l'index des *Tables de jointure explicites*, alors que D4 se déclare résolue
le 14 août 2026 sur exactement ce point. Soit la correction n'a jamais été
écrite, soit elle a été perdue. Le tableau ci-dessus dit "oui" pour
`bundle_series` dans la colonne index : il se trompe.

## D14. Les domaines `resourceType` divergent des index *Utilisé par*

Texte de C17 dans l'audit de juillet 2026, conservé mot pour mot :

> Instances relevées, à verser dans l'audit des grilles TPC déjà prévu
> (résidu de S1) : le champ `resourceType` de `Responsibility` inclut
> TransferFunctionSet et Algorithm, absents de son "Utilisé par" ; celui
> d'`Identifier` inclut TransformedTimeSeries, Procedure, FeatureOfInterest,
> TransferFunction, TransferFunctionSet, Datastream et Algorithm, absents de
> son "Utilisé par" ; le domaine de référence TPC resource inclut `Memory`
> comme cible (une note sur une note) mais le `resourceType` de Memory ne
> l'inclut pas, sans justification écrite. Aucun de ces écarts n'est
> nécessairement une erreur (les sous-ensembles sont légitimes), mais chacun
> doit être soit aligné soit justifié, sinon l'audit des grilles ne pourra
> jamais conclure.

**Reclassé en divergence documentaire** le 18 septembre 2026 : le modèle dit
lui-même, dans la section *Pattern TPC resource*, que « la liste exacte est portée
par le champ `resourceType` de son tableau, seule source de vérité » et que
l'index n'est « qu'un index des tables porteuses ». Un index
dérivé de la source de vérité doit être aligné sur elle, pas justifié contre
elle : il n'y a donc rien à arbitrer, contrairement à ce que supposait C17.

Écarts relevés le 18 septembre 2026, vérifiés un par un :

| Table            | Présente dans `resourceType`, absente de *Utilisé par*                                                                          |
|------------------|---------------------------------------------------------------------------------------------------------------------------------|
| `Responsibility` | `Facility`, `TransferFunctionSet`, `Algorithm`                                                                                  |
| `Identifier`     | `Facility`, `TransformedTimeSeries`, `Procedure`, `FeatureOfInterest`, `TransferFunction`, `TransferFunctionSet`, `Datastream`, `Algorithm` |
| `Memory`         | `Specimen`                                                                                                                      |

C17 en citait cinq sur ces trois tables ; il y en a douze. `Facility` s'est ajouté
depuis juillet, par D2, qui l'a versé dans les domaines sans toucher aux index.

Un dernier écart de C17 n'est pas de cette nature et ne se corrige pas par
alignement : le domaine de référence du TPC resource inclut `Memory` comme cible
possible, mais `Memory.resourceType` ne s'inclut pas lui-même. Une note sur une
note est donc autorisée par le domaine et refusée par la table. Le domaine étant
« l'union maximale que ces sous-ensembles ne dépassent jamais », un sous-ensemble
plus petit est légitime : il n'y a rien à corriger, seulement une raison à écrire
dans la note de `Memory`, ou `Memory` à retirer du domaine.

**Résolution prévue** : non pas une correction ponctuelle mais le contrôle 7 de
`outils/verifie_modele.py` (passe 5 du plan), qui compare chaque domaine
`resourceType` à son index *Utilisé par*. Corriger à la main laisserait la
récidive ouverte, et D2 vient d'en donner la preuve.

# V. Veille standards

Questions d'évolution, pas de défauts. L'état daté des standards vit dans
`modele/sources.md`, propriétaire unique ; seules les questions d'alignement non
tranchées sont ici.

## V1. OGC API Connected Systems comme cible v2
CS API est désormais un standard publié et figé (v1.0, voir `sources.md`), donc
la question d'en faire la cible d'une v2 de l'API BDOH devient actionnable sans
risque de cible mouvante. Le pari System + Deployment récursif (ADR-037) s'aligne
déjà dessus.
**Piste :** évaluer le coût d'un export CS API en complément ou remplacement de
STA 1.1, quand la v1 sera stabilisée.

**Élément versé depuis l'audit de juillet 2026, non revérifié depuis** : la Part 3
(pub/sub) était alors en draft. Si elle aboutit, la cible v2 inclurait du
streaming temps réel standardisé. L'état daté reste propriété de `sources.md`.

## V2. Alignement STAMPLATE et écosystème européen
Aligner les `properties` exposées en STA sur le schéma formel STAMPLATE
(Helmholtz) pour renforcer l'interopérabilité avec les portails. Surveiller
eLTER-RI et ENVRI-Hub NEXT pour l'alignement des vocabulaires (convergence
DCAT-AP, ISO 19115). Détails et DOI dans `sources.md`.

**Deux éléments versés depuis l'audit de juillet 2026, non revérifiés depuis** :
le schéma qualité DQV de STAMPLATE, comme modèle d'exposition de `qualityFlag` en
STA 1.1 ; et l'ENVRI-Hub donné pour opérationnel depuis avril 2026, comme point
d'observation de la convergence des vocabulaires. À confirmer en ligne au moment
d'instruire V2, pas avant : l'état daté est propriété de `sources.md`.

# T. Travaux

## T1. Verser les constats de l'audit archivé (clos)

archives/audit_modele_v12.md (631 lignes, juillet 2026, depuis supprimé) est un audit du modèle
produit sur claude.ai, jamais relu. Il porte les constats C7 à C18, M10 à M14 et
S6, avec leur triage sévérité et effort, et dit lui-même que chacun est destiné à
être versé ici. Le versement n'a jamais été fait.

**Ce que fait T1, et ce qu'il ne fait pas.** T1 est une tâche de rangement, pas
d'instruction. Il verse les constats dans ce fichier avec leur lettre, pour qu'ils
cessent de vivre dans un fichier d'archive que rien ne consulte. Il ne les
tranche pas : chacun sera pris un par un, plus tard, comme n'importe quel autre
constat ouvert.

**Aucun tri au versement.** Trois constats de l'audit (C13, C14, C17) ressemblent
à des divergences traitées en août 2026 (D8, D5, D7), mais le rapprochement est
fait de l'extérieur, sur les titres, sans que le texte de l'audit ait été lu par
Louis. Décider qu'ils sont clos serait trancher à sa place. Ils sont donc versés
comme les autres, avec une note signalant le recoupement possible, et le
rapprochement se vérifiera au moment de leur instruction.

Ce que cette ressemblance indique en revanche, c'est que l'audit de juillet est
fiable : ces trois constats ont été retrouvés indépendamment en août sans qu'il
ait été consulté. Raison de plus pour le verser tel quel plutôt que le réécrire.

Constats à verser, dans l'ordre du triage de l'audit :
| ID  | Constat                                                                 | Sévérité | Effort |
|-----|-------------------------------------------------------------------------|----------|--------|
| S6  | État métier et cycle de vie de l'enregistrement confondus dans `status` | élevée   | moyen  |
| C7  | `Person.orcid` en colonne : double vérité avec `Identifier`             | moyenne  | faible |
| C8  | Index de suppression logique divergent des tables                       | moyenne  | faible |
| C9  | `Deployment` cumule `status` et `validFrom`/`validTo`                   | moyenne  | faible |
| C10 | Scope d'unicité de `Deployment.code` incompatible avec son ancrage      | moyenne  | faible |
| C11 | ADR-013 et ADR-023 sans trace dans le modèle ni statut "remplacée"      | moyenne  | faible |
| M10 | `ControlObservation` : ni corrigeable ni supprimable                    | moyenne  | faible |
| M11 | `person_organization` sans temporalité                                  | moyenne  | faible |
| M13 | Acyclicité et ancrage racine : invariants manquants sur les récursifs   | moyenne  | faible |
| C12 | `Memory.mediaUrl` en cardinalité 0..* dans un tableau de colonnes       | faible   | faible |
| C13 | Colonnes en TitleCase contre la convention camelCase                    | faible   | faible |
| C14 | Trois tables de jointure sans tableau de colonnes                       | faible   | faible |
| C15 | Vocabulaire `status` hétérogène dans la famille Batch                   | faible   | faible |
| C16 | Notes "code unique par Station" contre scope "unique par ancre"         | faible   | faible |
| C17 | Index "Utilisé par" et "Relations inverses" divergents des domaines     | faible   | faible |
| C18 | Obligation de l'agent variable selon les batchs, sans règle             | faible   | faible |
| M12 | `Person.email` obligatoire : intenable pour les personnes historiques   | faible   | faible |
| M14 | `transferfunctionset_function` supprimable, mais porteuse d'histoire    | faible   | faible |

Trois d'entre eux touchent le fond et non la documentation, et mériteront d'être
pris en premier quand l'instruction commencera : S6 (état métier et cycle de vie
confondus dans `status`), C7 (`Person.orcid` en double vérité avec `Identifier`)
et M11 (`person_organization` sans temporalité, dont dépend D5).

**Fait le 14 août 2026.** Les vingt constats sont versés dans la section
*Constats versés depuis l'audit de juillet 2026*, ci-dessous, texte d'origine
intact, sans tri ni jugement. archives/audit_modele_v12.md (supprimé, lisible dans l'historique git) est supprimé : son
contenu vit désormais ici, et l'archive n'aurait plus qu'à diverger.

Reste à faire, hors de ce plan : instruire chaque constat, un par un.

## T3. Régénérer la documentation publique

`docs/` n'a pas été touché depuis le premier commit du 20 mars 2026, alors que
`dev/` a évolué jusqu'au 20 juillet. Le workflow `.github/workflows/deploy.yml`
publie `docs/` sur GitHub Pages à chaque push sur `main`, sans condition. Le site
en ligne décrit donc un modèle antérieur à la v12, avec des entités qui n'existent
plus :

| Nom publié en ligne    | Réalité v12                                                                      |
|------------------------|----------------------------------------------------------------------------------|
| `TimeSerie`            | renommé `TimeSeries`                                                             |
| `SamplingFeature`      | renommé `Specimen` (ADR-039)                                                     |
| `HistoricalSensor`     | supprimé, remplacé par `TimeSeriesSource`                                        |
| `Equipment`            | supprimé, éclaté dans les cinq entités instrumentales                            |
| `TimeSeriesBundle`     | renommé `Bundle` (ADR-042)                                                       |
| `TransformedTimeSerie` | renommé `TransformedTimeSeries`                                                  |
| `Deployment`           | décrit comme "plateforme regroupant plusieurs capteurs", devenu un acte récursif |

`docs/model/index.md` liste 29 entités, le modèle v12 en compte 60. Aucune des
sections 5 à 8 du modèle actuel (monde IoT, couture, chaîne analytique labo,
transformation refondue) n'y figure. `docs/decisions/index.md` s'arrête aux
premiers ADR, dans une rédaction antérieure : ADR-002 y explique encore le
changement de capteur par `HistoricalSensor`.

La procédure de régénération est décrite dans `CLAUDE.md`, section *Régénérer
bdoh-doc*, et n'a jamais été exécutée depuis. Elle mentionne d'ailleurs une page
rawdata.md qui n'existe ni dans `docs/` ni dans `mkdocs.yml`.

**Action, deux temps.** À court terme, décider si le site doit rester en ligne
dans cet état : le plus simple est de désactiver la publication automatique tant
que la régénération n'est pas faite, plutôt que de laisser une documentation
fausse accessible et citable. À moyen terme, régénérer selon la procédure de
`CLAUDE.md`, et poser la règle qui manque : la régénération est une étape du
travail sur le modèle, pas une tâche séparée qu'on repousse.

**Procédure de régénération**, déplacée depuis `CLAUDE.md` dont elle n'était pas
la propriété. Prérequis : `pip install mkdocs-material`.

Structure cible :

```
docs/
  index.md  overview.md
  model/
    index.md  actors.md  references.md  geography.md  network.md
    rawdata.md  instrumentation.md  observation.md  transformation.md
    organisation.md  project.md
  standards/index.md
  decisions/index.md
```

1. Lire `modele/modele_donnees.md` en entier.
2. Découper en pages selon la structure ci-dessus, ajouter les liens internes.
3. Mettre à jour `docs/decisions/index.md` depuis `modele/decisions.md`.
4. Mettre à jour `docs/standards/index.md` depuis `modele/sources.md`, sans
   ressaisir l'état des standards à la main : il vit dans `modele/sources.md`.
5. Tester avec `mkdocs serve` avant de pousser.
6. Réactiver le déclenchement automatique de `.github/workflows/deploy.yml`,
   mais seulement après avoir posé la garantie que la régénération fait partie
   du travail sur le modèle, et non d'une tâche séparée qu'on repousse. C'est
   cette absence de garantie, pas l'oubli, qui a laissé le site geler cinq mois.

Points de vigilance hérités :
- `instrumentation.md` (cinq entités d'instrumentation plus Deployment récursif)
  est à créer, il n'existe pas dans la version en ligne.
- `transformation.md` a été profondément remanié : ne pas repartir de l'ancienne
  version.
- Le mapping `qualityFlag` ODM2 / SANDRE et l'état de STA 2.0 viennent de
  `modele/decisions.md` (ADR-024) et de `modele/sources.md`.
- La page rawdata.md est citée par cette procédure mais n'existe ni dans
  `docs/` ni dans `mkdocs.yml` : à créer ou à retirer de la structure cible.

## T4. Modèle d'endpoints API

Les champs *Utilisé par* et *Relations inverses* du modèle décrivent de la
navigation, pas de la structure SQL. ADR-028 le dit déjà : les relations
inverses sont absentes des tables et réapparaissent comme endpoints. La
conséquence n'en a pas été tirée, et c'est précisément cette partie qui a dérivé
(voir D7).

Deux temps :

- **Maintenant** : ces champs restent dans le modèle comme index de lecture,
  mais leur cohérence est vérifiée par `outils/verifie_modele.py` plutôt que par
  la vigilance. Ils sont dérivables du reste du modèle, donc contrôlables.
- **Après stabilisation du schéma** : un fichier propre, modele/api.md,
  construit par-dessus le modèle de données. Il possédera les endpoints, leur
  pagination, leurs filtres, leur format de réponse, et les exports (STA,
  DataCite, CS API). Le modèle de données reste sa seule source.

Ne pas commencer avant que les `D*` soient soldés : un modèle d'API construit
sur un index de navigation qui ment hériterait de ses erreurs.


## T5. Dépôt de scripts BDOH

Conventions de nommage, format des fichiers de paramétrage, processus de
versionnement des scripts référencés par `Algorithm`. À traiter avant
l'implémentation des `TransformationBatch` algorithmiques, sinon les `swhid`
épinglent du code dont l'organisation n'a pas été pensée.

Déplacé depuis `CLAUDE.md`, section *Chantiers techniques en cours*, qui
dupliquait ce fichier.

## T6. Ingestion : format CSV et pipeline de validation

Spécifier le format CSV attendu par l'API et le pipeline de validation
automatique. Priorité basse, cible v2.

Aucun modèle de données supplémentaire n'est requis : `ObservationBatch` et
`ValidationBatch` couvrent déjà la traçabilité. C'est un travail de
spécification d'interface, pas de modélisation.

Déplacé depuis `CLAUDE.md`.


# Constats versés depuis l'audit de juillet 2026

Vingt constats issus de archives/audit_modele_v12.md (supprimé, lisible dans l'historique git), versés ici **tels quels**
le 14 août 2026, sans avoir été lus ni instruits. Leur texte est celui de
l'audit, mot pour mot ; leurs identifiants sont ceux de l'audit.

Ils sont dans une section à part, et pas rangés sous leur lettre, pour une
raison : les ranger supposerait de juger de quelle nature ils sont, donc de les
avoir instruits. Ce n'était pas l'objet de la remise en ordre. Ils vivaient dans
un fichier d'archive que rien ne consulte ; ils vivent maintenant là où on les
verra.

**Comment les traiter.** Un par un, dans une session dédiée. Chaque constat
instruit quitte cette section : il rejoint sa lettre s'il reste ouvert, ou
`modele/constats_soldes.md` s'il est réglé ou écarté, avec la raison écrite. La section
disparaît quand elle est vide.

Deux avertissements de lecture, vérifiables sans rien instruire :

- **Recoupements possibles.** C13, C14 et C17 ressemblent, par leur titre, à des
  divergences traitées en août (D8, D5, D7). Le rapprochement est fait de
  l'extérieur, sur les titres, et n'a pas été vérifié dans le texte : à
  confirmer au moment de leur instruction, pas avant.
- **Collision d'identifiants.** M4 et V1 ci-dessous ne sont pas des constats mais
  des notes de renvoi de l'audit, et leurs identifiants sont déjà pris dans ce
  fichier par des constats différents (M4 soldé, V1 ouvert). Ils sont versés
  quand même, sans renumérotation : renuméroter casserait le lien avec le texte
  d'origine. À démêler à l'instruction.

## C11. ADR-013 et ADR-023 sans trace dans le modèle ni statut "remplacée"

`variableType` (ADR-013, intensive/extensive) et `samplingPeriodStart/End/
Mode` (ADR-023) n'existent nulle part dans le modèle v12 (vérifié par
recherche exhaustive), et aucune entrée de la section *Décisions remplacées*
ne les couvre. Soit ces champs ont été retirés délibérément (alors il manque
la décision qui remplace, même en une ligne), soit ils ont été perdus dans
une refonte (alors il faut décider s'ils reviennent : `variableType` guide
les calculs de delta, la question de fond reste posée). Le point n'est pas
le champ, c'est la gouvernance : un ADR vivant dont la décision n'est plus
dans le modèle est une divergence entre les deux fichiers propriétaires.

## C18. Obligation de l'agent variable selon les batchs, sans règle

`agentType/agentId` sont obligatoires (1) sur ValidationBatch et
AnalysisBatch, optionnels (0..1) sur ObservationBatch, TransferFunctionBatch,
Specimen et Memory. Une activité PROV sans agent est une provenance faible ;
si l'optionnalité couvre un vrai cas (import legacy dont l'auteur est
inconnu ?), l'écrire ; sinon harmoniser sur obligatoire. Constat de
cohérence, pas de structure.

## M13. Acyclicité et ancrage racine : invariants manquants sur les récursifs

Quatre FK auto-référentes n'ont aucune garde écrite contre les cycles :
`Deployment.parentDeployment`, `Project.parent`, `Specimen.derivedFrom`,
`Algorithm.supersededBy`. **Cinquième depuis ADR-067** : `Organization.parent`,
qui porte la hiérarchie institutionnelle et dont la remontée sert à construire
les chaînes d'affiliation publiées. Un cycle rend les remontées récursives (ancrage
d'un déploiement, chaîne de versions d'un algorithme) non terminantes.
S'ajoutent deux règles propres à Deployment : un Deployment racine (sans
parent) doit porter un ancrage (sinon la hiérarchie flotte sans lieu), et la
période d'un Deployment enfant devrait être incluse dans celle de son parent
(un capteur ne peut pas être déployé sur une bouée avant que la bouée le
soit). À verser au registre INV-xxx (S3).

# Constats soldés

Ils ont déménagé : `modele/constats_soldes.md`, avec leur raisonnement de
résolution intégral. Ce fichier-ci ne garde que ce qui reste à faire, pour qu'on
puisse l'ouvrir en entier sans lire mille deux cents lignes de questions déjà
tranchées.

Un constat soldé reste citable et fait toujours autorité contre la réouverture
par oubli. Il n'est jamais supprimé.


# Journal

| Date       | Événement                                                                                                          |
|------------|--------------------------------------------------------------------------------------------------------------------|
| 2026-08-14 | Unification de `chantier.md` et de l'ancien `chantier.md` en un fichier unique                                     |
| 2026-08-14 | Renumérotation : les `CH-*` deviennent `D*`, `V*` et `T*` selon leur nature                                        |
| 2026-08-14 | Clos par la remise en ordre de l'espace de travail : anciens CH-02, CH-03, CH-04, CH-14, CH-20 à CH-24             |
| 2026-08-14 | D10 : la section C3 en double est résolue, la version ouverte était superseded par la close                        |
| 2026-09-18 | Passe 1 du plan de dépilage : C13, C14 et les notes `M4` et `V1`/`V2` soldées, C17 reclassé en D14                 |
| 2026-09-18 | C17 change de lettre : index dérivé d'une source de vérité, donc divergence documentaire, pas arbitrage            |
| 2026-09-18 | D13 ouverte, trouvée en instruisant C14 : deux listes de jointures qui divergent sur quatre points                 |
| 2026-09-18 | ADR-066 : état métier et cycle de vie séparés en deux axes, S6 soldé et avec lui C8, C9 et C15                     |
| 2026-09-18 | L'index des tables par mécanisme de suppression supprimé, remplacé par le contrôle 6 de `verifie_modele.py`        |
| 2026-09-18 | C7 soldé : `Person.orcid` supprimée, l'ORCID passe par `Identifier`. Aucun ADR neuf, la règle existait             |
| 2026-09-18 | La règle "aucun identifiant externe en colonne" sort de l'amendement d'ADR-052 et devient le contrôle 7            |
| 2026-09-18 | S7 ouverte : la liste des tables fermées par `validTo` d'ADR-066 est probablement trop restrictive                 |
| 2026-09-18 | ADR-067 : `Person` réduite à l'identité, `person_organization` devient `Affiliation` datée. Solde M11, M12, D5     |
| 2026-09-18 | `Organization` gagne `parent` et `city` : la chaîne d'affiliation publiée se dérive au lieu d'être stockée         |
| 2026-09-19 | S7 soldée : la catégorie "fermées par `validTo`" est supprimée, `archivedAt` devient universel                     |
| 2026-09-19 | M14 soldée et élargie : cinq jointures sur sept quittent les exemptions, le critère remplace la liste              |
| 2026-09-19 | M10 soldée par ADR-068 : `ControlObservation` est groupée par sa cible, pas par un flux. Trois structures écartées |
| 2026-09-19 | C16 et C10 soldés : un scope d'unicité doit être calculable depuis la ligne, `Deployment` devient global           |
| 2026-09-19 | `Deployment` perd son `code`, son `name` devient optionnel : un déploiement est situé, pas désigné                 |
| 2026-09-19 | C21 et M15 ouverts, tous deux nés de l'instruction de C10                                                          |
| 2026-09-19 | C12 soldé : `mediaUrl` devient un `TEXT[]`, et le contrôle 8 interdit la cardinalité de jointure en colonne        |
