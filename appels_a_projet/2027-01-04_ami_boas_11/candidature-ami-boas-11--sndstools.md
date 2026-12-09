**Candidature AMI BOAS #11 — sndsTools : une boîte à outils communautaire, ouverte et multi-plateformes pour exploiter la base principale du SNDS**

- Clôture : **4 janvier 2027 à 12h00**.
- Dépôt sur demarche.numerique.gouv.fr (dossier n° 35983875, en brouillon). [TODO qui dépose]
- Structure : les sections 1 à 12 reprennent celles du formulaire en ligne. Les annexes suivent les modèles de la PDS.

***

# Formulaire

*Développement, validation et sophistication d'algorithmes, de modèles d'IA, de codes sources ou d'infrastructures informatiques visant à faciliter la réutilisation des données de la base principale du SNDS*

## 1. PRÉSENTATION DU PROJET

* **Acronyme du projet** : sndsTools
* **Durée du projet (en mois)** : 20 (4 mois de recrutement au plus, 13 mois de personnel financé, 3 mois de marge et de clôture)
* **Date de début** : 01/05/2027 (estimation : signature de la convention, au plus tard 4 mois après la sélection)
* **Date de fin** : 31/12/2028
* **Plateforme de travail** : portail SNDS de la Cnam, plateforme de la PDS (copie de la base principale du SNDS). Développement et tests sur données synthétiques.
* **Structure porteuse principale du projet** : Inria, centre Inria de Saclay, équipe-projet Soda
* **Autre(s) organisation(s) associée(s) au projet** : Institut du Cerveau (équipe Aramis : Inria, Inserm, AP-HP), GHICL (Groupement des Hôpitaux de l'Institut Catholique de Lille), CREST (ENSAE, IP Paris), Insee
* **Coût total du projet (€)** : 95 533 €
* **Montant de la subvention demandé à la PDS dans le cadre de l'AMI BOAS (€)** : 95 533 €

### SYNOPSIS (10 LIGNES MAXIMUM)

Chaque équipe qui exploite la base principale du SNDS réécrit ses propres scripts d'extraction : c'est coûteux, source d'erreurs, et les résultats sont peu comparables d'une étude à l'autre. Le problème touche toutes les pathologies et l'ensemble de la population couverte (99 %, environ 68 millions de personnes). sndsTools est un paquet R open source de fonctions d'extraction documentées et testées (DCIR, PMSI, référentiels), installé sur le portail Cnam depuis novembre 2026. Une version Python est prévue pour la base principale hébergée par la PDS. Bénéfice attendu : des études plus rapides, reproductibles et comparables, et un socle logiciel commun pour les algorithmes de ciblage validés. Le financement recrute un product owner et un développeur pour passer d'un projet bénévole à une communauté pérenne.

***

## 2. OBJECTIFS ET FINALITÉ DE(S) ALGORITHME(S), PROGRAMME(S) OU OUTIL(S) CONCERNÉ(S)

### Contexte

La base principale du SNDS couvre 99 % de la population (environ 68 millions de personnes) : soins de ville (DCIR), séjours hospitaliers (PMSI), causes de décès (CépiDc). Elle reste difficile à exploiter, alors que l'accès s'élargit (accès permanent des organismes de recherche et des CHU, montée en charge de R sur le portail Cnam). Ses utilisateurs sont dispersés (Cnam, EPI-PHARE, Santé publique France, Drees, Dares, HAS, ARS, URC, Inria, Inserm, CNRS, Irdes…) et partagent très peu d'outillage.

En 2027, la PDS accueillera une **copie de la base principale du SNDS**. Les études se répartiront entre plusieurs environnements (portail Cnam, plateforme de la PDS, CASD) : **un même code d'extraction doit pouvoir tourner partout.**

### Question de recherche (Problématique médicale et / ou technique)

Comment rendre l'extraction des données du SNDS fiable, rapide, reproductible et portable d'une plateforme à l'autre ? Les pratiques actuelles ont quatre limites :

* **Des scripts réécrits par chaque équipe** (SAS, SQL, R), rarement partagés. Les solutions plus abouties sont monolithiques ou liées à une infrastructure (Scalpel).
* **Pas de standard** : filtres qualité oubliés (lignes de majoration en pharmacie, régularisations du DCIR), résultats difficiles à comparer. Les algorithmes d'identification de patients sont décrits en texte, rarement partagés sous forme de code, et difficiles à concilier. Par exemple, pour la maladie de Parkinson, les deux principaux algorithmes du SNDS donnent entre 22 000 et 32 000 nouveaux cas par an selon la méthode retenue (Aguilhon et al., *J Epidemiol Popul Health* 2026). Cet article montre la fragilité des résultats épidémiologiques face à l'implémentation des algorithmes, et l'importance de disposer d'algorithmes faciles à réimplémenter et à comparer.
* **Une barrière à l'entrée** élevée pour les nouveaux utilisateurs (internes, doctorants, statisticiens).
* **Des outils liés à un seul moteur** (SAS/Oracle du portail Cnam, ou Spark) : aucun ne suit les études d'une plateforme à l'autre.

### Objectifs de(s) algorithme(s), programme(s) ou outils concerné(s) et finalités opérationnelles

1. **Faire grandir la communauté**, pour passer d'un projet bénévole à un commun maintenu entre institutions.
2. **Élargir et fiabiliser les extractions** : CCAM, HAD, RIM-P, biologie, médicaments en sus…
3. **Exécuter le même code** sur le portail Cnam, la copie PDS et le CASD, et proposer une **version Python** pour les utilisateurs de la PDS.
4. **Intégrer des algorithmes de ciblage**, d'abord ceux des cas d'usage, puis ceux évalués par le ReDSiam, avec leur performance documentée.

**Finalité opérationnelle** : à la fin du projet, les cinq cas d'usage ci-dessous sont reproduits et documentés, chacun avec un script qui n'utilise que des briques de sndsTools. Couvrir ces cinq cas d'usage démontrera qu'il est possible d'unifier les étapes de primo-extraction dans un seul outil, modulaire et commun à plusieurs disciplines (neurologie, cardiologie, épidémiologie, statistique publique).

### Intérêt de(s) algorithme(s), programme(s) ou outils concerné(s) proposé(s)

sndsTools est **déjà utilisé** par l'équipe Aramis (Institut du Cerveau), la Drees, l'Insee et le centre de pharmaco-épidémiologie de l'AP-HP (Cephepi). **Depuis novembre 2026, il est installé sur le portail SNDS de la Cnam** et disponible pour tous ses utilisateurs.

| **Pour les chercheurs et chargés d'études** | **Pour les institutions** | **Pour la santé publique** |
| --- | --- | --- |
| ✅ Gain de temps sur l'extraction (souvent > 50 % du temps d'une étude) | ✅ Mutualisation des coûts de développement | ✅ Études plus reproductibles et comparables |
| ✅ Moins d'erreurs grâce à des filtres qualité documentés et testés | ✅ Interopérabilité entre plateformes (Cnam, PDS, CASD) | ✅ Diffusion des bonnes pratiques (ReDSiam, documentation collaborative) |
| ✅ Prise en main rapide (tutoriels, données synthétiques) | ✅ Formation facilitée des profils juniors | ✅ Passage plus rapide de la question de recherche à l'analyse |

**Cas d'usage des partenaires** :

1. **Neurologie (ICM)** : incidence et prévalence de la maladie de Parkinson, de la sclérose en plaques et de la SLA.
2. **AVC et trajectoires de soins (Inria Soda)** : cohortes AVC, puis séquences de soins en amont des modèles de trajectoires.
3. **Cardiologie (GHICL)** : repérage de la fibrillation atriale (ALD, diagnostics, actes d'ablation ou de cardioversion, traitements), en portant dans sndsTools l'algorithme SAS du GHICL.
4. **Mort subite et risque cardiovasculaire (CREST)** : étude cas-témoins sur 10 ans d'historique, portage sur le CASD.
5. **Statistique publique (Insee, avec la Drees)** : chiffrage des indemnités journalières par nature et par durée, et lien avec les pathologies de la cartographie de la Cnam.

***

## 3. PRÉSENTATION DE LA DÉMARCHE

### Développement de(s) algorithme(s) et/ou sophistication technique du(des) programme(s) ou outils concerné(s)

**Principe** : une fonction par « entrée métier » (médicaments, consultations, séjours, ALD, décès…), avec des paramètres explicites (période, codes ATC/CIP13/CIM-10, bénéficiaires). L'outil construit la requête, applique des filtres qualité documentés et référencés, et renvoie une table standardisée. Les règles sont déterministes.

**Architecture en deux couches** : sndsTools se limite à la **primo-extraction**. Chaque fonction produit une table d'événements de soins (bénéficiaire, date, type d'événement, codes), et l'utilisateur n'appelle que celles dont il a besoin. Au-dessus, chaque discipline branche son propre **schéma pivot** : Easy-SNDS pour les sciences humaines et sociales, cohortes ou séquences de soins pour l'épidémiologie et l'apprentissage statistique, vecteurs d'événements de soins (snds2table)…

**Indépendance vis-à-vis du moteur** : les requêtes sont écrites avec `dplyr`/`dbplyr`. Le même code s'exécute sur Oracle (portail Cnam) et DuckDB (y compris sur des fichiers Parquet ou CSV). Spark est prévu.

**État actuel (v0.3.1, septembre 2026)** :

* **Extractions** : consultations en ville (`ER_PRS_F`) et externes à l'hôpital (`FCSTC`), délivrances de médicaments (`ER_PHA_F`) et accès précoces (`ER_UCD_F`), ALD (`IR_IMB_R`), séjours MCO (diagnostics principaux, reliés, associés) et SMR, causes de décès, indemnités journalières, identifiants bénéficiaires (`BEN_IDT_ANO` / `BEN_NIR_PSA`, rang de gémellité).
* **Données synthétiques** : base DuckDB construite à partir des données synthétiques de la PDS, pour développer, tester et suivre les tutoriels hors du portail.
* **Qualité logicielle** : tests unitaires, intégration continue, linter, versions sémantiques (quatre versions en 2026).

**Sophistication prévue** :

* **Nouveaux champs** : actes CCAM hospitaliers, HAD, psychiatrie (RIM-P), consultations externes SMR, centres de santé et cliniques, biologie (NABM), médicaments en sus, professionnels et établissements, commune de résidence harmonisée et indice de déprivation, PMSI avant 2009.
* **Qualité des données** : régularisations et déconditionnements du DCIR, déduplication des séjours et des identifiants, filtres référencés un à un.
* **Ciblage** : fonctions de repérage des pathologies des cinq cas d'usage d'abord (maladies neurologiques, AVC, fibrillation atriale…), puis, si le temps le permet, d'algorithmes évalués par le ReDSiam. La performance de chaque fonction est documentée.
* **Multi-plateformes** : tests automatisés sur Spark, portage sur la copie PDS.
* **Version Python** pour les utilisateurs de la PDS : même API (fonctions, paramètres, sorties), tests sur données synthétiques partagés pour garantir des résultats identiques.
* **Transparence** : affichage de la requête SQL générée, pour faciliter la migration depuis SAS.

**Axe central : la communauté.** sndsTools a avancé grâce à l'engagement personnel de ses contributeurs. Aux Journées de l'open source de l'Insee (16 juin 2026), un atelier de quelques heures a produit 10 pull requests et 13 tickets, par 6 nouveaux contributeurs de la Drees, de la Dares et de l'Inria. Il faut maintenant transformer ces élans en communauté durable :

1. **Accueil des contributeurs** : tickets « bonne première contribution », mentorat en binôme, guide de contribution enrichi, environnement prêt à l'emploi sur données synthétiques.
2. **4 sprints** d'une journée, accueillis par les partenaires (Paris, Lille) et en hybride, dont un adossé à EMOIS, chacun sur un champ précis.
3. **2 formations** ouvertes et enregistrées, sur données synthétiques donc utilisables sans habilitation SNDS.
4. **Canaux d'échange** : liste de diffusion, tickets GitHub, forum d'entraide de la PDS, point mensuel ouvert.
5. **Gouvernance** : comité de pilotage d'un représentant par partenaire, ouvert aux nouvelles institutions. Feuille de route publique revue tous les six mois.
6. **Articulation** avec Easy-SNDS et Drugs-Safe-R pour harmoniser les conventions et éviter les doublons. Avec le ReDSiam, pour faire de sndsTools une cible d'implémentation de ses algorithmes.
7. **Valorisation** : article logiciel (revue de santé publique), EMOIS, meetups SNDS.

### Méthodologie d'évaluation et maintenance

* **Validation interne** : tests unitaires sur données synthétiques au format SNDS, en intégration continue. Benchmarks de performance publiés (dplyr contre SQL brut, sndsTools contre R « à la main »). Revue de chaque pull request.
* **Mesure de la performance** : l'outil est déterministe (pas d'entraînement ni de jeu de test). La performance est mesurée par la reproduction des 5 cas d'usage et la comparaison des volumes obtenus aux résultats de référence des partenaires.
* **Maintenance** : versions sémantiques et journal des modifications. Processus régulier de mise à jour sur le portail Cnam, à organiser avec la Cnam. Tests dédiés aux évolutions de schéma du SNDS.
* **Durabilité** : cf. section 7.

### Stratégie de validation externe

* **Cible chiffrée : les 5 cas d'usage du dossier (section 2) reproduits et documentés d'ici la fin du projet.** Chaque script, publié dans la documentation, compare ses volumes aux résultats de référence de l'équipe concernée et sert de test d'intégration.
* **Fonctions de ciblage** : effectifs repérés comparés aux résultats publiés (études des partenaires, puis travaux du ReDSiam).

### Documentation de(s) algorithme(s), programme(s) ou outils concerné(s)

* **Langage** : R. Une version Python sera développée pendant le projet.
* **Site de documentation** (https://sndstoolers.github.io/sndsTools/) : référence des fonctions, tutoriel complet sur l'AVC, guide de contribution, gouvernance. Chaque filtre qualité renvoie à ses sources (documentation collaborative du SNDS, guides de la Cnam, règles de codage PMSI).
* **Pendant le projet** : documentation métier et tutoriels par le product owner, scripts des cinq cas d'usage, supports de formation.

### Caractère innovant et valeur ajoutée par rapport à l'état de l'art

Parmi les projets similaires (tableau en section 11), **seuls deux sont maintenus : Outils_SNDS (Drugs-Safe-R) et Easy-SNDS (Dauphine-PSL)**, tous deux en SAS et liés au portail de la Cnam. Les autres (combicancer, pysnds, cartographie des pathologies en R, sndskit, Scalpel) n'ont reçu aucun commit depuis plus de trois mois.

* **Indépendant du moteur** : chaque autre outil est lié à un seul moteur (Oracle/SAS ou Spark). sndsTools passe du portail Cnam à la copie PDS ou au CASD sans réécriture, si le schéma est identique.
* **R**, en forte progression sur le portail Cnam, couvre toute la chaîne d'une étude. La **version Python** touchera les utilisateurs de la PDS.
* **Un paquet installé sur le portail Cnam** : les utilisateurs importent des fonctions testées et versionnées au lieu de copier des scripts.
* **Un projet communautaire** : un seul dépôt, revue par les pairs, décisions publiques, gouvernance écrite, contributeurs de six institutions, documentation sans équivalent parmi les projets similaires.
* **Un socle commun** : les algorithmes de la BOAS ont chacun leur propre code d'extraction. sndsTools peut leur servir de base et accueillir les algorithmes de ciblage validés.
* **Complémentaire des autres projets** : Easy-SNDS se branche au-dessus des extractions de sndsTools (contact établi). Les règles métier des macros SAS de Drugs-Safe-R seront portées en R.

**Résultats préliminaires** : quatre versions en 2026, installation sur le portail Cnam, tutoriel AVC et benchmarks publiés, présentations à EMOIS 2024, au meetup SNDS (janvier 2026) et aux Journées de l'open source de l'Insee (juin 2026) (références en section 11).

***

## 4. DONNÉES MOBILISÉES

### 4.1 Description du périmètre de données nécessaire au développement et à la validation de(s) algorithme(s), programme(s) ou outils concerné(s)

#### Périmètre de la base principale du SNDS

Expression de besoin jointe (annexe 4 : `annexes/[AMI BOAS #11] Annexe 4 - EDB_SNDS - sndsTools.docx`). **Aucune extraction** n'est demandée à la Cnam : sndsTools s'exécute sur les données du portail de la Cnam et/ou de la copie de la base principale hébergée par la PDS. Aucune population d'intérêt ni population témoin n'est à constituer.

#### Description des données requises

* **DCIR** : `ER_PRS_F`, `ER_PHA_F`, `ER_UCD_F`, actes CCAM, biologie, référentiels `IR_BEN_R` et `IR_IMB_R`.
* **PMSI MCO, HAD, SMR, RIM-P** : séjours, diagnostics, actes, consultations externes, médicaments en sus.
* **Causes de décès**.

#### Population ciblée

Aucune : l'outil couvre tous les bénéficiaires, tous régimes confondus. Les cinq cas d'usage servent à la validation, chacun dans le cadre de ses propres autorisations.

#### Profondeur historique

DCIR courant et archives (plus de 10 ans). PMSI depuis 2009 au minimum, avec un objectif d'extension antérieure.

### 4.2 Si applicable, description des données nécessaires issues d'autres sources le cas échéant

Sans objet : le projet porte exclusivement sur la base principale du SNDS.

#### Description des modalités d'appariement de données le cas échéant

Sans objet : aucun appariement.

#### Identification des limites, risques et enjeux associés à la mobilisation des données

* **Périmètre de la copie PDS encore inconnu** (tables, années, moteur) : échanges en amont avec la PDS. L'indépendance vis-à-vis du moteur limite le coût d'adaptation.
* **Écarts de schéma entre plateformes** : tests automatisés sur plusieurs moteurs, documentation de chaque écart.
* **Données synthétiques** : elles valident la logique des requêtes, pas les volumes, vérifiés sur données réelles.
* **Qualité des données** (régularisations, doublons, changements de codage) : filtres documentés et validés par le DIM du GHICL.
* **Confidentialité** : aucune donnée individuelle ne sort des plateformes.

***

## 5. FAISABILITÉ ET RÉALISME TECHNIQUE

### Calendrier du projet

Deux étapes de financement (annexe 3 : `annexes/[AMI BOAS #11] Annexe 3 - Annexe financière - sndsTools.xlsx`). **M0 = signature de la convention.** 20 mois : 4 mois de recrutement au plus, 13 mois de travail des personnes recrutées, 3 mois de marge.

| Période | Phase | Jalons |
| --- | --- | --- |
| **Avant M0** (hors financement) | Préparation | Fiches de poste diffusées dès l'annonce des lauréats. Demande d'accès à la copie PDS. |
| **Étape 1 — M0–M11** (05/2027 – 03/2028) | Phase préparatoire puis développement | **M0–M4** : recrutements, passage sous licence MIT s'il n'est pas fait avant, miroir GitLab BOAS. **M4–M7** : embarquement, comité de pilotage, feuille de route publique. **M7–M11** : **v0.4** (HAD, CCAM, affichage SQL), cas d'usage ICM et GHICL documentés, 1 sprint, 1 formation. |
| **Étape 2 — M11–M20** (04/2028 – 12/2028) | Phase d'étude et de publication des résultats | **M11–M15** : **v0.5** (copie PDS et CASD, première version Python, biologie, médicaments en sus, RIM-P, extractions pour Easy-SNDS), 2 sprints, 1 formation. **M15–M17** : **v0.6** (fonctions de ciblage), 1 sprint, article logiciel, plan de pérennisation. **M17–M20** : marge, rapport final et attestation de mise en open source. |

### Risques anticipés et limites du projet

**Limite** : sndsTools couvre la primo-extraction et n'impose pas de schéma d'analyse.

**Risques et mitigation** :

* **Capacité de développement limitée (0,5 ETP financé)** : d'autres ingénieurs de l'Inria (Soda, Aramis), en plus de l'ingénieur·e référent·e, contribuent au code et continueront à porter le projet.
* **Essoufflement après le financement** : gouvernance élargie, maintenance partagée et rapprochement avec le programme Apollo d'Inria (cf. section 7).
* **Inadéquation aux besoins** : priorités fixées par des utilisateurs réguliers du SNDS (comité de pilotage, tickets, ateliers).
* **Divergence entre plateformes** : tests sur plusieurs moteurs, échanges en amont avec la PDS.
* **Complexification du code** : revue systématique, conventions de code, cohérence technique suivie par le développeur et l'ingénieur·e référent·e.
* **Changement de licence** : accord des principaux contributeurs déjà collecté lors de la dernière soumission. Nouveaux contributeurs à prévenir.
* **Recrutement sur un contrat court (13 mois)** : fiches de poste diffusées dès l'annonce des lauréats via les réseaux des partenaires. 4 mois sont prévus pour recruter et 3 mois de marge.

### Description des démarches en cours ou à venir pour accéder aux données

* **Données synthétiques** pour le développement courant : aucune démarche.
* **Données réelles** : accès permanents des partenaires (Inria, ICM, Insee, GHICL **[TODO Aymeric : confirmer l'accès permanent du GHICL]**), sous la responsabilité de leurs responsables de traitement, et projets déjà autorisés.
* **Copie PDS** : accès à organiser avec la PDS (cf. section 6). [TODO Thomas N. : Est-ce qu'on a un porteur du projet qui a accès à la PDS? Aramis oui il me semble mais à confirmer.]
* Pas de démarche CESREES ni CNIL : pas d'étude sur une population, pas d'extraction.

### Budget

Le financement couvre uniquement le **personnel** de deux recrutements à l'Inria et les **frais de gestion**. Sprints, formations et déplacements sont pris en charge par les partenaires ou la PDS.

| Poste | Profil | TJM (1) | Jours | Montant |
| --- | --- | --- | --- | --- |
| Personnel | Product owner, 1 ETP × 13 mois | 242 € | 236 | 57 112 € |
| Personnel | Développeur·se R (ingénieur·e de recherche Inria), 0,5 ETP × 13 mois | 220 € | 118 | 25 960 € |
| **Sous-total personnel** | | | | **83 072 €** |
| Coûts indirects | Frais de gestion Inria (15 % des frais de personnel) | | | 12 461 € |
| **Total demandé** | | | | **95 533 €** |

(1) TJM = salaire annuel chargé / 218 jours, sur la base de 4 400 € chargés/mois (product owner) et 4 000 € chargés/mois à temps plein (développeur).

| Étape | Période | Product owner | Développeur | Frais de gestion | Total |
| --- | --- | --- | --- | --- | --- |
| Étape 1 — Socle et premières extensions | M0–M11 (personnel M4–M11) | 127 j — 30 734 € | 64 j — 14 080 € | 6 722 € | 51 536 € |
| Étape 2 — Multi-plateformes, ciblage et pérennisation | M11–M20 (personnel M11–M17) | 109 j — 26 378 € | 54 j — 11 880 € | 5 739 € | 43 997 € |
| **Total** | **20 mois (13 mois de personnel)** | **57 112 €** | **25 960 €** | **12 461 €** | **95 533 €** |

Rétention de 20 % par étape (19 107 €), versée après la mise en open source. Toutes les dépenses sont postérieures à la signature de la convention. Aucun besoin particulier de calcul ou de stockage.

### Modalités de financement du projet

* **Subvention AMI BOAS** : 95 533 €.
* **Apports en nature des partenaires** (acquis) : temps des chercheurs et ingénieurs (cf. annexe 2), salles, déplacements.
* Aucun autre financement public sur ces dépenses, qui ne recoupent pas les projets financés des partenaires (SeqNDS / OpenSNDS2vec, FHU NeuroVasc2030).

***

## 6. ACCOMPAGNEMENT DEMANDÉ À LA PLATEFORME DES DONNÉES DE SANTÉ

* **Plateforme technologique de la PDS** : oui, pour porter sndsTools sur la copie de la base principale. Le développement courant se fait sur données synthétiques.
* **Outils dans l'espace projet** : R (RStudio, `dplyr`, `dbplyr`, `sparklyr`, `duckdb`), Python (Jupyter, `pyspark`), accès Git.
* **Calcul et stockage** : capacité standard.
* **Cadrage et mise en relation** : accès à la copie PDS, Cnam (mises à jour du paquet sur le portail), ReDSiam (algorithmes de ciblage), autres lauréats BOAS sur la base principale.
* **Données** : information en amont sur le schéma et l'environnement de la copie PDS.
* **Experts** : appui open source d'animation, miroir vers le GitLab BOAS.
* **Valorisation** : salles à PariSanté Campus pour les sprints, relais sur le forum d'entraide et dans la newsletter de la PDS.

***

## 7. CARACTÈRE RÉUTILISABLE DE(S) ALGORITHME(S), PROGRAMME(S) OU OUTIL(S)

### Démonstration de la réutilisabilité des outils développés

* **Environnements variés** : le même code tourne sur Oracle (portail Cnam) et DuckDB, Spark étant prévu. Paquet R standard, sans dépendance système complexe ni conteneur, déjà installé sur le portail Cnam.
* **Interfaces standardisées** : une fonction par entrée métier, des paramètres explicites, une sortie au format d'événements de soins, directement utilisable en aval (schémas pivots, modèles, analyses).
* **Modularité** : chaque fonction est indépendante. Les briques (identifiants, filtres qualité, extractions) sont réutilisables, notamment comme socle des algorithmes de la BOAS.

### Modalités de mise à disposition en open source (documentation, conditions d'usage)

* **Licence** : aujourd'hui **EUPL v1.2**. Passage prévu sous **licence MIT** avec l'accord des contributeurs (une dizaine). **[TODO : en attente de l'accord des contributeurs.]**
* Code ouvert depuis l'origine sur GitHub, revue publique, décisions tracées dans les tickets.
* Miroir vers le GitLab BOAS de la PDS et référencement dans la BOAS.
* Documentation, données synthétiques (`synthetic_snds`) et article logiciel en accès ouvert.

### Éléments de réflexion sur la pérennisation et la mise à jour de l'algorithme et/outil au-delà du projet

* **Gouvernance** : comité de pilotage ouvert, feuille de route publique revue tous les six mois.
* **Maintenance partagée** entre institutions utilisatrices, préparée dès M15, avec l'ingénieur·e référent·e Inria pour la continuité technique. Objectif : au moins trois institutions utilisent sndsTools en routine.
* **Programme Apollo d'Inria** (https://apollo.inria.fr/) : il accompagne des logiciels issus de la recherche publique au service des politiques publiques pour les maintenir dans la durée. L'équipe l'a déjà contacté. Il s'est montré favorable à soutenir sndsTools dans un second temps, une fois les personnes recrutées.
* **Évolutions du SNDS** : changements de schéma et de nomenclatures (CIM-10, CCAM, ATC) gérés par des fonctions et des tests dédiés. Les listes de codes sont des paramètres.
* **Retours de terrain** : tickets, forum, point mensuel. Les scripts des cas d'usage détectent les régressions.

***

## 8. INTÉGRATION DU PROJET DANS UNE DÉMARCHE OPEN SOURCE

### Open Science

☑ Engagement de principe au partage des outils et programmes en open source à l'issue du projet.

### Expérience Open Source

* Dépôt : https://github.com/SNDStoolers/sndsTools (depuis juin 2024, EUPL v1.2, passage sous MIT prévu).
* Environ 10 contributeurs de 6 institutions, plus de 85 tickets et 45 pull requests.
* Soda (Inria) développe des logiciels libres utilisés à grande échelle : scikit-learn, skrub.
* L'Insee promeut l'open source dans la statistique publique (SSP Cloud, SSP Hub, Journées de l'open source).
* Miroir souhaité vers le GitLab BOAS de la PDS.

***

## 9. CONTEXTE DE LA SOUMISSION

**Soumission antérieure** : vague 8 de l'AMI BOAS (avril 2025), portée par la HAS, non retenue à la présélection. Le comité a reconnu l'intérêt du projet pour faciliter l'usage du SNDS avec R, mais a émis deux réserves.

**Réserve 1 — Bénéfices attendus : redondance avec des ressources ouvertes, comme la cartographie des pathologies de la Cnam.**

* **Des outils différents** : la cartographie est un programme monolithique, qui calcule d'un bloc l'ensemble des pathologies pour l'ensemble de la population selon les définitions de la Cnam et se configure difficilement. sndsTools fournit des briques d'extraction modulaires et paramétrables, en amont de toute étude, qu'elle porte sur une pathologie de la cartographie ou non (indemnités journalières, parcours, expositions…).
* **Complémentaires** : une étude qui a besoin des définitions de la cartographie peut l'utiliser telle quelle. sndsTools sert les études qui demandent des définitions sur mesure. Les fonctions de ciblage du projet porteront d'abord sur les cas d'usage des partenaires, puis sur les algorithmes évalués par le ReDSiam.
* **Un besoin non couvert** : la version R de la cartographie n'est plus mise à jour depuis mars 2025. Les outils d'extraction maintenus sont en SAS (langage peu modulaire) et limités au portail. Aucun ne tourne sur la copie PDS.
* **Un besoin démontré** : quatre équipes utilisatrices et une installation par la Cnam sur son portail.

**Réserve 2 — Caractère réutilisable : des macros préconfigurées risquent de devenir complexes et difficiles à adapter.**

* **Pas de macros monolithiques** : des fonctions courtes, une par entrée métier, avec des paramètres explicites et une sortie simple.
* **Deux couches** : sndsTools se limite à la primo-extraction commune à toutes les études. Chaque discipline construit son schéma d'analyse au-dessus.
* **Une complexité maîtrisée** : revue de code, tests, versions sémantiques, gouvernance écrite. Priorisation par le product owner, cohérence technique par l'ingénieur·e référent·e.
* **Une adaptabilité démontrée** : neurologie (Aramis), pharmaco-épidémiologie (Cephepi), statistique publique (Drees, Insee). Le projet ajoute la cardiologie (GHICL) et le risque cardiovasculaire (CREST).

**Évolutions depuis** :

* **Nouveaux utilisateurs** : Cephepi (AP-HP) et Insee.
* **Nouveaux contributeurs** : Drees et Dares.
* **Installation sur le portail Cnam** (novembre 2026), qui ouvre l'outil à tous ses utilisateurs.
* **Un projet resté actif grâce aux bénévoles** : quatre versions en 2026, de nouvelles extractions, des guides enrichis.
* **Un consortium renforcé**, porté par l'Inria.

**Pourquoi maintenant** : l'outil fonctionne. Il faut désormais élargir la base d'utilisateurs et adapter les choix de conception à leurs retours. Ce travail ne peut plus reposer sur des bénévoles : il demande du temps plein, d'où les deux recrutements.

☑ Attestation sur l'honneur (contrôle des données, analyses et chiffrages, responsabilité du contenu).

***

## 10. COMMUNICATION SUR LE PROJET

* Fiche projet jointe (annexe 1 : `annexes/[AMI BOAS #11] Annexe 1 - Fiche projet - sndsTools.docx`).
* ☑ Engagement de principe à la communication conjointe avec la PDS.
* Mention « Ce projet a été soutenu par la PDS dans le cadre de sa mission de soutien à l'innovation » dans toutes les communications et publications.

***

## 11. PIÈCES JUSTIFICATIVES

* [x] Annexe 1 — Fiche description du projet : `annexes/[AMI BOAS #11] Annexe 1 - Fiche projet - sndsTools.docx`
* [x] Annexe 2 — Présentation de l'équipe : `annexes/[AMI BOAS #11] Annexe 2 - Présentation d'équipe - sndsTools.docx` (copie lisible en fin de document)
* [x] Annexe 3 — Projection financière : `annexes/[AMI BOAS #11] Annexe 3 - Annexe financière - sndsTools.xlsx`
* [x] Annexe 4 — Expression de besoins SNDS : `annexes/[AMI BOAS #11] Annexe 4 - EDB_SNDS - sndsTools.docx`
* [ ] Lettres d'intention : chef de file (Inria) et, si possible, chaque partenaire
* [x] Autres pièces : tableau des projets similaires, historique de la communauté, références (ci-dessous)

### Projets similaires

| Projet | Organisme de rattachement | Code ouvert | Maintenu activement (commits < 3 mois) | Langage | Moteur BDD | Contact |
| --- | --- | --- | --- | --- | --- | --- |
| **sndsTools** | Inria, Institut du Cerveau, Insee, AP-HM, Drees, Dares | https://github.com/SNDStoolers/sndsTools | oui | R (portage Python prévu) | Oracle (portail Cnam), DuckDB (Parquet, CSV), Spark (prévu) | Matthieu Doutreligne|
| Outils_SNDS | [Drugs-Safe-R](https://drugssafer.fr/), Bordeaux Population Health | https://gitlab.com/Drugs-Safe-R/Outils_SNDS | oui | SAS | Oracle (portail Cnam) | |
| Easy-SNDS | EHESS - Dauphine-PSL - Institut numérique en société | https://gitlab.com/easy_snds | oui | SAS | Oracle (portail Cnam) | Raphaël Fourchault |
| combicancer | Institut Curie, Health Data Hub | https://gitlab.com/healthdatahub/boas/institut-curie/combicancer | non (dernier commit le 15/01/2026) | Python (PySpark, notebooks Jupyter) | Spark (Hive, Parquet sur Azure) | |
| pysnds | Aix-Marseille Université (SESSTIM) | https://github.com/GuyomardMarie/pysnds/ | non (dernier commit le 11/12/2025) | Python / SQL | Spark (PySpark) | |
| Cartographie des pathologies en R | Cnam | https://gitlab.com/healthdatahub/boas/cnam/cartographie-des-pathologies/ | non (dernier commit le 31/03/2025) | R | Portail Cnam (rfcommun) | Victor Bret |
| sndskit | Epiconcept (société logicielle) | https://github.com/Epiconcept-Paris/sndskit | non (dernier commit le 30/09/2024) | Python (pandas) | Aucun (fichiers plats, plateforme HDH) | |
| Scalpel | Cnam, École polytechnique | https://github.com/X-DataInitiative/SCALPEL-Flattening | non (dernier commit le 10/09/2020) | Scala | Spark (Parquet) | |

### Historique de la communauté

* **Avril 2024** : atelier R-SNDS au congrès EMOIS, qui formalise le besoin.
* **Juin 2024** : création du dépôt GitHub.
* **Avril 2025** : candidature à la vague 8 de l'AMI BOAS, portée par la HAS.
* **Janvier 2026** : présentation au meetup SNDS de l'Institut du Cerveau.
* **Juin 2026** : présentation à la Drees (4 juin) et atelier aux Journées de l'open source de l'Insee (16 juin).
* **Février à septembre 2026** : quatre versions publiées.
* **Novembre 2026** : installation sur le portail SNDS de la Cnam.
* **Mars 2027 (prévu)** : atelier sndsTools au congrès EMOIS 2027 (1h30).

### Références

* Dépôt : https://github.com/SNDStoolers/sndsTools
* Documentation : https://sndstoolers.github.io/sndsTools/
* Tutoriel AVC : https://sndstoolers.github.io/sndsTools/articles/tutoriel_avc.html
* Gouvernance : https://sndstoolers.github.io/sndsTools/articles/gouvernance.html
* Contribuer : https://sndstoolers.github.io/sndsTools/articles/contribuer.html
* Compte rendu de l'atelier EMOIS 2024 : https://entraide.health-data-hub.fr/t/compte-rendu-de-latelier-r-snds-tenu-au-congres-emois-2024/2071
* Meetup SNDS à l'ICM (26/01/2026) : https://info.m2dou.fr/_static/files/presentations/2026-01-26_sndsTools_ICM.pdf
* Journées de l'open source de l'Insee (16/06/2026) : https://ssphub.netlify.app/talk/2026-06-jdos/
* Aguilhon L, Guinebretière O, Calonge Q, Nedelec T. Reconciling methods for identifying Parkinson's disease patients in the French national health insurance database (SNDS). *Journal of Epidemiology and Population Health* 2026;74:203462. doi:10.1016/j.jeph.2026.203462

***

## 12. PROTECTION DES DONNÉES PERSONNELLES

Information à transmettre aux collaborateurs dont les données sont communiquées à la PDS (annexe 2).

***
***

# Annexe 2 — Présentation de l'équipe

*Fichier déposé : `annexes/[AMI BOAS #11] Annexe 2 - Présentation d'équipe - sndsTools.docx`. Copie lisible pour les membres de l'équipe. Le fichier Word est généré à partir de cette section.*

**NOM DU PROJET** : sndsTools

## Liste de l'ensemble des partenaires associés au projet

| Entité | Statut juridique | Rôle sur le projet |
| --- | --- | --- |
| **Inria — équipe-projet Soda (Saclay)** | EPST | **Mandataire, chef de file du projet** : gestion du financement, hébergement et encadrement des recrutements, ingénieur·e référent·e, cas d'usage AVC. Rôle RGPD : responsable de traitement (RT) |
| Institut du Cerveau (ICM) — équipe Aramis (Inria, Inserm, AP-HP) | Fondation reconnue d'utilité publique | Partenaire : berceau du projet, cas d'usage neurologie. Rôle RGPD : RT de ses propres traitements |
| GHICL — Groupement des Hôpitaux de l'Institut Catholique de Lille | Établissement privé à but non lucratif | Partenaire : expertise PMSI (DIM), cas d'usage cardiologie. Rôle RGPD : RT de ses propres traitements |
| CREST (ENSAE / IP Paris) | UMR | Partenaire : statistique, SNDS à grande échelle, CASD. Rôle RGPD : RT de ses propres traitements |
| Insee | Direction générale du ministère de l'Économie et des Finances | Partenaire : maintenance principale du paquet, lien avec la statistique publique. Rôle RGPD : RT de ses propres traitements |

## Présentation détaillée des participants au projet

*Expertise, savoir-faire, références et publications clés de l'équipe en lien avec l'objet du projet.*

**Inria — équipe Soda (chef de file)**. Soda (dirigée par Gaël Varoquaux) développe des méthodes d'apprentissage statistique et d'inférence causale pour les données de santé, et des logiciels libres utilisés à grande échelle (scikit-learn, skrub). Elle travaille sur le SNDS avec le Lab Santé de la Drees (SeqNDS / OpenSNDS2vec, soutenu par la PDS) et sur l'entrepôt de l'AP-HP. *Apport* : **portage administratif et financier, hébergement et encadrement des personnes recrutées**, pratiques du logiciel libre, cas d'usage AVC et trajectoires de soins (FHU NeuroVasc2030). Co-organisation du meetup SNDS depuis janvier 2026.

**Institut du Cerveau — équipe Aramis**. Équipe commune Inria, Inserm, AP-HP et Institut du Cerveau (Pitié-Salpêtrière), spécialisée en science des données et IA pour la neurologie. Thomas Nedelec y dirige un groupe sur les données de santé de routine (SNDS, données hospitalières). *Apport* : **sndsTools est né à l'ICM** (Antoine Belloir, Marc Dibling, Léa Aguilhon). Cas d'usage en neurologie : maladie de Parkinson, sclérose en plaques, SLA, maladie de Huntington, marqueurs précoces de la maladie d'Alzheimer. Co-organisation du meetup SNDS.

**GHICL — Groupement des Hôpitaux de l'Institut Catholique de Lille**. Hôpitaux Saint Philibert (Lomme) et Saint Vincent de Paul (Lille), clinique Sainte Marie (Cambrai), associés à l'Université Catholique de Lille. *Apport* : le **DIM** apporte l'expertise du codage PMSI pour valider les extractions (MCO, SMR, HAD) et documenter les filtres qualité. Le **service de cardiologie** apporte le cas d'usage de la fibrillation atriale et un regard de clinicien. **Premier établissement hors CHU** à rejoindre le projet.

**CREST (ENSAE, Institut Polytechnique de Paris)**. Laboratoire d'économie, de statistique, de sociologie et de finance. *Apport* : traitement du SNDS à grande échelle (10 ans d'historique, prédiction de la mort subite avec l'Inserm U970), séries temporelles de parcours de soins, **expérience du CASD** pour l'objectif multi-plateformes. Younès Youssfi co-organise le meetup SNDS.

**Insee**. Acteur de l'open source dans la statistique publique (SSP Cloud, SSP Hub, Journées de l'open source). *Apport* : Matthieu Doutreligne est le mainteneur principal du paquet (environ la moitié des contributions) : revue de code, publication des versions, embarquement des personnes recrutées, conseil technique. L'Insee fait le lien avec la statistique publique (Drees, Dares), dont plusieurs contributeurs ont rejoint le projet en juin 2026.


[TODO : est-ce qu'on met dans la partie financé juste Inria (Soda + aramis) et le reste on passe en collaborateurs non financés : un peu dommage car on met en avant des cas d'usage multi-partenaires mais plus logique pour la partie financement]

| Prénom NOM | Intitulé du poste | Structure de rattachement | Activités au sein du projet | Domaine d'expertise | % mobilisation envisagé dans le projet (par rapport au temps total de travail) |
| --- | --- | --- | --- | --- | --- |
| **Judith ABÉCASSIS** | Chargée de recherche (ISFP) Inria, investigatrice principale | Inria — équipe Soda (Saclay) | **Responsable scientifique du projet (chef de file)**, encadrement des recrutements, revue méthodologique, cas d'usage AVC | Inférence causale, apprentissage statistique sur données observationnelles (AP-HP, SNDS), modèles de fondation pour les parcours de soins (SeqNDS / OpenSNDS2vec), FHU NeuroVasc2030 | 5 % |
| **TODO : À désigner** | **Ingénieur·e référent·e Inria** (ingénieur·e de recherche permanent·e) | Inria — équipe Soda ou équipe Aramis | Encadrement technique du développeur, revue de code, pratiques logicielles de l'Inria, continuité technique après le projet | Génie logiciel scientifique, R et/ou Python, maintenance de logiciels open source | 5 % |
| **Thomas NEDELEC** | Chercheur principal (HDR 2026), responsable du groupe « données de santé de routine » | Institut du Cerveau — équipe Aramis (Inria, Inserm, AP-HP) | Co-coordination scientifique, cas d'usage neurologie | Mathématiques appliquées, épidémiologie des maladies neurodégénératives sur le SNDS, nombreuses études SNDS (psychotropes et Alzheimer, signes de la maladie d'Alzheimer 15 ans avant le diagnostic) | 5 % |
| **Matthieu DOUTRELIGNE** | Ingénieur en chef de la statistique, de l'économie et de la donnée  | Insee | Mainteneur principal, revue de code, publication des versions, embarquement des recrutés, animation des sprints | Expert du SNDS (DCIR, PMSI) et de R/Python, contributeur à Scalpel | 5 % |
| **Aymeric MENET** | Cardiologue rythmologue, MCU-PH | GHICL — Hôpital Saint Philibert (Lomme), Université Catholique de Lille (laboratoire ETHICS) | Cas d'usage cardiologie, validation clinique des extractions | Rythmologie interventionnelle (ablation de la fibrillation atriale, resynchronisation), IA et ECG en médecine générale | 2 % |
| **Louis ROUSSELET** | Médecin de santé publique, PH, responsable du DIM | GHICL — Département d'information médicale | Validation des fonctions PMSI, documentation des règles de codage et des filtres qualité | Information médicale et codage PMSI, santé publique, automatisation du codage | 2 % |
| **Younès YOUSSFI** | Chercheur affilié au CREST | CREST (ENSAE, IP Paris) | Méthodes statistiques, portage multi-plateformes (CASD), cas d'usage cardiovasculaire | Statistique bayésienne, séries temporelles de dossiers de santé, inférence causale, SNDS à grande échelle (thèse sur la mort subite avec l'Inserm U970) | 2 % |
| **À recruter** | **Product owner** (profil « métier SNDS ») | Inria — Soda | Priorisation des besoins, feuille de route, animation de la communauté (sprints, formations, comité de pilotage), documentation métier et tutoriels, lien avec le ReDSiam, la Cnam et la PDS | Études sur la base principale du SNDS (épidémiologie, statistique), communication, gestion de projet open source | 100 % (1 ETP × 13 mois) |
| **À recruter** | **Développeur·se R** (ingénieur·e de recherche) | Inria — Soda | Nouvelles fonctions, tests et intégration continue, portage multi-plateformes, revue de code, accueil des contributeurs | R (dplyr/dbplyr, paquets, tests), SQL, Spark/sparklyr appréciés, git, connaissance du SNDS appréciée | 50 % (0,5 ETP × 13 mois) |

**Contributeurs à titre individuel et anciens contributeurs** (non financés) : Thomas Soeiro (AP-HM), le centre de pharmaco-épidémiologie de l'AP-HP (Cephepi), l'équipe d'Emilie Sbidian **[TODO : nom de l'équipe d'Emilie Sbidian]**, et les contributeurs de la Drees, de la Dares et de l'Inria venus aux Journées de l'open source de juin 2026.
