# 10 — Architecture Rust et trajectoire MVP → V1 → V3

## 1. Choix d'architecture

Le langage visé est **Rust**. L'interface est une **application web locale** : un serveur Axum écoute sur localhost et une page dans le navigateur sert d'interface à l'enseignant.

Cette architecture permet un usage mono-poste, une interface commune et une diffusion locale sans infrastructure en ligne. Elle ne nécessite pas de déploiement distant.

## 2. Séparation des responsabilités

### Noyau métier

Le noyau est pur et déterministe :

- règles de gestion et calculs ;
- types de décisions et de scénarios ;
- décimaux avec `rust_decimal` ;
- graine aléatoire et journal d'événements ;
- invariants et tests de référence.

Le noyau ne dépend pas du navigateur, du serveur HTTP ou de la base de données.

### Persistance

- SQLite pour les sessions actives et les données relationnelles ;
- instantanés JSON pour les archives portables ;
- sérialisation typée avec `serde` et validation de schéma ;
- exports CSV mensuels et par équipe.

### Serveur local

Axum expose les opérations de préparation, de saisie, de calcul, de consultation et d'export. L'accès est limité à localhost. Les opérations de calcul sont rejouables et traçables.

### Interface

L'interface propose :

- la préparation du scénario et des équipes ;
- la consultation des feuilles de décision ;
- la saisie ou le contrôle par l'enseignant ;
- l'exécution et la validation du mois ;
- la consultation des documents et des indicateurs ;
- l'import, l'export et l'archivage.

## 3. Organisation des modules

Les futurs agents de développement pourront travailler sur des modules délimités :

1. noyau de calcul et invariants ;
2. scénarios et nomenclatures ;
3. feuille de décision et contrôles ;
4. production, stocks et ressources humaines ;
5. demande, concurrence et score ;
6. finance, fiscalité et registre légal ;
7. documents et exports ;
8. persistance et archives ;
9. interface locale ;
10. tests, calibration et documentation.

Chaque module devra recevoir les fichiers de spécification correspondants, des critères d'acceptation et les invariants du fichier 08. Aucun agent ne devra coder avant la validation du cahier des charges.

## 4. MVP

Le MVP comprend :

- Vibe Surfing avec textes neufs et scénario surf ;
- application web locale en Rust/Axum ;
- une à six équipes et 6 à 12 mois ;
- décisions des quatre pôles ;
- achats, production, RH, marketing et finance du socle ;
- heures supplémentaires jusqu'à 25 % ;
- demande avec équipes actives uniquement ;
- coût standard et coût réel côte à côte ;
- IS activé selon la règle simplifiée choisie ;
- documents mensuels de base et explication du mois ;
- exports CSV ;
- archives en lecture seule et import exceptional avec nouvelle session ;
- tests d'invariants et rejeu déterministe.

Les modules optionnels restent désactivés. Les coefficients de référence validés et la table sociale modernisée sont des entrées obligatoires pour le scénario de référence.

## 5. V1

La V1 peut ajouter, après tests :

- journal des écritures exportable ;
- documents financiers avancés ;
- modules optionnels activables par scénario ;
- poursuite exceptionnelle plus robuste ;
- livret participant et fiches de TD finalisés ;
- score composite et exports enrichis.

Aucune fonction optionnelle n'est considérée terminée sans tests de non-régression du socle.

## 6. V3 et évolutions

La V3 comprend notamment :

- grille d'évaluation structurée et exportable ;
- analyses et tableaux de bord plus riches ;
- option multi-classes sur un même marché ;
- autres habillages de scénarios si le besoin est confirmé.

Les échéances sont définies après le MVP, sans promettre de date non validée.

## 7. Diffusion et licences

Le code est distribué sous **MIT**. Les documents, textes et scénarios nouveaux du projet sont distribués sous **CC BY 4.0**.

Les sources et les éventuels éléments tiers seront recensés dans un fichier de notices.

Les binaires cibles sont :

- Linux : AppImage idéalement ;
- Windows : version portable idéalement.

Le serveur local et les données restent sur le poste de l'utilisateur.

## 8. Exigences non fonctionnelles

- fonctionnement hors ligne après installation ;
- interface en français et documents A4 lisibles ;
- calculs déterministes et exportables ;
- sauvegardes et exports avant migration ;
- pas d'exposition du serveur sur le réseau ;
- messages d'erreur compréhensibles par un enseignant ;
- performances suffisantes pour six équipes et une session mensuelle.

## 9. Jalons de validation

1. Validation du présent cahier des charges par le commanditaire et l'enseignante référente.
2. Fourniture des coefficients saisonniers et de la table sociale modernisée.
3. Validation de l'architecture et des modules de travail.
4. MVP avec tests d'invariants et cas de référence.
5. Revue des documents imprimables avec l'enseignante référente.
6. Calibration sur juillet 2025 et validation en aveugle.
7. Diffusion des binaires et des licences.

## 10. Points encore ouverts

- valeurs chiffrées de la table sociale modernisée ;
- tableau des coefficients mensuels de référence validés ;
- règles datées exactes des acomptes d'IS ;
- contenu définitif des textes surf et des cinq produits ;
- archives PDF nécessaires uniquement pour une calibration fine ;
- modalités chiffrées de la prime de continuité et de la procédure de cessation.

Ces points sont suivis dans les fichiers correspondants et ne doivent pas être comblés par des valeurs inventées.
