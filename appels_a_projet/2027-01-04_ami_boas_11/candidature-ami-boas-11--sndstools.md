**Candidature AMI BOAS #11 — sndsTools : une boîte à outils communautaire, ouverte et multi-plateformes pour exploiter la base principale du SNDS**

- Clôture : **4 janvier 2027 à 12h00**.
- Dépôt sur demarche.numerique.gouv.fr (formulaire `appel-a-manifestation-d-interet-boas11`). [TODO qui dépose]

***

## **1. Éléments clés du projet**

* **Acronyme** : sndsTools
* **Durée** : 15 mois
* **Date de début** : à la signature de la convention (estimée mai 2027, la convention devant être signée sous 4 mois)
* **Raison sociale du porteur (chef de file)** : Inria (Institut national de recherche en sciences et technologies du numérique), centre Inria de Saclay, équipe-projet Soda. Responsable scientifique : Judith Abécassis. Inria héberge les recrutements.
* **Statut du chef de file** : organisme public (EPST)
* **Coût total / montant demandé** : ≈ 99 000 € (cf. section 3.3.2)

### **Description synthétique du projet (10 lignes max.)**

sndsTools est un paquet R open source qui simplifie et fiabilise l'extraction des données de la base principale du SNDS. L'utilisateur formule une requête « métier » (par exemple, les délivrances de quétiapine en 2023, les séjours MCO pour AVC, les ALD actives d'une cohorte). L'outil gère les jointures, les filtres qualité, les changements de schéma de tables du SNDS, tous documentés et référencés. Né d'un atelier d'utilisateurs au congrès EMOIS 2024, le projet a sorti quatre versions mineures entre février et septembre 2026 (v0.3.1). **Il est déjà utilisé** par l'équipe Aramis (Institut du Cerveau), la Drees, l'Insee et le centre de pharmaco-épidémiologie de l'AP-HP (Cephepi), et **il est installé sur le portail SNDS de la Cnam depuis novembre 2026** : tous les utilisateurs du portail y ont accès. Il compte une dizaine de contributeurs de code et plus de 85 tickets ouverts par des utilisateurs de l'Inria, de l'ICM, de l'AP-HM, de la Drees, de la Dares et de l'Insee. Le projet est porté par un consortium pluridisciplinaire : recherche en IA et statistique (Inria Soda, Aramis — Inria, Inserm, AP-HP, Institut du Cerveau —, CREST), économie de la santé (Dauphine-PSL, projet Easy-SNDS), hôpital (DIM et cardiologie du GHICL, Lille) et statistique publique (Insee). Le financement (15 mois) permettra de recruter, à l'Inria, un·e **product owner** et un·e **développeur·se** pour **passer d'un projet porté par des bénévoles à une communauté pérenne** : animation et maintenance du code, extension aux champs du SNDS non couverts, exécution identique sur le portail Cnam, la copie de la base principale qu'accueillera la PDS en 2027 et le CASD, version Python pour les utilisateurs de la PDS, et intégration d'algorithmes de ciblage validés (en lien avec le ReDSiam).

***

## **2. Présentation des partenaires du projet**

### **2.1 Liste des partenaires**

| Entité | Statut juridique | Rôle sur le projet | Rôle RGPD |
| --- | --- | --- | --- |
| **Inria — équipe-projet Soda (Saclay)** | EPST | **Chef de file** : gestion du financement, hébergement et encadrement des deux recrutements, méthodologie, cas d'usage trajectoires de soins / AVC | RT |
| Institut du Cerveau (ICM) — équipe Aramis (Inria, Inserm, AP-HP) | Fondation reconnue d'utilité publique | Partenaire : berceau du projet, cas d'usage neurologie | RT de ses propres traitements |
| GHICL — Groupement des Hôpitaux de l'Institut Catholique de Lille | Établissement privé à but non lucratif | Partenaire : expertise PMSI (DIM), cas d'usage cardiologie | RT de ses propres traitements |
| CREST (ENSAE / IP Paris) | UMR | Partenaire : statistique, traitement massif du SNDS, plateforme CASD | RT de ses propres traitements |
| Insee | Direction générale du ministère de l'Économie et des Finances | Partenaire : maintenance principale du paquet, lien avec la statistique publique | — |

### **2.2 Présentation détaillée de chaque partenaire**

#### **Inria — équipe Soda (chef de file)**

Soda (dirigée par Gaël Varoquaux, Inria Saclay) développe des méthodes d'apprentissage statistique pour les bases de données de santé et l'inférence causale. L'équipe a l'habitude des logiciels open source utilisés à grande échelle : scikit-learn, skrub. Elle travaille sur le SNDS avec le Lab Santé de la Drees, dans le projet SeqNDS / OpenSNDS2vec, déjà soutenu par la PDS. Elle étudie aussi les entrepôts de données hospitaliers (AP-HP).

* **Apport** : **portage administratif et financier du projet, hébergement et encadrement du product owner et du développeur recrutés**, culture et pratiques du logiciel libre (revue de code, tests, gouvernance), cas d'usage « trajectoires de soins » et AVC (FHU NeuroVasc2030), où sndsTools sert de couche d'extraction standardisée en amont des modèles. L'équipe co-organise le meetup SNDS depuis janvier 2026.

#### **Institut du Cerveau — équipe Aramis**

Aramis est une équipe commune à l'Inria, l'Inserm, l'AP-HP et l'Institut du Cerveau, à l'hôpital de la Pitié-Salpêtrière. Elle développe des méthodes de science des données et d'IA pour la neurologie. Thomas Nedelec y dirige un groupe qui travaille sur les données de santé collectées en routine (SNDS et données hospitalières).

* **Apport** : **c'est à l'ICM que sndsTools est né** (Antoine Belloir, Marc Dibling, Léa Aguilhon). Le groupe y fournit plusieurs cas d'usage en neurologie : incidence et dynamique de la maladie de Parkinson, de la sclérose en plaques, de la SLA et de la maladie de Huntington, et marqueurs précoces de la maladie d'Alzheimer. Il co-organise le meetup SNDS depuis janvier 2026.

#### **GHICL — Groupement des Hôpitaux de l'Institut Catholique de Lille**

Le GHICL regroupe l'hôpital Saint Philibert (Lomme), l'hôpital Saint Vincent de Paul (Lille) et la clinique Sainte Marie (Cambrai). Il est associé à l'Université Catholique de Lille.

* **Apport** :
  * Le **Département d'information médicale (DIM)** apporte l'expertise du codage PMSI au quotidien : règles de codage, groupage, pièges connus des RSA. C'est essentiel pour valider les fonctions d'extraction PMSI (MCO, SMR, HAD) et documenter les filtres qualité.
  * Le **service de cardiologie** apporte un cas d'usage clinique concret, le repérage des patients atteints de fibrillation atriale (cf. 3.2.4), et le regard d'un clinicien utilisateur.
  * C'est **le premier établissement de santé hors CHU** à rejoindre le projet.

#### **CREST (ENSAE, Institut Polytechnique de Paris)**

Le CREST est un laboratoire de recherche en économie, statistique, sociologie et finance.

* **Apport** : expérience du traitement massif du SNDS (10 ans d'historique SNIIRAM/PMSI, prédiction de la mort subite de l'adulte, en partenariat avec l'Inserm U970), méthodes statistiques pour les séries temporelles de parcours de soins, **expérience de la bulle sécurisée du CASD**, ce qui est utile pour l'objectif multi-plateformes. Younès Youssfi co-organise le meetup SNDS depuis janvier 2026.

#### **Insee — Institut national de la statistique et des études économiques**

L'Insee développe et promeut l'open source dans la statistique publique (SSP Cloud, SSP Hub, Journées de l'open source).

* **Apport** : Matthieu Doutreligne, mainteneur principal du paquet (environ la moitié des contributions), assure la revue de code et la publication des versions. Il accompagne l'embarquement des personnes recrutées dans le projet et joue un rôle de conseiller technique. L'Insee fait aussi le lien avec la statistique publique (SSP Hub, Drees, Dares), dont plusieurs contributeurs ont participé au projet lors de l'atelier sndsTools organisé aux Journées de l'open source de l'Insee (juin 2026, cf. 3.2.1).

### **2.3 Équipe projet**

| Nom et prénom | Fonction(s) | Structure | Activités au sein du projet | Expertise | % de mobilisation |
| --- | --- | --- | --- | --- | --- |
| **NEDELEC Thomas** | Principal Investigator (HDR 2026), responsable d'un groupe « données de santé de routine » | Institut du Cerveau — équipe Aramis (Inria, Inserm, AP-HP) | Co-coordination scientifique, cas d'usage neurologie | Mathématiques appliquées (thèse CIFRE Paris-Saclay/Criteo), épidémiologie des maladies neurodégénératives sur le SNDS et les bases européennes, auteur de multiples études SNDS (psychotropes et Alzheimer, conditions associées à la maladie d'Alzheimer 15 ans avant le diagnostic) |  |
| **ABÉCASSIS Judith** | Chargée de recherche (ISFP) Inria, PI depuis 2022 | Inria — équipe Soda (Saclay) | **Responsable scientifique du projet (chef de file)**, encadrement des recrutements, revue méthodologique, cas d'usage trajectoires de soins / AVC | Inférence causale, apprentissage statistique sur données observationnelles (entrepôt AP-HP, SNDS), modèles de fondation pour les parcours de soins (SeqNDS / OpenSNDS2vec), coordinatrice au sein de la FHU NeuroVasc2030 |  |
| **DOUTRELIGNE Matthieu** | Statisticien-économiste | Insee | Mainteneur principal du paquet, embarquement des personnes recrutées et conseil technique, revue de code, publication des versions, animation des sprints | Expert du SNDS (DCIR, PMSI) et de R/Python, contributeur à Scalpel, créateur du dictionnaire interactif des variables du SNDS, auteur du rapport HAS sur les entrepôts de données de santé hospitaliers (EDSH), études SNDS à la HAS (accès précoces) |  |
| **MENET Aymeric** | Cardiologue rythmologue, MCU-PH | GHICL — Hôpital Saint Philibert (Lomme), Université Catholique de Lille (laboratoire ETHICS) | Cas d'usage clinique cardiologie, validation clinique des extractions | Rythmologie interventionnelle (ablation de la fibrillation atriale, resynchronisation cardiaque), IA et ECG en médecine générale, pédagogie médicale (Uness Cardiologie) |  |
| **ROUSSELET Louis** | Médecin de santé publique, praticien hospitalier, responsable du DIM | GHICL — Département d'information médicale | Validation des fonctions PMSI, documentation des règles de codage et des filtres qualité | Information médicale et codage PMSI, santé publique (Université de Lille, Institut Pasteur de Lille), automatisation du codage |  |
| **YOUSSFI Younès** | Chercheur affilié au CREST | CREST (ENSAE, IP Paris) | Méthodes statistiques, portage multi-plateformes (CASD), cas d'usage cardiovasculaire | Statistique bayésienne, séries temporelles de dossiers de santé, inférence causale, traitement massif du SNDS (thèse sur la prédiction de la mort subite avec l'Inserm U970, sur le CASD) |  |
| **GODARD Mathilde** | Chargée de recherche CNRS, directrice adjointe de l'axe « Valeur » de l'ISNS | Université Paris Dauphine-PSL — LEDa / ISNS | Interface entre Easy-SNDS et sndsTools, besoins des sciences sociales et de l'économie de la santé | Microéconomie appliquée (santé, emploi, retraite), coordinatrice du projet Easy-SNDS (schéma relationnel simplifié et partagé du SNDS), responsable du cours « Big Data et santé » à Dauphine, co-organisatrice du séminaire Santé & Big Data |  |
| **À recruter** | **Product owner** (profil « métier SNDS ») | Inria — Soda | Recueil et priorisation des besoins des utilisateurs, feuille de route, animation de la communauté (sprints, formations, comité de pilotage), documentation métier et tutoriels, lien avec le ReDSiam, la Cnam et la PDS | Expérience d'études sur la base principale du SNDS (épidémiologie, statistique), connaissance des utilisateurs, communication, gestion de projet open source | 0,5 ETP × 15 mois |
| **À recruter** | **Développeur·se R** (ingénieur·e de recherche) | Inria — Soda | Développement des nouvelles fonctions, tests et intégration continue, portage multi-plateformes (Cnam, PDS, CASD), revue de code, accueil technique des nouveaux contributeurs | R (dplyr/dbplyr, tests, paquets), SQL, Spark/sparklyr appréciés, git/GitHub ; une connaissance du SNDS est un plus | 1 ETP × 15 mois |

**Contributeurs à titre individuel et anciens contributeurs** (non financés) : Thomas Soeiro (AP-HM), Antoine Belloir (ex-ICM, initiateur du projet), Léo Guillon et Marc Dibling (ICM), ainsi que les contributeurs de la Drees, de la Dares et de l'Inria venus lors des Journées de l'open source de juin 2026.

***

## **3. Présentation du projet**

### **3.1 Outil concerné**

#### **3.1.1 Contexte, enjeux, bénéfices attendus**

La base principale du SNDS couvre 99 % de la population, soit environ 68 millions de personnes : remboursements de soins de ville (DCIR), séjours hospitaliers (PMSI), causes de décès (CépiDc). C'est un actif majeur pour la santé publique, mais **il reste difficile à exploiter** :

* **Hétérogénéité des outils** : chaque équipe réécrit ses propres scripts d'extraction (SAS, SQL, R), rarement partagés ni réutilisables. Les solutions plus abouties sont monolithiques ou liées à une infrastructure (Scalpel).
* **Manque de standardisation** : temps perdu, filtres qualité oubliés (par exemple les lignes de majoration en pharmacie ou les régularisations du DCIR), résultats difficiles à comparer d'une étude à l'autre.
* **Barrière à l'entrée** pour les nouveaux utilisateurs (internes, doctorants, statisticiens), alors que l'accès s'élargit (accès permanent des organismes de recherche et des CHU, montée en charge de R confirmée par la Cnam).
* **Fragmentation de l'écosystème** : Cnam, EPI-PHARE, Santé publique France, Drees, Dares, DSS, HAS, ARS, URC hospitalières, équipes Inria, Inserm, CNRS, CLCC, Irdes, économistes… avec très peu d'outillage partagé entre eux.

**Contexte propre à l'édition 11** : la PDS accueillera en 2027 une **copie de la base principale du SNDS**. Les usages vont s'intensifier et se répartir entre plusieurs environnements techniques : portail Cnam (Oracle/SAS/R), plateforme PDS, CASD. **Un même code d'extraction doit pouvoir tourner partout.** C'est précisément ce que permet l'architecture de sndsTools (cf. 3.1.2).

**Bénéfices attendus** :

| **Pour les chercheurs et chargés d'études** | **Pour les institutions** | **Pour la santé publique** |
| --- | --- | --- |
| ✅ Gain de temps sur l'extraction (souvent > 50 % du temps d'une étude) | ✅ Mutualisation des coûts de développement | ✅ Études plus reproductibles et comparables |
| ✅ Moins d'erreurs grâce à des filtres qualité documentés et testés | ✅ Interopérabilité entre plateformes (Cnam, PDS, CASD) | ✅ Diffusion des bonnes pratiques (ReDSiam, documentation collaborative) |
| ✅ Prise en main rapide (tutoriels, données synthétiques) | ✅ Facilite le recrutement et la formation de profils juniors | ✅ Accélère le passage de la question de recherche à l'analyse |

#### **3.1.2 Description et pertinence de l'outil**

**Principe** : l'utilisateur appelle une fonction par « entrée métier » (médicaments, consultations, séjours, ALD, décès…) avec des paramètres explicites (période, codes ATC/CIP13/CIM-10, liste de bénéficiaires éventuelle). L'outil construit la requête, applique les filtres qualité documentés et renvoie une table au format standardisé.

**État actuel (v0.3.1, septembre 2026)** :

* **Un outil déjà en usage** : sndsTools est utilisé pour des extractions et des études par l'équipe Aramis (Institut du Cerveau), la Drees, l'Insee et le centre de pharmaco-épidémiologie de l'AP-HP (Cephepi). **Depuis novembre 2026, il est installé sur le portail SNDS de la Cnam**, donc disponible pour tous les utilisateurs du portail, sans installation de leur part.

* **Fonctions d'extraction** :
  * Consultations en ville (DCIR, `ER_PRS_F`) et consultations externes à l'hôpital (PMSI MCO, `FCSTC`).
  * Délivrances de médicaments en ville (`ER_PHA_F`) et médicaments en accès précoce (`ER_UCD_F`).
  * Affections de longue durée (`IR_IMB_R`).
  * Séjours hospitaliers MCO (diagnostics principaux, reliés et associés) et SMR.
  * Causes médicales de décès.
  * Indemnités journalières et listes de codes d'indicateurs.
  * Gestion des identifiants bénéficiaires (`BEN_IDT_ANO` / `BEN_NIR_PSA`, rang de gémellité).
* **Données synthétiques** : connexion DuckDB à une base synthétique du SNDS, construite à partir des données synthétiques publiées par la PDS. Elle permet de développer, tester et suivre les tutoriels **hors du portail**.
* **Documentation** : site pkgdown (référence des fonctions, guide de contribution, gouvernance), tutoriel complet sur un cas d'usage AVC, benchmarks (dplyr contre SQL brut, sndsTools contre R « à la main ») montrant l'absence de perte de performance.
* **Qualité logicielle** : tests unitaires, intégration continue, linter, versions sémantiques (v0.1.2 en février 2026, v0.2.2 en juin 2026, v0.3.0 et v0.3.1 en septembre 2026).

**Architecture multi-plateformes** : les requêtes sont écrites avec `dplyr`/`dbplyr`, qui traduit le même code R vers différents moteurs SQL. sndsTools tourne déjà sur Oracle (portail Cnam) et DuckDB (données synthétiques). Le projet vise à le rendre exécutable **sans modification sur la copie de la base principale hébergée par la PDS (Spark, via `sparklyr`, ou Parquet/DuckDB selon l'environnement retenu)** et sur le CASD.

#### **3.1.3 Caractère innovant et positionnement par rapport à l'état de l'art**

Le tableau comparatif des projets similaires figure en annexe. Parmi eux, **seuls deux sont maintenus activement : Outils_SNDS (Drugs-Safe-R, Bordeaux) et Easy-SNDS (Dauphine-PSL, partenaire du projet)**. Tous deux sont écrits en SAS et liés au portail de la Cnam. Les autres (combicancer, pysnds, cartographie des pathologies en R, sndskit, Scalpel) n'ont plus été mis à jour depuis 2020 à 2026. sndsTools se positionne ainsi :

**Apport technique**

* **Indépendant du moteur de base de données** : les requêtes sont écrites avec `dplyr`/`dbplyr`. Le même code s'exécute en l'état sur Oracle (portail Cnam), sur DuckDB (y compris directement sur des fichiers Parquet ou CSV) et sur Spark. Les autres outils sont chacun liés à un seul moteur : Oracle/SAS pour Outils_SNDS et Easy-SNDS, Spark pour combicancer, pysnds et Scalpel. Si le schéma des données est identique,il est donc immédiat de porter sndsTools d'un environnement d'exécution à un autre (portail CNAM vers PDS par exemple).

* **R, un langage moderne et généraliste**, en forte progression sur le portail de la Cnam, qui couvre toute la chaîne d'une étude : extraction, analyse statistique, visualisation, rapport.

* **Un portage en Python pendant le projet**, pour toucher les utilisateurs de la plateforme de la PDS. Ce portage est peu coûteux : la logique d'API utilisée (noms des fonctions, paramètres, sorties) et l'abstraction du moteur SQL a un équivalent direct en Python, et les assistants de programmation (LLM) réduisent fortement le temps de conversion.

* **Déjà installé comme paquet R sur le portail de la Cnam** (depuis novembre 2026) : les utilisateurs importent les fonctions directement, au lieu de copier et adapter des scripts.

* **Qualité logicielle** : tests unitaires sur données synthétiques, intégration continue, versions publiées régulièrement.

**Autres éléments de positionnement**

* **Un projet communautaire avant tout** : sndsTools applique au code d'extraction la démarche de la documentation collaborative du SNDS (site documentaire, forum d'entraide). Le projet a un seul dépôt, une revue par les pairs systématique, des décisions tracées dans des tickets publics et une gouvernance écrite et ouverte. Ses contributeurs viennent de six institutions.

* **Un effort de documentation et de tutoriels sans équivalent** parmi les projets similaires : référence de chaque fonction, tutoriel complet sur un cas d'usage, guide de contribution. Chaque filtre qualité renvoie à ses sources primaires (documentation Cnam, site documentaire de la PDS, publications).

* **Un outil unifié plutôt qu'un outil par question** : les algorithmes de la bibliothèque BOAS sont chacun spécifiques à une pathologie ou à une question, avec leur propre code d'extraction. sndsTools peut leur servir de socle commun et accueillir les **algorithmes de ciblage validés** (ReDSiam, cartographie des pathologies) sous forme de fonctions réutilisables.

* **Complémentarité avec Easy-SNDS** : sndsTools ne fait pas le choix d'un schéma relationnel, car un tel choix dépend du champ disciplinaire et des questions de recherche. Easy-SNDS fait un choix de schéma adapté aux sciences humaines et sociales. Les deux projets sont en contact, et sndsTools vise à s'interfacer en amont d'Easy-SNDS : il implémentera les extractions d'information nécessaires à la construction de leur schéma.
* **Réutilisation d'Outils_SNDS** : les règles métier des macros SAS de Drugs-Safe-R sont une source à porter en R (contact établi).

### **3.2 Présentation de la démarche**

#### **3.2.1 Axe central : structurer et faire grandir la communauté**

Jusqu'ici, sndsTools a avancé grâce à l'engagement personnel de ses contributeurs. Le binôme recruté répartit les rôles ainsi : le **product owner** porte la voix des utilisateurs et anime la communauté ; le **développeur** garantit la qualité technique et rend la contribution facile. Les ateliers ont démontré que la demande existe. **Lors des Journées de l'open source (Insee, SSP Hub, 16 juin 2026), un atelier de quelques heures a produit 10 pull requests et 13 tickets, par 6 contributeurs de la Drees, de la Dares et de l'Inria.** Le projet a besoin d'un appui pour transformer ces élans ponctuels en une communauté durable.

**Historique de la communauté** :

* **Avril 2024** : atelier R-SNDS au congrès EMOIS, qui formalise le besoin.
* **Juin 2024** : création du dépôt GitHub.
* **Avril 2025** : candidature à la vague 8 de l'AMI BOAS, portée par la HAS.
* **Janvier 2026** : présentation au meetup SNDS de l'Institut du Cerveau.
* **Juin 2026** : présentation à la Drees (4 juin) et atelier aux Journées de l'open source de l'Insee (16 juin).
* **Février à septembre 2026** : quatre versions publiées.
* **Novembre 2026** : installation de sndsTools sur le portail SNDS de la Cnam.
* **Mars 2027 (prévu)** : atelier sndsTools au congrès EMOIS 2027 (1h30).

**Indicateurs actuels** : environ 10 contributeurs de code, plus de 85 tickets et 45 pull requests, 6 institutions représentées parmi les contributeurs, 4 équipes utilisatrices (Aramis, Drees, Insee, Cephepi AP-HP), installation sur le portail Cnam.

**Actions prévues** :

1. **Accueil des nouveaux contributeurs** : tickets étiquetés « bonne première contribution », mentorat en binôme pour une première pull request, guide de contribution enrichi (vidéo, pas-à-pas), environnement de développement prêt à l'emploi grâce aux données synthétiques.
2. **Sprints de développement** : 4 sprints d'une journée par an, en présentiel tournant (Paris, Lille) et en hybride, dont un adossé à EMOIS. Chaque sprint vise un champ précis : HAD, CCAM, biologie, etc.
3. **Formations** : 2 sessions par an « prise en main de sndsTools », ouvertes et enregistrées, avec des supports réutilisables par les institutions (Cnam, URC, écoles doctorales). Les supports s'appuient sur la base synthétique et peuvent donc servir sans habilitation SNDS.
4. **Canaux d'échange** : liste de diffusion (sndstools@inria.fr), tickets GitHub, catégorie dédiée sur le forum d'entraide de la PDS, point mensuel ouvert en visio.
5. **Gouvernance élargie** : évolution de la gouvernance actuelle (contributeurs et contributeurs principaux) vers un **comité de pilotage** réunissant un représentant de chaque partenaire, avec des postes ouverts aux nouvelles institutions. Feuille de route publique, revue tous les six mois.
6. **Articulation avec les autres initiatives** : ateliers de travail avec Easy-SNDS (extractions nécessaires à leur schéma) et Drugs-Safe-R pour harmoniser les conventions (noms de variables de sortie, format d'événements de soins) et éviter de dupliquer le travail.
7. **Lien avec le ReDSiam** : proposer au réseau sndsTools comme cible d'implémentation de référence pour les algorithmes de repérage qu'il a évalués.
8. **Valorisation** : article logiciel (JOSS ou revue de santé publique), communications à EMOIS, EPICLIN, aux meetups SNDS et à useR!/Rencontres R.

#### **3.2.2 Axe technique : élargir le périmètre et fiabiliser**

* **Nouveaux champs à couvrir** :
  * **Actes CCAM hospitaliers** : actes médicaux réalisés pendant les séjours MCO.
  * **Hospitalisation à domicile (HAD)** : séjours et diagnostics.
  * **Psychiatrie (RIM-P)** : séjours et prises en charge ambulatoires.
  * **Consultations externes SSR** : actes et consultations externes des établissements SSR.
  * **Consultations en centres de santé et cliniques** : soins de ville facturés par un établissement.
  * **Biologie (NABM)** : actes de biologie médicale remboursés en ville.
  * **Médicaments onéreux en sus** : médicaments facturés en sus des séjours hospitaliers (PMSI).
  * **Professionnels et établissements** : spécialité, statut et localisation des offreurs de soins.
  * **Contexte géographique et social** : commune de résidence harmonisée dans le temps et indice de déprivation.
  * **Historique du PMSI avant 2009** : gestion des changements de schéma.
* **Qualité des données** : gestion des régularisations et des déconditionnements dans le DCIR, filtres qualité référencés un à un, déduplication des séjours et des identifiants.
* **Ciblage de populations** : premières fonctions de repérage de pathologies, s'appuyant sur la cartographie des pathologies de la Cnam et les algorithmes ReDSiam, avec documentation de leur performance publiée.
* **Multi-plateformes** : tests automatisés sur de nouveaux moteurs (Spark), portage sur la copie PDS de la base principale.
* **Portage en Python** : version Python du paquet, avec la même API (fonctions, paramètres, sorties), pour les utilisateurs de la plateforme de la PDS. Les tests sur données synthétiques sont partagés entre les deux versions pour garantir des résultats identiques.
* **Transparence** : option d'affichage de la requête SQL générée, pour faciliter la migration des utilisateurs de SAS et renforcer la confiance dans l'outil.
* **Mises à jour sur le portail Cnam** : le paquet y est installé depuis novembre 2026. Il s'agit maintenant d'organiser avec la Cnam un processus régulier de mise à jour, pour que chaque nouvelle version soit disponible rapidement pour tous les utilisateurs du portail.

#### **3.2.3 Validation**

* **Tests unitaires** sur données synthétiques au format SNDS (schéma formel de la PDS).
* **Validation croisée** des résultats avec des requêtes SAS de référence : macros Drugs-Safe-R, codes HAS, codes Easy-SNDS.
* **Validation métier du PMSI** par le DIM du GHICL : confrontation des extractions aux règles de codage et aux volumes attendus.
* **Cas d'usage réels** : reproduction de résultats publiés par les partenaires, comme dans le tutoriel AVC (incidence par type d'AVC, volumes de séjours).
* **Benchmarks de performance** publiés dans la documentation.

#### **3.2.4 Cas d'usage portés par les partenaires**

1. **Neurologie (ICM)** : incidence et prévalence de la maladie de Parkinson, de la sclérose en plaques et de la SLA, et marqueurs précoces de la maladie d'Alzheimer.
2. **AVC et trajectoires de soins (Inria Soda)** : constitution de cohortes AVC, puis extraction standardisée des séquences de soins en amont des modèles de trajectoires.
3. **Cardiologie (GHICL)** : repérage de la fibrillation atriale (ALD, diagnostics et actes hospitaliers d'ablation ou de cardioversion, traitements), en portant dans sndsTools l'algorithme SAS existant du GHICL.
4. **Mort subite et risque cardiovasculaire (CREST)** : étude cas-témoins sur 10 ans d'historique, portage sur le CASD.
5. **Économie de la santé (Dauphine)** : extractions nécessaires à la construction du schéma simplifié Easy-SNDS, pour les chercheurs en sciences sociales.
6. **Statistique publique (Insee, avec la Drees)** : déterminants de la hausse de long terme des indemnités journalières (recours aux arrêts, traitements psychotropes chroniques, entreprise employeuse) ; effet de l'exposition aux produits phytosanitaires sur la santé des ménages agricoles (ALD, séjours hospitaliers, causes de décès), en premier lieu sur la santé des nouveau-nés.

**Objectif fédérateur** : à la fin du projet, chacun de ces six cas d'usage, issus de disciplines variées (neurologie, cardiologie, épidémiologie, statistique, économie), doit pouvoir construire sa base d'étude préparatoire avec un script qui n'utilise que des briques de sndsTools. Ces scripts, publiés dans la documentation, serviront à la fois de tests d'intégration du paquet et d'exemples à adapter pour de nouvelles études.

#### **3.2.5 Documentation et licence**

* Documentation en ligne : https://sndstoolers.github.io/sndsTools/. Elle comprend des vignettes orientées usage, une référence générée par roxygen2 et des tutoriels.
* **Licence** : le paquet est aujourd'hui sous **EUPL v1.2**. Le cahier des charges de l'édition 11 exige une **licence permissive (MIT ou Apache 2.0)**. **Le projet s'engage à passer sous licence MIT** (ou Apache 2.0) avec l'accord de tous les contributeurs (une dizaine de personnes identifiées).
* Miroir du dépôt GitHub vers le GitLab BOAS de la PDS et référencement dans la bibliothèque BOAS.

#### **3.2.6 Périmètre des données de la base principale du SNDS**

* **Tables mobilisées** :
  * DCIR : prestations (`ER_PRS_F`), pharmacie (`ER_PHA_F`), UCD (`ER_UCD_F`), actes CCAM, biologie, référentiels `IR_BEN_R` et `IR_IMB_R`.
  * PMSI : MCO, SMR, HAD, RIM-P (tables séjours, diagnostics, actes, consultations externes, médicaments en sus).
  * Causes médicales de décès.
* **Population** : pas de population cible. L'outil couvre l'ensemble des bénéficiaires, tous régimes confondus. Les cas d'usage ci-dessus servent à la validation.
* **Profondeur d'historique** : DCIR courant et archives (plus de 10 ans) ; PMSI depuis 2009 au minimum, avec un objectif d'extension antérieure.
* **Appariement** : aucun appariement nécessaire au développement de l'outil.
* **Expression de besoin (EDB)** : jointe au dossier.

#### **3.2.7 Démarches d'accès**

* Développement et tests courants sur **données synthétiques** (aucun accès nécessaire).
* Tests sur données réelles dans le cadre des **accès permanents des institutions partenaires** (Inria, ICM, CNRS, Insee, GHICL **[TODO Aymeric : confirmer l'accès permanent du GHICL]**), sous la responsabilité de leurs responsables de traitement respectifs, et dans le cadre de projets autorisés (CASD pour le CREST).
* **Accès à la copie PDS** de la base principale pour valider le portage, à organiser avec la PDS (cf. 3.4).

### **3.3 Calendrier du projet**

#### **3.3.1 Grands jalons (15 mois)**

| Période | Jalons |
| --- | --- |
| **Avant M0** (hors financement) | Entre l'annonce des lauréats et la signature de la convention (4 mois au plus) : publication des fiches de poste et recrutement du product owner et du développeur par l'Inria, sans coût imputé à l'AMI. **M0 = signature de la convention = prise de poste.** |
| **Étape 1 — M0–M3** | Embarquement des personnes recrutées. Passage sous licence permissive (s'il n'est pas finalisé avant le dépôt). Comité de pilotage installé. Miroir GitLab BOAS. Feuille de route publique (PO, à partir d'entretiens avec les partenaires et les utilisateurs). |
| **Étape 2 — M3–M7** | **v0.4** : HAD, CCAM, affichage SQL, validation croisée avec les macros SAS de référence. Cas d'usage ICM et GHICL documentés. 1 sprint, 1 formation. |
| **Étape 3 — M7–M11** | **v0.5** : portage et tests sur la copie PDS de la base principale et sur le CASD. Première version Python du paquet. Biologie, médicaments en sus, RIM-P. Extractions nécessaires au schéma Easy-SNDS. 2 sprints, 1 formation. |
| **Étape 4 — M11–M15** | **v0.6** : premières fonctions de ciblage (cartographie des pathologies, algorithmes ReDSiam) avec performance documentée. 1 sprint. Soumission de l'article logiciel. Rapport final et plan de pérennisation (maintenance partagée entre institutions). |

#### **3.3.2 Budget**

| Poste | Détail | Montant |
| --- | --- | --- |
| Personnel | Développeur·se R (ingénieur·e de recherche Inria), 1 ETP × 15 mois (≈ 4 000 € chargés/mois) | ~60 000 € |
| Personnel | Product owner, 0,5 ETP × 15 mois (≈ 4 400 € chargés/mois en temps plein) | ~33 000 € |
| Événements | 4 sprints, 2 formations (salles, repas à 20 € TTC/pers.) | ~2 500 € |
| Déplacements | Paris–Lille, congrès EMOIS/EPICLIN (train 2de classe) | ~2 500 € |
| **Total demandé** | | **~98 000 €** |

**Répartition par étape** (personnel ≈ 6 200 €/mois : développeur 4 000 € + PO à mi-temps 2 200 €) :

| Étape | Durée | Personnel | Événements | Déplacements | Total |
| --- | --- | --- | --- | --- | --- |
| Étape 1 — M0–M3 | 3 mois | 18 600 € | — | 500 € | 19 100 € |
| Étape 2 — M3–M7 | 4 mois | 24 800 € | 850 € (1 sprint, 1 formation) | 700 € | 26 350 € |
| Étape 3 — M7–M11 | 4 mois | 24 800 € | 1 250 € (2 sprints, 1 formation) | 700 € | 26 750 € |
| Étape 4 — M11–M15 | 4 mois | 24 800 € | 400 € (1 sprint) | 600 € | 25 800 € |
| **Total** | **15 mois** | **93 000 €** | **2 500 €** | **2 500 €** | **98 000 €** |

> Toutes les dépenses sont postérieures à la signature de la convention : le recrutement, fait avant M0, n'est pas imputé au budget.

Les dépenses présentées ne font l'objet d'aucun autre financement public. Le temps consacré au projet par les chercheurs et ingénieurs des partenaires est un apport en nature, non financé par l'AMI.

> **[À PRÉCISER : frais de gestion de l'Inria, à faire tenir sous le plafond de 100 k€.]**

#### **3.3.3 Risques anticipés**

* **Essoufflement de la communauté après le financement** : la gouvernance élargie, la maintenance partagée entre institutions et le plan de pérennisation sont préparés dès M11. L'objectif est qu'au moins trois institutions intègrent sndsTools dans leurs pratiques courantes.
* **Inadéquation aux besoins des utilisateurs** : les priorités sont fixées par des utilisateurs réguliers du SNDS (comité de pilotage, tickets publics, retours des ateliers).
* **Divergence entre plateformes** (Cnam, PDS, CASD) : tests automatisés sur plusieurs moteurs, échanges en amont avec la PDS sur la stack de la copie 2027.
* **Complexification du code** : revue systématique, conventions de code, développeur·se dédié·e à la cohérence technique.
* **Changement de licence** : accord à recueillir auprès d'un nombre limité de contributeurs identifiés (environ 10).
* **Disponibilité des partenaires** : un consortium large réduit la dépendance à une seule personne. Le recrutement d'un binôme dédié (PO et développeur) en est le principal levier.
* **Recrutement sur un contrat court (15 mois)** : fiches de poste diffusées dès l'annonce des lauréats via les réseaux des partenaires (Inria, Insee/SSP Hub, meetup SNDS, forum d'entraide de la PDS).

### **3.4 Accompagnement demandé à la PDS**

* Financement du product owner, du développeur et des actions d'animation.
* **Accès technique à la copie de la base principale du SNDS** (ou à son environnement de préproduction) pour valider l'exécution de sndsTools sur la plateforme de la PDS.
* Mise en relation avec la **Cnam** (mise à jour régulière du paquet sur le portail, où il est installé depuis novembre 2026), le **ReDSiam** (algorithmes de ciblage) et les autres lauréats BOAS travaillant sur la base principale.
* Appui aux **actions de communication** : salles à PariSanté Campus pour les sprints, relais sur le forum d'entraide et dans la newsletter de la PDS.
* Expertise open source (passage de licence) et miroir vers le GitLab BOAS.

### **3.5 Open science**

* Code ouvert depuis l'origine sur GitHub, revue par les pairs publique, décisions tracées dans les tickets.
* Licence permissive MIT ou Apache 2.0 (cf. 3.2.5).
* Documentation ouverte, données synthétiques ouvertes (dépôt `synthetic_snds`).
* Article logiciel en accès ouvert.
* Mention « Ce projet a été soutenu par la PDS dans le cadre de sa mission de soutien à l'innovation ».

### **3.6 Communication**

Engagement à la communication conjointe avec la PDS : oui. Fiche projet grand public jointe au dossier.

***

## **Pièces à joindre (checklist)**

* [ ] Formulaire en ligne complet (synthèse, objectifs, méthodologie)
* [ ] Annexe : présentation de l'équipe et des partenaires
* [ ] Tableur Excel de demande de financement (par grandes étapes)
* [ ] Information de l'organisme de tutelle (lettre d'intention si possible), **pour le chef de file et idéalement chaque partenaire**
* [ ] Fiche d'expression des besoins (EDB)
* [ ] Fiche projet grand public
* [ ] Annexe : références et liens

## **Annexe : projets similaires**

| Projet | Organisme de rattachement | Code ouvert | Maintenu activement (commits < 3 mois) | Langage | Moteur BDD | Contact |
| --- | --- | --- | --- | --- | --- | --- |
| **sndsTools** | Inria, Institut du Cerveau, Insee, AP-HM, Drees, Dares | https://github.com/SNDStoolers/sndsTools | oui | R (portage Python prévu) | Oracle (portail Cnam), DuckDB (Parquet, CSV), Spark | |
| Outils_SNDS | [Drugs-Safe-R](https://drugssafer.fr/), Bordeaux Population Health | https://gitlab.com/Drugs-Safe-R/Outils_SNDS | oui | SAS | Oracle (portail Cnam) | |
| Easy-SNDS | EHESS - Dauphine-PSL - Institut numérique en société | https://gitlab.com/easy_snds | oui | SAS | Oracle (portail Cnam) | Raphaël Fourchault |
| combicancer | Institut Curie, Health Data Hub | https://gitlab.com/healthdatahub/boas/institut-curie/combicancer | non (dernier commit le 15/01/2026) | Python (PySpark, notebooks Jupyter) | Spark (Hive, Parquet sur Azure) | |
| pysnds | Aix-Marseille Université (SESSTIM) | https://github.com/GuyomardMarie/pysnds/ | non (dernier commit le 11/12/2025) | Python / SQL | Spark (PySpark) | |
| Cartographie des pathologies en R | Cnam | https://gitlab.com/healthdatahub/boas/cnam/cartographie-des-pathologies/ | non (dernier commit le 31/03/2025) | R | Portail Cnam (rfcommun) | Victor Bret |
| sndskit | Epiconcept (société logicielle) | https://github.com/Epiconcept-Paris/sndskit | non (dernier commit le 30/09/2024) | Python (pandas) | Aucun (fichiers plats, plateforme HDH) | |
| Scalpel | Cnam, École polytechnique | https://github.com/X-DataInitiative/SCALPEL-Flattening | non (dernier commit le 10/09/2020) | Scala | Spark (Parquet) | |

## **Annexe : références**

* Dépôt : https://github.com/SNDStoolers/sndsTools
* Documentation : https://sndstoolers.github.io/sndsTools/
* Tutoriel AVC : https://sndstoolers.github.io/sndsTools/articles/tutoriel_avc.html
* Gouvernance : https://sndstoolers.github.io/sndsTools/articles/gouvernance.html
* Contribuer : https://sndstoolers.github.io/sndsTools/articles/contribuer.html
* Compte rendu de l'atelier EMOIS 2024 : https://entraide.health-data-hub.fr/t/compte-rendu-de-latelier-r-snds-tenu-au-congres-emois-2024/2071
* Meetup SNDS à l'ICM (26/01/2026) : https://info.m2dou.fr/_static/files/presentations/2026-01-26_sndsTools_ICM.pdf
* Journées de l'open source de l'Insee (16/06/2026) : https://ssphub.netlify.app/talk/2026-06-jdos/
