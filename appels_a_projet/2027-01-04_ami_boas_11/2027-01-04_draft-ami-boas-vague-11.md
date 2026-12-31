**Candidature AMI BOAS #11 — sndsTools : une boîte à outils communautaire, ouverte et multi-plateformes pour exploiter la base principale du SNDS**

- Clôture : **4 janvier 2027 à 12h00**.

- Dépôt sur [demarche.numerique.gouv.fr](https://demarche.numerique.gouv.fr) (dossier n° 35983875, en brouillon). [**TODO** qui dépose : je serai pour que ce soit quelqu'un à l'Inria (porteur du projet) judith ok si besoin]

- Structure : les sections 1 à 12 reprennent celles du formulaire en ligne. Les annexes suivent les modèles de la PDS.

***

# Formulaire

*Développement, validation et sophistication d'algorithmes, de modèles d'IA, de codes sources ou d'infrastructures informatiques visant à faciliter la réutilisation des données de la base principale du SNDS*

## 1. PRÉSENTATION DU PROJET

* **Acronyme du projet** : sndsTools

* **Durée du projet (en mois)** : 22 (4 mois de recrutement au plus, 15 mois de personnel financé, 3 mois de marge et de clôture)

* **Date de début** : 01/05/2027 (estimation : signature de la convention, au plus tard 4 mois après la sélection)

* **Date de fin** : 28/02/2029

* **Plateforme de travail** : portail SNDS de la Cnam, plateforme de la PDS (copie de la base principale du SNDS). Développement et tests sur données synthétiques.

* **Structure porteuse principale du projet** : Inria, centre Inria de Saclay, équipe-projet Soda

* **Autre(s) organisation(s) associée(s) au projet** : Institut du Cerveau (équipe Aramis : Inria, Inserm, AP-HP), GHICL (Groupement des Hôpitaux de l'Institut Catholique de Lille), CREST (ENSAE, IP Paris), Insee, équipe EPILOGY (UPEC), Centre de Pharmacoepidemio de l’APHP (Cephepi) établi à la Pitié-Salpêtrière

* **Coût total du projet (€)** : 94 156 €

* **Montant de la subvention demandé à la PDS dans le cadre de l'AMI BOAS (€)** : 94 156 €

### SYNOPSIS (10 LIGNES MAXIMUM)

La base principale du SNDS est riche mais difficile à exploiter : chaque équipe réécrit ses propres programmes pour retrouver ses patients et leurs soins dans des dizaines de tables. C’est long, source d’erreurs, et les résultats sont peu comparables et peu réutilisables. sndsTools est une boîte à outils ouverte qui fait ce travail de façon fiable, documentée et identique pour tous. Elle est installée sur le portail de la Cnam depuis novembre 2026, mais ne couvre encore qu’une partie des tables. Le financement permettra de passer d’un projet bénévole à une communauté pérenne et structurée, d’étendre la couverture du SNDS et de répondre à des cas d’usage plus variés. Un·e data scientist référent·e accompagnera cinq études partenaires pour structurer les besoins communs et les bonnes pratiques, qu’un·e développeur·se implémentera. sndsTools deviendra aussi multi-plateformes (Cnam, PDS, CASD) et multi-langages (R, Python).

***

## 2. OBJECTIFS ET FINALITÉ DE(S) ALGORITHME(S), PROGRAMME(S) OU OUTIL(S) CONCERNÉ(S)

### Contexte

La base principale du SNDS couvre 99 % de la population, soit environ 68 millions de personnes. Elle réunit les soins de ville (DCIR), les séjours hospitaliers (PMSI) et les causes de décès (CépiDc). Son accès s’élargit : les organismes de recherche et les CHU disposent désormais d’un accès permanent, et de plus en plus d’utilisateurs travaillent en R (au lieu de SAS) sur le portail de la Cnam. Pourtant, la base principale du SNDS reste difficile à exploiter. Ses utilisateurs sont dispersés (Cnam, EPI-PHARE, Santé publique France, Drees, Dares, HAS, ARS, URC, Inria, Inserm, CNRS, Irdes…) et partagent peu d’outils et de bonnes pratiques.

En 2027, la PDS accueillera une copie de la base principale du SNDS, permettant un nouvel élargissement de l'accès à ces données. Cependant, une même étude pouvant être menée sur le portail de la Cnam, sur la PDS ou sur le CASD, la dispersion actuelle des pratiques risque de s'accentuer. Il devient essentiel que les briques élémentaires communes à la majorité des études épidémiologiques utilisant la base principale du SNDS fonctionnent de la même façon, indépendamment du portail.

### Question de recherche (Problématique médicale et / ou technique)

Toute étude sur le SNDS commence par la même étape : identifier, dans les tables brutes, les patients concernés par la pathologie d’intérêt ainsi que les soins pertinents pour l’analyse (délivrances de médicaments, consultations, hospitalisations, ALD, décès…). Cette étape, appelée "extraction", représente souvent plus de la moitié du temps d’une étude. Les pratiques actuelles ont quatre limites :

* **Des scripts réécrits par chaque équipe** (SAS, R, python), rarement partagés. Les solutions les plus abouties sont souvent écrites d'un seul bloc et peu modulaires, ce qui rend difficile leur adaptation à un nouvel usage. La multiplication de code couvrant le même périmètre, l'absence de relecture et de réutilisation induisent une perte de temps et un risque accru d'erreurs.
* **Manque de standards en code** : Les bonnes pratiques sont bien documentées, notamment par le ReDSiam et la documentation collaborative de la PDS, mais sous forme de texte : chaque équipe doit les retraduire elle-même dans ses programmes. En pratique, certaines sont oubliées ou appliquées différemment : écarter les lignes de majoration en pharmacie et les régularisations du DCIR, exclure les séjours hospitaliers en erreur ou en doublon, ne pas compter deux fois l’activité des hôpitaux publics présente à la fois dans le DCIR et le PMSI, rattacher à un même patient ses différents identifiants. Le choix des dates (date des soins ou date de remboursement) varie aussi d’une équipe à l’autre, parfois sans base scientifique.
* **Une barrière à l'entrée** élevée pour les nouveaux utilisateurs (internes, doctorants, statisticiens) face à une structure comprenant des dizaines de tables, et de règles à connaître.
* **Des outils liés à une seule plateforme,** selon les choix techniques de l'infrastructure de base de données sous-jacente : SAS/Oracle pour le portail Cnam, ou Spark sur la PDS.

Notre objectif est de rendre l'étape d'extraction fiable, rapide, reproductible et identique d’une plateforme à l’autre. Ainsi, les épidémiologistes et data scientists pourront rapidement extraire des données prêtes pour l’analyse, sans rentrer dans les détails techniques.

### Objectifs de(s) algorithme(s), programme(s) ou outils concerné(s) et finalités opérationnelles

1. **Mettre à disposition des fonctions d'extraction couvrant la majeure partie des besoins des études menées à partir de la base principale du SNDS.** sndsTools ne traite aujourd’hui qu’une partie des tables de la base principale. Le projet ajoutera les actes techniques (CCAM), l’hospitalisation à domicile, la psychiatrie, la biologie, les médicaments onéreux facturés en sus, tout en complétant les règles de qualité associées. L'outil ne couvrira pas l'exhaustivité des extractions nécessaires à toutes les études, mais l'objectif est de couvrir ce qui est commun à la grande majorité des études (objectif : 80 % permis par sndsTools, 20 %  restant à écrire pour les besoins ad hoc de l'étude).
2. **Mettre à disposition un outil généraliste, validé sur cinq études réelles et variées.** Un·e data scientist référent·e ayant des compétences en épidémiologie accompagnera cinq équipes partenaires (neurologie, AVC, cardiologie, réanimation, statistique publique) pour mener leurs études avec sndsTools. Chaque étude présentera ses besoins précis, développés en priorité, puis deviendra un tutoriel bien documenté réutilisable par d’autres équipes. 
3. **Faire tourner le même code sur toutes les plateformes et dans plusieurs langages** : portail de la Cnam, copie de la PDS et CASD, en R et en Python.
4. **Assurer la pérennité de l’outil grâce à une communauté active.** sndsTools compte aujourd’hui une dizaine de contributeurs et une vingtaine d’utilisateurs, qui en sont satisfaits. Pour progresser, l’outil a besoin de retours plus nombreux, de coordination et d’améliorations plus régulières. L’objectif est de passer d’un projet bénévole à un outil commun, maintenu par plusieurs institutions, facile à prendre en main, et répondant aux besoins d'une communauté plus large.

Finalité opérationnelle : à la fin du projet, les cinq cas d’usage ci-dessous seront reproduits et documentés, chacun avec un programme qui n’utilisera que les briques d'extraction de sndsTools. Ils montreront qu’un seul outil commun peut servir des disciplines très différentes : neurologie, cardiologie, réanimation, épidémiologie et statistique publique.



Par ailleurs, ce travail d'adoption permettra d'alimenter la réflexion concernant les formats simplifiés d'analyse. Plusieurs formats d'analyse ont été proposés pour réduire la complexité des dizaines de tables des données brutes : SNDS2table pour des usages orientés par l'intelligence artificielle et centrés sur le patient, easySNDS pour des analyses médico-économiques en sciences sociales, plusieurs initiatives vers le format OMOP, un standard international, mais qui nécessite de supprimer des informations présentes initialement dans les données. Il apparaît peu probable qu'un seul format couvre tous les usages. En revanche, chacun de ces formats nécessite, et redéveloppe pour ses propres besoins, des étapes similaires d'extraction. Selon les retours de la communauté, SNDStools ajoutera une étape d'intégration vers certains de ces formats, à la suite de ses étapes modulaires d'extraction. Cette convergence s'appuiera notamment sur des discussions actives avec les équipes de SNDS2table et easySNDS.



### Intérêt de(s) algorithme(s), programme(s) ou outils concerné(s) proposé(s)

sndsTools propose un socle commun pour l’étape nécessaire à toute étude sur le SNDS : la sélection des patients et l’extraction de leurs soins. Il est déjà utilisé par l’équipe Aramis (Institut du Cerveau), la Drees, l’Insee et le centre de pharmaco-épidémiologie de l’AP-HP (Cephepi). Depuis novembre 2026, il est installé sur le portail SNDS de la Cnam et à la disposition de tous ses utilisateurs. La dernière version publiée du code a été téléchargée 57 fois depuis septembre 2026, ce qui témoigne de l'intérêt pour ce type d'outil.

Pour les chercheurs et chargés d’études avec qui nous avons échangé, sndsTools réduit fortement le temps consacré à l’extraction, qui représente souvent plus de la moitié du temps d’une étude. Il limite aussi les erreurs grâce à des règles de qualité documentées et testées. Enfin, la prise en main des données devient plus aisée pour les nouveaux utilisateurs, notamment grâce à des tutoriels sur des données synthétiques avant l'accès aux données réelles.\
Pour les institutions, il permet de mutualiser les développements que chaque équipe refait aujourd’hui seule. Le même code fonctionne sur le portail de la Cnam et fonctionnera sur la PDS et au CASD, ce qui évite de le réécrire pour chaque plateforme. Il facilite aussi la formation des profils juniors.\
Pour la santé publique, il rend les études plus reproductibles et plus comparables. Il traduit en code dans un seul outil unifié, les bonnes pratiques décrites par la documentation collaborative du SNDS, ce qui en facilite la diffusion. Enfin, il accélère le passage de la question de recherche aux résultats.

Son intérêt sera démontré sur cinq cas d’usage portés par les partenaires, dans des domaines volontairement variés. Ils ont été choisis parce que chaque équipe dispose déjà de résultats obtenus avec ses propres programmes. C’est une chance rare pour un outil logiciel : sndsTools pourra être validé contre une référence connue, et chaque écart sera analysé, soit pour corriger l’outil, soit pour documenter une différence de méthode. Ces cas d’usage servent aussi de banc d’essai : chacun mobilise des tables, des règles ou des plateformes que sndsTools ne couvre pas encore. À l’issue du projet, des programmes aujourd’hui propres à chaque équipe deviendront des tutoriels ouverts et des fonctions réutilisables par toute la communauté, et les partenaires mèneront leurs prochaines études directement avec sndsTools.

* En neurologie, l’Institut du Cerveau étudiera l’incidence et la prévalence de la maladie de Parkinson, de la sclérose en plaques et de la SLA.
* L’équipe Soda d’Inria constituera des cohortes de patients ayant fait un AVC et décrira leurs parcours de soins. 
* En cardiologie, le GHICL repérera la fibrillation atriale à partir des ALD, des diagnostics hospitaliers, des actes d’ablation ou de cardioversion et des traitements, en traduisant dans sndsTools son algorithme SAS. 
* Le CREST repérera les séjours en soins critiques, les marqueurs de gravité et de suppléance, les arrêts cardiaques et leur prise en charge, ainsi que le devenir des patients après la sortie, sur la plateforme de la PDS et / ou au CASD. 
* Enfin, l’Insee, avec la Drees, chiffrera les indemnités journalières par nature et par durée, et les reliera aux pathologies de la cartographie de la Cnam.



Au-delà des développements couverts par cet appel à projet, SndsTools est aussi un paradigme qui pourra exprimer via une seule librairie traduite en deux langages (R et python) les algorithmes de ciblage, notamment ceux déjà recensés dans la BOAS et le ReDSiam. Actuellement, chacune requiert une installation et une logique d'utilisation qui lui est propre. L'adoption de sndsTools par la communauté permettrait une transition vers une implémentation unifiée et agnostique de la plateforme d’exécution.

***

## 3. PRÉSENTATION DE LA DÉMARCHE

### Développement de(s) algorithme(s) et/ou sophistication technique du(des) programme(s) ou outils concerné(s)

Le principe de sndsTools : une fonction par « entrée métier » (médicaments, consultations, séjours, ALD, décès…), avec des paramètres explicites (période, codes ATC/CIP13/CIM-10, bénéficiaires). L'outil construit la requête et consulte les bonnes tables, applique des filtres qualité documentés et référencés, et renvoie une table standardisée. Les règles sont déterministes, donc la même requête fournit toujours le même résultat, et ce, quel que soit le moteur (Oracle, DuckDB (y compris sur des fichiers Parquet ou CSV) ; le développement pour Spark est prévu).

Ce que sndsTools sait déjà faire : la version 0.3.1 (septembre 2026) extrait les consultations en ville (table ER_PRS_F), et les consultations externes à l’hôpital (table FCSTC), les délivrances de médicaments (table ER_PHA_F), y compris en UCD, rétrocession et accès précoces (table ER_UCD_F), les ALD (table IR_IMB_R), les séjours en MCO (médecine, chirurgie, obstétrique) et en SMR (Soins médicaux et de réadaptation), les causes de décès et les indemnités journalières. Elle gère les identifiants des patients (tables BEN_IDT_ANO / BEN_NIR_PSA), y compris des cas difficiles comme les jumeaux. Elle fonctionne aussi hors du portail sur des données synthétiques, pour se former et développer sans habilitation. Chaque modification du code est vérifiée par des tests automatiques. Le développement est actif et intègre régulièrement de nouvelles fonctionnalités pour suivre les besoins des utilisateurs : quatre versions ont été publiées en 2026. 

sndsTools applique des pratiques devenues incontournables en développement logiciel : elles ont fait leurs preuves dans de grands projets open source comme scikit-learn, mais restent rares dans les outils métier sur le SNDS. Des tests automatiques vérifient que chaque fonction donne toujours le résultat attendu : une modification ne peut pas changer le comportement de l’outil sans que cela soit détecté. L’intégration continue lance ces vérifications automatiquement à chaque proposition de modification, et un analyseur de code (linter) contrôle le respect de règles d’écriture communes. C’est l’équivalent, pour le code, d’un contrôle qualité systématique sur une base de données d’étude. Ces garde-fous rendent l’outil plus fiable, allègent la relecture pour l’équipe qui le maintient, et permettent à de nombreux contributeurs de travailler ensemble sans risquer d'introduire des erreurs dans l’existant.



**Améliorations et extensions prévues :** En premier lieu, le financement obtenu permettra de mener certaines extensions et améliorations déjà identifiées :

* **Nouveaux champs** : les fonctions déjà implémentées ne couvrent pas l'ensemble des tables pour des critères de sélection. Nous allons ajouter les actes CCAM (classification commune des actes médicaux) hospitaliers, HAD, psychiatrie (RIM-P), consultations externes SMR, centres de santé et cliniques, biologie (NABM), médicaments en sus, professionnels et établissements, commune de résidence harmonisée et indice de déprivation, PMSI avant 2009.
* **Qualité des données** : régularisations et déconditionnements du DCIR, déduplication des séjours, référentiel patient complet (ajout des décès consolidés), documentation publique des filtres qualité avec la référence documentaire de chacun.
* **support multi-plateformes** : support de Spark comme moteur de bases de données, en plus de Oracle et DuckDB. sndsTools sera testé sur 3 plateformes via les partenaires du projet (PDS, plateforme de la CNAM, CASD), et implémenté en Python, en plus de l'existant en R.
* **Ciblage** : fonctions de repérage des pathologies et des soins des cinq cas d'usage accompagnés lors du projet financé (maladies neurologiques, AVC, fibrillation atriale…), et plus selon la dynamique de la communauté.
* D'autres extensions seront réalisées, selon les retours utilisateurs sur des besoins non encore identifiés et les éventuelles contributions open source des utilisateurs.



Former et accompagner les utilisateurs : axe central du projet. Un outil commun n’est utile que s’il est utilisé. Le projet consacre donc une large part de son effort à la formation, menant à l'adoption et à l'amélioration (via des contributions directes, ou des retours utilisateurs pour améliorer la librairie). Aux Journées de l'open source de l'Insee (16 juin 2026), un atelier de quelques heures a produit 10 pull requests et 13 tickets, par 6 nouveaux contributeurs de la Drees, de la Dares et de l'Inria. Cet atelier a montré que l'outil peut être pris en main rapidement. Il faut maintenant transformer ces élans en communauté durable :

1. **Accueil des contributeurs** : tickets « bonne première contribution », mentorat en binôme, guide de contribution enrichi, environnement prêt à l'emploi sur données synthétiques, permettant un développement hors des contraintes des environnements sécurisés.

2. **Quatre sprints** d'une journée, accueillis par les partenaires (Paris, Lille) et en hybride, dont un adossé à EMOIS, chacun sur un champ précis.
3. **Deux formations** ouvertes et enregistrées, sur données synthétiques donc utilisables sans habilitation SNDS.

4. **Canaux d'échange** : liste de diffusion, tickets GitHub, forum d'entraide de la PDS, point mensuel ouvert.

5. **Gouvernance** : comité de pilotage avec un représentant par partenaire, ouvert aux nouvelles institutions. Feuille de route publique revue tous les trois mois.

6. **Articulation** avec Easy-SNDS et Drugs-Safe-R pour harmoniser les conventions et éviter les doublons. Avec le ReDSiam, en proposant sndsTools comme un outil d'implémentation de ses algorithmes.

7. **Valorisation** : le développement de SndsTools fera l'objet d'un article logiciel  dans une revue de santé publique à comité de lecture, ainsi que de contributions annuelles à EMOIS, et lors des meetups SNDS.

### Méthodologie d'évaluation et maintenance

Nous prévoyons plusieurs niveaux de vérification pour garantir la robustesse et la validité de SndsTools :

* **Validation interne** : 
  * tests de chaque fonction sur données synthétiques au format SNDS (tests dits unitaires) afin de vérifier que les régles implémentées fonctionnent comme attendu. Ces tests sont vérifiées automatiquement à chaque nouvelle contribution au code (intégration continue). 
  * Benchmarks de performance de vitesse d'extraction publiés (librairie dplyr de R contre SQL brut, sndsTools contre R « à la main »). 
  * Revue par les pairs du code et de la documentation à chaque contribution.
* **Validation sur le SNDS** : l'outil implémente des régles d'extraction déterministes (pas d'entraînement ni de jeu de test). La performance est mesurée par la reproduction des 5 cas d'usage et la comparaison des volumes de patients obtenus aux résultats de référence des partenaires, ou à des données publiques (rapports déjà publiés, comme celui de la cour des comptes sur l'AVC).
* **Maintenance** : versions publiées régulièrement, avec documentation des changements et journal des modifications. Processus régulier de mise à jour sur le portail Cnam (à organiser avec la Cnam). Tests dédiés aux évolutions de schéma du SNDS. La durabilité de la maintenance au-delà du financement BOAS est détaillée en section 7.



### Stratégie de validation externe

SndsTools s'appuie uniquement sur la base principale du SNDS, la notion de validation externe n'est pas définie dans ce cas.

### Documentation de(s) algorithme(s), programme(s) ou outils concerné(s)

SndsTools est actuellement disponible en R en open source, sous licence permissive BSD-3, et installé sur le portail de la CNAM. Une version Python va être développée permettant de couvrir également la PDS et le CASD.

Un site de documentation (https://sndstoolers.github.io/sndsTools/) complète ce répertoire de code et contient : la référence des fonctions, un tutoriel complet sur l'AVC, un guide de contribution, la gouvernance du projet. Chaque filtre qualité renvoie à ses sources (documentation collaborative du SNDS, guides de la Cnam, règles de codage PMSI).

L'enrichissement et la diffusion plus large de cette documentation via des formations est une des contributions prévues dans le présent projet, avec une documentation plus proche des cas d'usage, notamment en épidémiologie, ainsi que des tutoriels pour reproduire les cinq cas d'usage, et des supports de formation.

### Caractère innovant et valeur ajoutée par rapport à l'état de l'art

Nous avons identifié huit projets ouverts similaires à sndsTools (voir le tableau en annexe 6). Parmi eux, deux seulement sont activement maintenus : Outils_SNDS (Drugs-Safe-R) et Easy-SNDS (Dauphine-PSL), tous deux écrits en SAS donc conçus uniquement pour le portail de la Cnam. Les autres projets (combicancer, pysnds, cartographie des pathologies en R, sndskit, Scalpel) apportent des ressources précieuses pour des traitements précis, mais n’évoluent plus depuis plusieurs mois et n’ont pas été conçus pour une large adoption ni pour un développement communautaire. sndsTools se distingue par cette ambition : devenir un socle commun, utilisable sur toutes les plateformes, construit et maintenu collectivement.



sndsTools se distingue sur plusieurs points, originaux dans l'écosystème du SNDS :

* **Indépendant de la plateforme** : les autres outils sont liés à un seul environnement (SAS sur le portail de la Cnam, ou Spark). sndsTools passe du portail de la Cnam à la copie de la PDS ou au CASD grâce à une couche qui fait correspondre automatiquement les noms de tables et d’identifiants propres à chaque plateforme (tables annuelles ou mensuelles, identifiant `NUM_ENQ` au CASD, fichiers Parquet ou CSV).
* **Écrit en R, bientôt en Python** : R, en forte progression sur le portail de la Cnam, couvre toutes les étapes de traitement d'une étude : extraction, mise en forme, modélisation, restitution. La **version Python** touchera également les utilisateurs de la PDS.
* **Un paquet installé sur le portail de la Cnam** : les utilisateurs chargent des fonctions testées et versionnées au lieu de copier des programmes à la main.
* **Un projet communautaire** : un dépôt de code unique, des contributions relues par les pairs, une gouvernance et des décisions publiques, des contributeurs de six institutions et une documentation sans équivalent parmi les projets similaires.
* **Un socle commun** à tous les projets, pour identifier les patients répondant à des critères parfois complexes. Au-delà des cas d'usage du projet, sndsTools peut servir de langage commun pour programmer les algorithmes de ciblage déjà présents dans la BOAS ou décrits par le ReDSiam. Ces algorithmes deviendraient alors utilisables sans installation particulière, reproductibles, et portables d’une plateforme à l’autre sans adapter le code.

sndsTools est aussi **complémentaire des autres projets**. Plusieurs d’entre eux (Easy-SNDS, combicancer, scalpel) se concentrent sur la mise en forme des données pour des analyses propres à un domaine (épidémiologie, sciences sociales…) et pourraient s’appuyer sur les extractions de sndsTools. Un contact est déjà établi avec Easy-SNDS. Les règles métier des macros SAS de Drugs-Safe-R seront comparées et harmonisées à sndsTools pour constituer un socle cohérent et complet. sndsTools cherchera à se rendre compatible avec les outils existants qui le souhaitent et avec lesquels une complémentarité existe (par exemple, une utilisation séquentielle), afin d’offrir aux utilisateurs l’ensemble d'outils le plus complet possible.

**Résultats préliminaires** : quatre versions publiées en 2026, qui montrent la dynamique et la réactivité des contributeurs bénévoles ; installation sur le portail de la Cnam ; tutoriel AVC et comparatifs de performance publiés ; présentations à EMOIS 2024, au meetup SNDS (janvier 2026) et aux Journées de l'open source de l'Insee (juin 2026) (références en section 11) : 57 téléchargements à partir de github depuis septembre 2026.

***

## 4. DONNÉES MOBILISÉES

### 4.1 Description du périmètre de données nécessaire au développement et à la validation de(s) algorithme(s), programme(s) ou outils concerné(s)

#### Périmètre de la base principale du SNDS

Expression de besoin jointe (annexe 4 : `annexes/[AMI BOAS #11] Annexe 4 - EDB_SNDS - sndsTools.docx`). **Aucune extraction supplémentaire** n'est demandée à la Cnam : sndsTools s'exécute sur les données du portail de la Cnam et/ou de la copie de la base principale hébergée par la PDS. Aucune population d'intérêt ni population témoin n'est à constituer.

#### Description des données mobilisées dans le cadre de SndsTools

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

Le projet s'appuie sur deux socles de compétences. D'un côté, il requiert des développements techniques de pointe (implémentation multi-plateformes et moteurs de base de données, support de plusieurs langages, optimisation des performances de requêtage). De l'autre, il vise une diffusion auprès de publics diversifiés, parfois peu familiers de certaines notions avancées d'informatique (gestion de bases de données, développement logiciel, ...). A cette fin, des compétences en épidémiologie et/ou sciences des données, sont nécessaires, ainsi qu'un intérêt pédagogique pour délivrer des formations et rédiger des tutoriels. Nous distinguons ces deux rôles, pouvant être assurés par une seule ou deux personnes, selon les candidats rencontrés.

Le projet dure 22 mois, découpés en deux étapes de financement (annexe 3), à partir de la signature de la convention (M0) : 4 mois de recrutement au plus, 15 mois de travail des personnes recrutées, 3 mois de marge et de clôture. Les cas d’usage sont accompagnés progressivement, pour que chaque besoin repéré puisse être développé avant les cas suivants. Le mois M1 correspond à la prise de poste des personnes recrutées. 

* **Avant la convention : Préparation** : fiches de poste diffusées dès l’annonce des lauréats ; demande d’accès à la copie de la PDS.
* **Étape 1, avant M1 (05/2027 – 08/2027, 4 mois au plus) Convention et recrutement** : signature de la convention et recrutements ; intégration au GitLab BOAS. Formation de l'ensemble des équipes partenaires à sndsTools
* **Étape 1, M1–M3 (09/2027 – 11/2027) Démarrage** : prise de poste, premier comité de pilotage, feuille de route publique ; début de l’accompagnement des cas d’usage neurologie (Institut du Cerveau) et cardiologie (GHICL), avec un premier inventaire des besoins.
* **Étape 1, M4–M7 (12/2027 – 03/2028) Premiers développements** : version 0.4 (hospitalisation à domicile, actes CCAM, affichage des requêtes, premier prototype de format de sortie) ; cas d’usage neurologie et cardiologie documentés ; 1 journée de développement collectif, 1 formation.
* **Étape 2, M8–M11 (04/2028 – 07/2028) Multi-plateformes et format de travail** : version 0.5 (copie de la PDS et CASD, première version Python, biologie, médicaments en sus, psychiatrie, format de sortie stabilisé) ; cas d’usage AVC (Soda) et arrêt cardiaque (CREST) documentés ; 2 journées de développement collectif, 1 formation.
* **Étape 2, M12–M13 (08/2028 – 09/2028) Repérage des pathologies et valorisation** : version 0.6 (fonctions de repérage des pathologies des cas d'usage, et d'autres selon la dynamique en cours de projet) ; cas d’usage statistique publique (Insee, Drees) documenté ; 1 journée de développement collectif (hackathon), article, plan de pérennisation.
* **Étape 2, M14–M16 (10/2028 – 12/2028) Clôture** : marge, rapport final et attestation de mise en open source.

### Risques anticipés et limites du projet

**Limite** : sndsTools couvre la primo-extraction et n'impose pas de schéma d'analyse. Un format de travail correspondant à tous les usages est difficile à envisager. Après avoir élargi la couverture des extractions , sndsTools visera une intégration vers les schémas les plus utilisés par la communauté.

**Risques et mitigation** :

* **Capacité de développement limitée (1 ETP financé, plutôt orienté product owner)** : d'autres ingénieurs de l'Inria (Soda, Aramis), en plus de l'ingénieur·e référent·e, contribuent au code et continueront à porter le projet.

* **Essoufflement après le financement** : gouvernance élargie, maintenance partagée et rapprochement avec le programme Apollo d'Inria (cf. section 7).

* **Inadéquation aux besoins** : priorités fixées par des utilisateurs réguliers du SNDS (comité de pilotage, tickets, ateliers, point mensuel ouvert).

* **Divergence entre plateformes** : tests sur plusieurs moteurs, échanges en amont avec la PDS.

* **Complexification du code** : revue systématique, conventions de code, cohérence technique suivie par le développeur et l'ingénieur·e référent·e.

* **Recrutement sur un contrat court (15 mois)** : fiches de poste diffusées dès l'annonce des lauréats via les réseaux des partenaires. 4 mois sont prévus pour recruter et 3 mois de marge. Attractivité de l'environnement : expérience open source de l'équipe Soda est reconnue mondialement, mission d'intérêt public.

### Description des démarches en cours ou à venir pour accéder aux données

* **Données synthétiques** pour le développement courant : aucune démarche, déjà existant.

* **Données réelles** : accès permanents des partenaires (Inria, ICM, Insee), et accès ciblé du GHICL sur les données de la fibrillation atriale (avec un objectif d'accès permanent) sous la responsabilité de leurs responsables de traitement, et projets déjà autorisés.

* **Copie PDS** : accès à organiser avec la PDS (cf. section 6). Aramis et bientôt Soda ont accès à des projets sur la PDS qui permettront de tester le code.

* Pas de démarche CESREES ni CNIL à prévoir compte tenu du périmètre du projet : pas d'étude sur une population, pas d'extraction.



### Budget

Le financement couvre uniquement le **personnel** d'un recrutement à l'Inria et les **frais de gestion**. Sprints, formations et déplacements sont pris en charge par les partenaires ou la PDS.

| Poste                    | Profil                                               | TJM (1)    | Jours      | Montant      |
| ------------------------ | ---------------------------------------------------- | ---------- | ---------- | ------------ |
| Personnel                | Ingénieur·e Inria (niveau 3-4), 1 ETP × 15 mois      | 300,46 €   | 272,5      | 81 875 €     |
| **Sous-total personnel** |                                                      |            |            | **81 875 €** |
| Coûts indirects          | Frais de gestion Inria (15 % des frais de personnel) |            |            | 12 281 €     |
| **Total demandé**        |                                                      |            |            | **94 156 €** |

(1) TJM = coût annuel chargé (65 500 €) / 218 jours, arrondi à l'euro.

| Étape                                                 | Période                            | Ingénieur·e        | Frais de gestion | Total        |
| ----------------------------------------------------- | ---------------------------------- | ------------------ | ---------------- | ------------ |
| Étape 1 — Socle et premières extensions               | M0–M11 (personnel M4–M11)          | 127 j — 38 158 €   | 5 724 €          | 43 882 €     |
| Étape 2 — Multi-plateformes, ciblage et pérennisation | M11–M19 (personnel M11–M19)        | 145,5 j — 43 717 € | 6 557 €          | 50 274 €     |
| **Total**                                             | **19 mois (15 mois de personnel)** | **81 875 €**       | **12 281 €**     | **94 156 €** |

Rétention de 20 % par étape (18 831 €), versée après la mise en open source. Toutes les dépenses sont postérieures à la signature de la convention. Aucun besoin particulier de calcul ou de stockage.

### Modalités de financement du projet

* **Subvention AMI BOAS** : 94 156 €.

* **Apports en nature des partenaires** (acquis) : temps des chercheurs et ingénieurs (cf. annexe 2), salles, déplacements.

* Aucun autre financement public sur ces dépenses, qui ne recoupent pas les projets financés des partenaires (SeqNDS / OpenSNDS2vec, FHU NeuroVasc2030).

## 6. ACCOMPAGNEMENT DEMANDÉ À LA PLATEFORME DES DONNÉES DE SANTÉ

* **Plateforme technologique de la PDS** : oui, pour porter sndsTools sur la copie de la base principale. Le développement courant continuera à se faire d'abord sur données synthétiques.

* **Outils dans l'espace projet** : R (RStudio, `dplyr`, `dbplyr`, `sparklyr`, `duckdb`), Python (Jupyter, `pyspark`), accès à une forge type GitLab.

* **Calcul et stockage** : capacité standard.

* **Cadrage et mise en relation** : accès à la copie PDS, Cnam (mises à jour du paquet sur le portail), ReDSiam (algorithmes de ciblage), autres lauréats BOAS sur la base principale.

* **Données** : information en amont sur le schéma et l'environnement de la copie PDS.

* **Experts** : appui open source d'animation, miroir vers le GitLab BOAS.

* **Valorisation** : salles à PariSanté Campus pour les sprints, relais sur le forum d'entraide et dans la newsletter de la PDS.

***

## 7. CARACTÈRE RÉUTILISABLE DE(S) ALGORITHME(S), PROGRAMME(S) OU OUTIL(S)

### Démonstration de la réutilisabilité des outils développés

* **Environnements variés** : le même code tourne sur Oracle (portail Cnam) et DuckDB, Spark étant prévu (PDS). Paquet R standard, sans dépendance système complexe ni conteneur, déjà installé sur le portail Cnam.

* **Interfaces standardisées** : une fonction par entrée métier, des paramètres explicites et cohérents, une sortie au format d'événements de soins, directement utilisable en aval (transformation vers des formats simplifiés d'analyse, modèles, analyses).

* **Modularité** : chaque fonction est indépendante. Les briques (identifiants, filtres qualité, extractions) sont réutilisables, notamment comme socle des algorithmes de la BOAS.

* **Composabilité :** chaque fonction renvoie une requête non exécutée. L'utilisateur peut choisir de l'exécuter afin d'en récupérer le résultat sous forme de table de donnée, ou bien l'intégrer dans une fonction plus large pour un usage aval (ex. aggrégation). 

### Modalités de mise à disposition en open source (documentation, conditions d'usage)

* **Licence** : licence permissive BSD-3.

* Code ouvert depuis le début du projet sur GitHub, revue publique, décisions tracées dans les tickets.

* Miroir vers le GitLab BOAS de la PDS et référencement dans la BOAS (déjà référéncé).

* Documentation, données synthétiques (`synthetic_snds`) et article logiciel en accès ouvert.

### Éléments de réflexion sur la pérennisation et la mise à jour de l'algorithme et/outil au-delà du projet

* **Gouvernance** : comité de pilotage ouvert à tous, feuille de route publique revue tous les trois mois.

* **Maintenance partagée** entre institutions utilisatrices, préparée dès M15, avec l'ingénieur·e référent·e Inria pour la continuité technique. Objectif : au moins trois institutions utilisent sndsTools en routine.

* **Programme Apollo d'Inria** (https://apollo.inria.fr/) : il accompagne des logiciels issus de la recherche publique au service des politiques publiques pour les maintenir dans la durée. Nous avons déjà contacté les responsables du programme. Ils se sont montrés favorables à soutenir sndsTools dans un second temps, une fois de premières personnes recrutées sur le projet.

* **Évolutions du SNDS** : changements de schéma et de nomenclatures (CIM-10, CCAM, ATC) gérés par des fonctions et des tests dédiés avec les listes de codes comme paramètres.

* **Retours de terrain** : tickets, forum, points mensuels. Les scripts de test et des cas d'usage détectent les erreurs introduites lors de nouveau développement (régressions).

***

## 8. INTÉGRATION DU PROJET DANS UNE DÉMARCHE OPEN SOURCE

### Open Science

☑ Engagement de principe au partage des outils et programmes en open source à l'issue du projet.

### Expérience Open Source

* Dépôt : https://github.com/SNDStoolers/sndsTools (depuis juin 2024).

* Environ 10 contributeurs de 6 institutions, plus de 85 tickets et 45 pull requests.

* Soda (Inria) développe des logiciels libres utilisés à grande échelle : scikit-learn, skrub.

* L'Insee promeut l'open source dans la statistique publique (SSP Cloud, SSP Hub, Journées de l'open source).

* Miroir souhaité vers le GitLab BOAS de la PDS.

***

## 9. CONTEXTE DE LA SOUMISSION

### 9.1 Historique du projet 

* **Avril 2024** : atelier R-SNDS au congrès EMOIS, qui formalise le besoin.

* **Juin 2024** : création du dépôt GitHub.

* **Avril 2025** : candidature à la vague 8 de l'AMI BOAS, portée par la HAS.

* **Janvier 2026** : présentation au meetup SNDS de l'Institut du Cerveau.

* **Juin 2026** : présentation à la Drees (4 juin) et atelier aux Journées de l'open source de l'Insee (16 juin).

* **Février à septembre 2026** : quatre versions publiées.

* **Novembre 2026** : installation sur le portail SNDS de la Cnam.

* **Mars 2027 (prévu)** : atelier sndsTools au congrès EMOIS 2027 (1h30).

### 9.2 Références

* Dépôt : https://github.com/SNDStoolers/sndsTools

* Documentation : https://sndstoolers.github.io/sndsTools/

* Tutoriel AVC : https://sndstoolers.github.io/sndsTools/articles/tutoriel_avc.html

* Gouvernance : https://sndstoolers.github.io/sndsTools/articles/gouvernance.html

* Contribuer : https://sndstoolers.github.io/sndsTools/articles/contribuer.html

* Compte rendu de l'atelier EMOIS 2024 : https://entraide.health-data-hub.fr/t/compte-rendu-de-latelier-r-snds-tenu-au-congres-emois-2024/2071

* Meetup SNDS à l'ICM (26/01/2026) : https://info.m2dou.fr/_static/files/presentations/2026-01-26_sndsTools_ICM.pdf

* Journées de l'open source de l'Insee (16/06/2026) : https://ssphub.netlify.app/talk/2026-06-jdos/

* Aguilhon L, Guinebretière O, Calonge Q, Nedelec T. Reconciling methods for identifying Parkinson's disease patients in the French national health insurance database (SNDS). *Journal of Epidemiology and Population Health* 2026;74:203462. doi:10.1016/j.jeph.2026.203462

### **9.3 Soumission antérieure** à l'AMI BOAS (vague 8, avril 2025)

Soumission portée par la HAS, non retenue à la présélection. Le comité a reconnu l'intérêt du projet pour faciliter l'usage du SNDS avec R, mais a émis deux réserves. Nous essayons de répondre à ces réserves ci-dessous.

**Réserve 1 — Bénéfices attendus : redondance avec des ressources ouvertes, comme la cartographie des pathologies de la Cnam.**

* **Des outils différents** : la cartographie est un programme monolithique, qui calcule d'un bloc l'ensemble des pathologies pour l'ensemble de la population selon les définitions de la Cnam et se configure difficilement. sndsTools fournit des briques d'extraction modulaires et paramétrables, en amont de toute étude, que celle-ci porte sur une pathologie de la cartographie ou non (indemnités journalières, parcours, expositions…).

* **Complémentaires** : une étude qui a besoin des définitions de la cartographie peut l'utiliser telle quelle. sndsTools sert les études qui demandent des définitions sur mesure. Les fonctions de ciblage du projet porteront d'abord sur les cas d'usage des partenaires, puis sur les algorithmes évalués par le ReDSiam.

* **Un besoin non couvert** : la version R de la cartographie n'est plus mise à jour depuis mars 2025. Les outils d'extraction maintenus sont en SAS (langage peu modulaire, désormais peu enseigné à l'université) et limités au portail. Aucun ne tourne sur la copie PDS.

* **Un besoin démontré** : quatre équipes utilisatrices et une installation par la Cnam sur son portail.

**Réserve 2 — Caractère réutilisable : des macros préconfigurées risquent de devenir complexes et difficiles à adapter.**

* **Pas de macros monolithiques** : des fonctions courtes, une par entrée métier, avec des paramètres explicites et une sortie simple.

* **Deux couches** : sndsTools se limite à la primo-extraction commune à toutes les études. Ensuite, chaque discipline construit son schéma d'analyse au-dessus.

* **Une complexité maîtrisée** : revue de code, tests, versions sémantiques, gouvernance écrite. Priorisation par le product owner, cohérence technique par l'ingénieur·e référent·e.

* **Une adaptabilité démontrée** : neurologie (Aramis), pharmaco-épidémiologie (Cephepi), statistique publique (Drees, Insee). Le projet ajoute la cardiologie (GHICL) et le risque cardiovasculaire (CREST).

**Évolutions depuis** la soumission d'avril 2025 :

* **Nouveaux utilisateurs** : Cephepi (AP-HP) et Insee.

* **Nouveaux contributeurs** : Drees et Dares.

* **Installation sur le portail Cnam** (novembre 2026), qui ouvre l'outil à tous ses utilisateurs.

* **Un projet resté actif grâce aux bénévoles** : quatre versions en 2026, de nouvelles extractions, des guides enrichis.

* **Un consortium renforcé**, porté par l'Inria.

**Pourquoi maintenant** : l'outil fonctionne. Il faut désormais élargir la base d'utilisateurs et adapter les choix de conception à leurs retours. Ce travail ne peut plus reposer sur des bénévoles : il demande du temps plein, d'où les deux recrutements.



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

* [ ] Annexe 6 : tableau des projets similaires  (ci-dessous), .

* [x] Autres pièces : 

### Projets similaires

| Projet                            | Organisme de rattachement                                          | Code ouvert                                                              | Maintenu activement (commits < 3 mois) | Langage                             | Moteur BDD                                                  | Contact              |
| --------------------------------- | ------------------------------------------------------------------ | ------------------------------------------------------------------------ | -------------------------------------- | ----------------------------------- | ----------------------------------------------------------- | -------------------- |
| **sndsTools**                     | Inria, Institut du Cerveau, Insee, AP-HM, Drees, Dares             | https://github.com/SNDStoolers/sndsTools                                 | oui                                    | R (portage Python prévu)            | Oracle (portail Cnam), DuckDB (Parquet, CSV), Spark (prévu) | Matthieu Doutreligne |
| Outils_SNDS                       | [Drugs-Safe-R](https://drugssafer.fr/), Bordeaux Population Health | https://gitlab.com/Drugs-Safe-R/Outils_SNDS                              | oui                                    | SAS                                 | Oracle (portail Cnam)                                       |                      |
| Easy-SNDS                         | EHESS - Dauphine-PSL - Institut numérique en société               | https://gitlab.com/easy_snds                                             | oui                                    | SAS                                 | Oracle (portail Cnam)                                       | Raphaël Fourchault   |
| combicancer                       | Institut Curie, Health Data Hub                                    | https://gitlab.com/healthdatahub/boas/institut-curie/combicancer         | non (dernier commit le 15/01/2026)     | Python (PySpark, notebooks Jupyter) | Spark (Hive, Parquet sur Azure)                             |                      |
| pysnds                            | Aix-Marseille Université (SESSTIM)                                 | https://github.com/GuyomardMarie/pysnds/                                 | non (dernier commit le 11/12/2025)     | Python / SQL                        | Spark (PySpark)                                             |                      |
| Cartographie des pathologies en R | Cnam                                                               | https://gitlab.com/healthdatahub/boas/cnam/cartographie-des-pathologies/ | non (dernier commit le 31/03/2025)     | R                                   | Portail Cnam (rfcommun)                                     | Victor Bret          |
| sndskit                           | Epiconcept (société logicielle)                                    | https://github.com/Epiconcept-Paris/sndskit                              | non (dernier commit le 30/09/2024)     | Python (pandas)                     | Aucun (fichiers plats, plateforme HDH)                      |                      |
| Scalpel                           | Cnam, École polytechnique                                          | https://github.com/X-DataInitiative/SCALPEL-Flattening                   | non (dernier commit le 10/09/2020)     | Scala                               | Spark (Parquet)                                             |                      |

## 12. PROTECTION DES DONNÉES PERSONNELLES

Information à transmettre aux collaborateurs dont les données sont communiquées à la PDS (annexe 2).

***

***

# Annexe 2 — Présentation de l'équipe

*Fichier déposé :* `annexes/[AMI BOAS #11] Annexe 2 - Présentation d'équipe - sndsTools.docx`*. Copie lisible pour les membres de l'équipe. Le fichier Word est généré à partir de cette section.*

**NOM DU PROJET** : sndsTools

## A2.1 -- Liste de l'ensemble des institutions partenaires associés au projet

* **Inria — équipe Soda (chef de file)**. Soda (dirigée par Gaël Varoquaux) développe des méthodes d'apprentissage statistique et d'inférence causale pour les données de santé, et des logiciels libres utilisés à grande échelle (scikit-learn, skrub). Elle travaille sur le SNDS avec le Lab Santé de la Drees (SeqNDS / OpenSNDS2vec, soutenu par la PDS) et sur l'entrepôt de l'AP-HP. *Apport* : **portage administratif et financier, hébergement et encadrement des personnes recrutées**, pratiques du logiciel libre, cas d'usage AVC et trajectoires de soins (FHU NeuroVasc2030). Co-organisation du meetup SNDS depuis janvier 2026.
* **Institut du Cerveau — équipe Aramis**. Équipe commune Inria, Inserm, AP-HP et Institut du Cerveau (Pitié-Salpêtrière), spécialisée en science des données et IA pour la neurologie. Thomas Nedelec y dirige un groupe sur les données de santé de routine (SNDS, données hospitalières). *Apport* : **sndsTools est né à l'ICM** (Antoine Belloir, Marc Dibling, Léa Aguilhon). Cas d'usage en neurologie : maladie de Parkinson, sclérose en plaques, SLA, maladie de Huntington, marqueurs précoces de la maladie d'Alzheimer. Co-organisation du meetup SNDS.
* **GHICL — Groupement des Hôpitaux de l'Institut Catholique de Lille**. Hôpitaux Saint Philibert (Lomme) et Saint Vincent de Paul (Lille), clinique Sainte Marie (Cambrai), associés à l'Université Catholique de Lille. *Apport* : le **DIM** apporte l'expertise du codage PMSI pour valider les extractions (MCO, SMR, HAD) et documenter les filtres qualité. Le **service de cardiologie** apporte le cas d'usage de la fibrillation atriale et un regard de clinicien. **Premier établissement hors CHU** à rejoindre le projet.
* **CREST (ENSAE, Institut Polytechnique de Paris)**. Laboratoire d'économie, de statistique, de sociologie et de finance. *Apport* : traitement du SNDS à grande échelle (épidémiologie de l'arrêt cardiaque et des soins critiques), séries temporelles de parcours de soins, **expérience du CASD** pour l'objectif multi-plateformes. Younès Youssfi co-organise le meetup SNDS.
* **Insee**. Acteur de l'open source dans la statistique publique (SSP Cloud, SSP Hub, Journées de l'open source). *Apport* : Matthieu Doutreligne est le mainteneur principal du paquet (environ la moitié des contributions) : revue de code, publication des versions, embarquement des personnes recrutées, conseil technique. L'Insee fait le lien avec la statistique publique (Drees, Dares), dont plusieurs contributeurs ont rejoint le projet en juin 2026.

## A2.2 -- Présentation détaillée des participants au projet

### Personnes financées

* **Product owner** **data scientist**  (100 %, 1 ETP × 15 mois, à recruter)
  * Structure : Inria, Soda
  * Activités : priorisation des besoins, feuille de route, animation de la communauté (sprints, formations, comité de pilotage), documentation métier et tutoriels, lien avec le ReDSiam, la Cnam et la PDS
  * Expertise : études sur la base principale du SNDS (épidémiologie, statistique), communication, gestion de projet open source

### Personnes participantes au projet non financées

* **Judith ABÉCASSIS**, chargée de recherche (ISFP) Inria, investigatrice principale (5 %)
  * Structure : Inria, équipe Soda (Saclay)
  * Activités : **responsable scientifique du projet (chef de file)**, encadrement des recrutements, revue méthodologique, cas d'usage AVC
  * Expertise : inférence causale, apprentissage statistique sur données observationnelles (AP-HP, SNDS), modèles de fondation pour les parcours de soins (SeqNDS / OpenSNDS2vec), FHU NeuroVasc2030
* **Thomas NEDELEC**, chercheur principal (HDR 2026), responsable du groupe « données de santé de routine » (5 %)
  * Structure : Institut du Cerveau, équipe Aramis (Inria, Inserm, AP-HP)
  * Activités : co-coordination scientifique, cas d'usage neurologie
  * Expertise : mathématiques appliquées, épidémiologie des maladies neurodégénératives sur le SNDS, nombreuses études SNDS (psychotropes et Alzheimer, signes de la maladie d'Alzheimer 15 ans avant le diagnostic)
* **Matthieu DOUTRELIGNE**, ingénieur en chef de la statistique, de l'économie et de la donnée (5 %)
  * Structure : Insee
  * Activités : mainteneur principal, revue de code, publication des versions, embarquement des recrutés, animation des sprints
  * Expertise : expert du SNDS (DCIR, PMSI) et de R/Python, contributeur à Scalpel
* **Aymeric MENET**, cardiologue rythmologue, MCU-PH (2 %)
  * Structure : GHICL, Hôpital Saint Philibert (Lomme), Université Catholique de Lille (laboratoire ETHICS)
  * Activités : cas d'usage cardiologie, validation clinique des extractions
  * Expertise : rythmologie interventionnelle (ablation de la fibrillation atriale, resynchronisation), IA et ECG en médecine générale
* **Louis ROUSSELET**, médecin de santé publique, PH, responsable du DIM (2 %)
  * Structure : GHICL, Département d'information médicale
  * Activités : validation des fonctions PMSI, documentation des règles de codage et des filtres qualité
  * Expertise : information médicale et codage PMSI, santé publique, automatisation du codage
* **Younès YOUSSFI**, responsable Data Science (Département Recherche et Innovation, Groupe Hospitalier Privé Ambroise Paré - Hartmann), chercheur associé au CREST et à l'équipe MOODS du Centre de Recherche en Épidémiologie et Santé des Populations (CESP) (2 %)
  * Structure : Groupe Hospitalier Privé Ambroise Paré - Hartmann, CREST (ENSAE, IP Paris), CESP (équipe MOODS)
  * Activités : méthodes statistiques, portage multi-plateformes (CASD), cas d'usage arrêt cardiaque et réanimation
  * Expertise : épidémiologie de l'arrêt cardiaque et des soins critiques (réseau AfterROSC, Entrepôt de Données de Santé AfterROSC), SNDS à grande échelle, statistique bayésienne, inférence causale, thèse sur la mort subite (Inserm U970)



* **Contributeurs à titre individuel et anciens contributeurs** (non financés) : Thomas Soeiro (AP-HM), le centre de pharmaco-épidémiologie de l'AP-HP (Cephepi, FLorence Tubach), l'équipe UPEC EPILOGY (Emilie Sbidian), et les contributeurs de la Drees, de la Dares et de l'Inria.
