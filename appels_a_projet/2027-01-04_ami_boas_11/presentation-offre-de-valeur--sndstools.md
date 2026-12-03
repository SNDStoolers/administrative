**Package R pour une exploitation simplifiée, reproductible et collaborative du SNDS**

***

## **1. Contexte : le SNDS, une ressource sous-exploitée**

Le **Système National des Données de Santé (SNDS)** est la base de données santé française la plus complète, couvrant **68 millions d’individus** (99% de la population). La base principale du SNDS  intègre :

* **Les données de remboursement** (consultations, prescriptions, examens).
* **Les données hospitalières (PMSI)** (diagnostics, actes, séjours).
* **Les certificats de décès (CépiDc)**.

**Limites** :

* Absence de données cliniques détaillées (ex. résultats de labo, IMC, tabac, scores cliniques).
* Couvre uniquement les soins remboursés.

**Problématique actuelle** d'exploitation de la base :

* **Hétérogénéité des outils** : Scripts *ad hoc* (SAS/R), peu réutilisables, solution monolithique dépendant d'une infrastructure de calcul (Scalpel).
* **Manque de standardisation** : perte de temps, risques d’erreurs, frein à la reproductibilité.
* **Barrières à l’entrée** pour les nouveaux utilisateurs (chercheurs, médecins, statisticiens).

***

## **2. Vision : vers une utilisation collaborative et reproductible**

* **Élimination de la redondance**.
* **Garantie de qualité des requêtes**.
* **Enrichissement de l'écosystème** SNDS : ajouter plus d'opérationalisation des connaissances actuellement partagées sur le site documentaire ou le forum. 
* **Ecosystème SNDS fragmenté** avec de multiples acteurs (CNAM, EPI-PHARE, Santé Publique France, DREES, DSS, HAS, ARS, équipes URC cliniques, INCA, multiples équipes de recherche INRIA/INSERM/CLCC/Irdes...)
* **Créer du consensus** sur les bonnes manières d'utiliser la base 



## **3. La solution : sndsTools, un package R open-source**

### **Fonctionnalités Techniques Clés**

**Briques élémentaires** 

* Fonctions d'extraction par entrée métier (médicaments, consultations, diagnostic, ...)
* Utilitaires de mise en qualité : déduplication des identifiants bénéficiaires, déduplication des séjours
* Opérationnalise *l'utilisation historique* et actuellement majoritaire du SNDS sur le portail CNAM.
* Benchmark performant : pas de perte de vitesse vs. requêtes SAS *usuelles.*

**Documentation et transparence**

* Fonctions testées.
* Référence claire des paramètres, outputs, et logiques SNDS.
* Tutoriels pratiques (ex. [cas d’usage AVC](https://sndstoolers.github.io/sndsTools/pr-preview/pr-69/articles/tutoriel_avc.html)).

**Roadmap**

* Extension des champs couverts (PMSI, arrêts maladie, médicaments onéreux).
* Modèles partagés pour les pathologies majeures.
* Communauté collaborative : [GitHub](https://github.com/SNDStoolers/sndsTools), mailing-list (sndstools@inria.fr)
* **Requêtage uniformisé multi-plateformes (CNAM,** PDS, CASD).
* **Backend :** Uniformisation potentielle des formats de sortie type **SCALPEL** pour le pré-traitement des données vers une table dite événement de soins .

***

 **Bénéfices pour les utilisateurs**

| **Pour les chercheurs**                    | **Pour les institutions**          |
| ------------------------------------------ | ---------------------------------- |
| ✅ Gain de temps                            | ✅ Gain de temps                    |
| ✅ Réduction des erreurs                    | ✅ Interopérabilité                 |
| ✅ Reproductibilité / comparaison résultats | ✅ Facilite les recrutements junior |
|                                            |                                    |

## **4. Cas d’usage concrets**

1. **Épidémiologie** : Incidence de la sclérose en plaques. Partage de codes d'identifications des patients avec maladie donnée et de dates de diagnostic. 
2. **Évaluation thérapeutique** : Comparaison de traitements dans les maladies inflammatoires : constitution de multiples sous-cohortes par maladie inflammatoire (proriasis, MICI, arthrite rhumatoïde etc), ou par traitement (anti-TNF, anti-IL6, anti-IL17, anti-IL12/23 etc), et sur différentes périodes temporelles pour comaprer les modèles et évaluer leur validité externe.
3. **Prognostic** : Modélisation du pronostique à long terme du sepsis.
4. **Analyse des pratiques** : Variabilité régionale du dépistage du CMV.
5. **Impact et suivi des politiques** publiques : Évaluation des recommandations HAS, déterminants des arrêts de travail.





## **5. Une communauté qui ne demande qu'à s'impliquer**

* Ce projet est né en partant des besoins des utilisateurs SNDS : L'organisation d'un atelier[ R-SNDS au congrès d'épidémiologie Emois](https://entraide.health-data-hub.fr/t/compte-rendu-de-latelier-r-snds-tenu-au-congres-emois-2024/2071) a permis de formaliser le besoin d'un outil comme sndsTools. 
* Ce projet est porté par des acteurs impliqués dans l'écosystème depuis longtemps : 
  * 
  * Judith Abecassis, PI Inria, SoDa team : autrice de multiples [études SNDS et entrepôts de données de santé](https://scholar.google.com/citations?view_op=list_works&hl=fr&hl=fr&user=M055Oo8AAAAJ&sortby=pubdate), organisatrice du meetup SNDS.
  * Thomas Nedelec, PI Inria, Aramis team : auteur de [multiples études SNDS](https://scholar.google.fr/citations?hl=fr&user=DiLQ2X8AAAAJ&view_op=list_works&sortby=pubdate), organisateur du meetup SNDS.
  * Matthieu Doutreligne, statisticien-économiste à l'Insee : [contributeur à Scalpel](https://<https://github.com/X-DataInitiative/SCALPEL-Extraction>), [créateur du dictionnaire interactif des variables](https://<https://gitlab.com/healthdatahub/applications-du-hdh/dico-snds#auteurs>), auteur d'[études et code SNDS](https://<https://has-sante.pages.has-sante.fr/public/acces_precoces/>), auteur du [rapport EDSH](https://<https://www.has-sante.fr/jcms/p_3386123/fr/entrepots-de-donnees-de-sante-hospitaliers-en-france>).
* Anciens contributeurs : 
  * Thomas Soeiro, Statisticien AP-HM : Formateur R à la CNAM, [auteur du site documentaire bonnes pratiques sur le portail CNAM](https://<https://soeiro.gitlab.io/pepidoc/>), auteur d'[études et code SNDS](https://<https://soeiro.gitlab.io/pepidoc/publications.html>).
  * 
* Événements organisés autour du projet :
  * 2024-04-04 : Atelier[ R-SNDS au congrès d'épidémiologie Emois](https://entraide.health-data-hub.fr/t/compte-rendu-de-latelier-r-snds-tenu-au-congres-emois-2024/2071)
  * 2026-01-26 : Présentation à un [meetup SNDS, l'Institut du Cerveau](https://info.m2dou.fr/_static/files/presentations/2026-01-26_sndsTools_ICM.pdf)
  * 2026-06-16 : [Journées de l'open source, Insee SSPHub](https://ssphub.netlify.app/talk/2026-06-jdos/), (document du [programme en cours](https://docs.numerique.gouv.fr/docs/3aefd49c-3b71-4c32-8471-38dc09a1930e/))



## 6. Projets similaires 



* Outils_SNDS (https://gitlab.com/Drugs-Safe-R/Outils_SNDS), Drugs-Safe-R : développé activement, beaucoup de choses mais tout en sas
* combicancer (https://gitlab.com/healthdatahub/boas/institut-curie/combicancer), Institut Curie : 
* pysnds (github.com/GuyomardMarie/pysnds/), Aix-Marseille University : spark fonctions d'extraction de base avec un tuoriel, mélange python / SQL
* sndskit (https://github.com/Epiconcept-Paris/sndskit), société logicielle, one shot non maintenu
* Scalpel (https://github.com/X-DataInitiative/SCALPEL-Flattening), CNAM, Ecole Polytechnique, non maintenu
* Cartographie des pathologies en R (https://gitlab.com/healthdatahub/boas/cnam/cartographie-des-pathologies/), CNAM
* Easy-SNDS (https://hal.science/hal-05538116/, EHESS - Dauphine-PSL - Institut numérique en société, Raphaël Fourchault : projet de simplification (moins de variables et de tables) en SAS, non open source.



## Résumé

SndsTools facilite l'extraction d'assurés répondant à des critères complexes, en mobilisant plusieurs tables de la base principale du SNDS sans avoir à gérer soi-même les jointures.\
L'utilisateur formule une requête « métier », par exemple, les dispensations du médicament code N05AH04 (quetiapine) en janvier 2023, et les particularités de la base (jointures, filtres de qualité, etc.) sont gérées automatiquement par l'outil, sans que l'utilisateur ait besoin d'en maîtriser les subtilités (par exemple, exclure les majorations liées aux dispensations en pharmacie de garde).\
Grâce à cet outil, les bonnes pratiques et le code se partagent plus facilement entre équipes, le risque d'erreur (comme l'oubli d'un filtre) est réduit, et la prise en main de la base principale du SNDS est considérablement accélérée pour les nouveaux utilisateurs.



SndsTools est aujourd'hui mûr pour grandir au-delà de son équipe d'origine. Nous cherchons à fédérer une communauté de contributeurs et d'utilisateurs autour de l'outil : remonter des besoins, proposer de nouvelles requêtes métier, contribuer au code, ou simplement l'essayer sur vos propres cas d'usage. D'autres initiatives similaires existent également et il serait intéressant de voir si on peut développer un seul outil de façon collaborative, en partant de SndsTools ou d'un autre selon les choix techniques et les retours d'utilisateurs !
