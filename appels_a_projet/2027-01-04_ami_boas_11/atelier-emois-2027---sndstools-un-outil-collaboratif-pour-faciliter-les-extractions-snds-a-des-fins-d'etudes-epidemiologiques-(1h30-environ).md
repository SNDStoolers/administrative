## **1. Présentation du contexte et des objectifs de notre démarche  (5 min)**

### 1.1 Rappels rapides sur le SNDS 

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

### **1.2. Nos objectifs : vers une utilisation collaborative et reproductible**

* **Élimination de la redondance**.
* **Garantie de qualité des requêtes**.
* **Enrichissement de l'écosystème** SNDS : ajouter plus d'opérationalisation des connaissances actuellement partagées sur le site documentaire ou le forum. 
* **Rassembler un ecosystème SNDS fragmenté** avec de multiples acteurs (CNAM, EPI-PHARE, Santé Publique France, DREES, DSS, HAS, ARS, équipes URC cliniques, INCA, multiples équipes de recherche INRIA/INSERM/CLCC/Irdes...)
* **Créer du consensus** sur les bonnes manières d'utiliser la base 



## **2. Présentation : Comparaison des différents projets / solutions existantes (10 min)**

Une comparaison des objectifs, champs et fonctionnalités couverts par les projets similaires. Jusqu'ici, les projets identifiés sont les suivants. Nous y ajouterons ceux identifiés par le sondage récent de la PDS (résultats en cours).



* Outils_SNDS (https://gitlab.com/Drugs-Safe-R/Outils_SNDS), Drugs-Safe-R : développé activement, beaucoup de choses mais tout en sas
* combicancer (https://gitlab.com/healthdatahub/boas/institut-curie/combicancer), Institut Curie
* pysnds ([github.com/GuyomardMarie/pysnds/](https://github.com/GuyomardMarie/pysnds/)), Aix-Marseille University : spark fonctions d'extraction de base avec un tutoriel, mélange python / SQL
* sndskit (https://github.com/Epiconcept-Paris/sndskit)
* Scalpel (https://github.com/X-DataInitiative/SCALPEL-Flattening), CNAM, Ecole Polytechnique
* Cartographie des pathologies en R (https://gitlab.com/healthdatahub/boas/cnam/cartographie-des-pathologies/), CNAM



## **3. Présentation de sndsTools (10 min)**



**Briques élémentaires** 

* Fonctions d'extraction par entrée métier (médicaments, consultations, diagnostic, ...)
* Utilitaires de mise en qualité : déduplication des identifiants bénéficiaires, déduplication des séjours
* Opérationnalise *l'utilisation historique* et actuellement majoritaire du SNDS sur le portail CNAM.
* Benchmark performant : pas de perte de vitesse vs. requêtes SAS *usuelles.*

**Documentation et transparence**

* Fonctions testées sur données avec un format SNDS (schéma formel de la PDS).
* Référence claire des paramètres, outputs, et logiques SNDS.
* Tutoriels pratiques (ex. [cas d’usage AVC](https://sndstoolers.github.io/sndsTools/pr-preview/pr-69/articles/tutoriel_avc.html)).

**Roadmap**

* Extension des champs couverts (HAD, ciblage par acte CCAM).
* Modèles partagés pour les pathologies majeures.
* Communauté collaborative : [GitHub](https://github.com/SNDStoolers/sndsTools), mailing-list ([sndstools@inria.fr](mailto:sndstools@inria.fr))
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

## **4. Atelier**  

### **4.1 - Cas d’usage concrets (30 min)**

* Par groupe (de 3 à 5 selon participants), apporter son cas d'étude (existante ou en cours) : **Épidémiologie**, **évaluation thérapeutique, étude pronostique, analyse des pratiques**, **impact et suivi des politiques** publiques : Évaluation des recommandations HAS, déterminants des arrêts de travail.
* La confronter à l'API existante de sndsTools (par exemple à l'aide de l'IA) : Identifier ce qui pourrait être fait facilement avec le package, ce qui est fait mais avec des choix différents, ce qui manque mais serait simple à mettre en place, ce qui manque et qui demande des changements plus profonds. 
* Ouvrir des issues correspondantes sur le projet sndsTools

### **4.2 - Restitution (20 min)**

* Prendre deux groupes qui ont identifié pas mal de choses et leur faire présenter leurs demandes pour la suite du projet. 



***

## **Les membres actuels de la communauté**

* Ce projet est né en partant des besoins des utilisateurs SNDS : L'organisation d'un atelier[ R-SNDS au congrès d'épidémiologie Emois](https://entraide.health-data-hub.fr/t/compte-rendu-de-latelier-r-snds-tenu-au-congres-emois-2024/2071) a permis de formaliser le besoin d'un outil comme sndsTools. 
* Ce projet est porté par des acteurs impliqués dans l'écosystème depuis longtemps : 
  * Thomas Soeiro, Statisticien AP-HM : Formateur R à la CNAM, [auteur du site documentaire bonnes pratiques sur le portail CNAM](https://<https://soeiro.gitlab.io/pepidoc/>), auteur d'[études et code SNDS](https://<https://soeiro.gitlab.io/pepidoc/publications.html>).
  * Judith Abecassis, PI Inria, SoDa team : autrice de multiples [études SNDS et entrepôts de données de santé](https://scholar.google.com/citations?view_op=list_works&hl=fr&hl=fr&user=M055Oo8AAAAJ&sortby=pubdate), organisatrice du meetup SNDS.
  * Thomas Nedelec, PI Inria, Aramis team : auteur de [multiples études SNDS](https://scholar.google.fr/citations?hl=fr&user=DiLQ2X8AAAAJ&view_op=list_works&sortby=pubdate), organisateur du meetup SNDS.
  * Matthieu Doutreligne, statisticien-économiste à l'Insee : [contributeur à Scalpel](https://<https://github.com/X-DataInitiative/SCALPEL-Extraction>), [créateur du dictionnaire interactif des variables](https://<https://gitlab.com/healthdatahub/applications-du-hdh/dico-snds#auteurs>), auteur d'[études et code SNDS](https://<https://has-sante.pages.has-sante.fr/public/acces_precoces/>), auteur du [rapport EDSH](https://<https://www.has-sante.fr/jcms/p_3386123/fr/entrepots-de-donnees-de-sante-hospitaliers-en-france>).
* Événements organisés autour du projet :
  * 2024-04-04 : Atelier[ R-SNDS au congrès d'épidémiologie Emois](https://entraide.health-data-hub.fr/t/compte-rendu-de-latelier-r-snds-tenu-au-congres-emois-2024/2071)
  * 2026-01-26 : Présentation à un [meetup SNDS, l'Institut du Cerveau](https://info.m2dou.fr/_static/files/presentations/2026-01-26_sndsTools_ICM.pdf)
  * 2026-06-16 : [Journées de l'open source, Insee SSPHub](https://ssphub.netlify.app/talk/2026-06-jdos/) : Dix pull requests et treize issues, par six contributeurs venant de la Drees, la Dares et l'Inria.
