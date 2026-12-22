# 07 — Registre légal et fiscalité éditable

## 1. Principe

Aucun taux ou règle juridique important n'est codé en dur dans le moteur. Le **registre légal** contient les paramètres datés, leurs sources, leur version et leur domaine d'application.

Le registre est modifiable par un utilisateur autorisé. Une modification crée une nouvelle version et ne réécrit pas les sessions déjà calculées.

Le logiciel est un outil pédagogique. Il ne remplace pas une validation juridique ou fiscale professionnelle.

## 2. Structure d'une entrée

Chaque entrée comprend au minimum :

- identifiant stable et libellé ;
- catégorie : TVA, IS, social, épargne, paiement, stocks ou amortissement ;
- valeur, unité et taux ;
- date d'effet et date de fin éventuelle ;
- pays, territoire et contexte d'application ;
- source et date de consultation ;
- version du registre et date de validation ;
- scénario ou sessions auxquels elle s'applique ;
- commentaire pédagogique éventuel.

Les paramètres mensuels peuvent avoir des valeurs différentes. Les documents affichent la version utilisée.

## 3. Registre 2026 de référence

Les valeurs suivantes sont les points de départ à valider et à documenter :

| Domaine | Valeur de référence | Traitement |
| --- | --- | --- |
| TVA | 20 %, 10 %, 5,5 %, 2,1 % | Taux éditables par nature d'opération. |
| IS normal | 25 % | Calcul activé. |
| IS réduit | 15 % jusqu'à 42 500 € | Règle pédagogique simplifiée automatique avec explication en MVP. |
| Contribution sociale sur l'IS | 3,3 % si CA > 7 630 000 €, abattement 763 000 € | Paramétrable ; activation à préciser dans le scénario. |
| Compte sur livret | 1,7 % au 01/08/2026 | Taux modifiable ; plafond de 22 950 € à titre de repère. |
| SMIC | 12,31 €/h et 1 867,02 €/mois au 01/06/2026 | Base de la table sociale modernisée à renseigner. |
| SMIC antérieur | 12,02 €/h et 1 823,03 €/mois au 01/01/2026 | Historique daté. |
| Charges patronales | Environ 45 % pour les non-cadres, avec allègement général jusqu'à 1,6 SMIC | Table sociale à documenter, pas une formule unique figée. |
| Délais de paiement | 60 jours nets ou 45 jours fin de mois selon la règle applicable | Choix 0, 30, 45 ou 60 jours avec alerte de cohérence. |
| Vieillissement des stocks | 2 %/mois | Règle de référence éditable. |

Le compte est appelé **compte sur livret**. Il ne s'agit pas d'un livret d'épargne réservé aux particuliers. Le taux et le plafond sont des paramètres du scénario.

## 4. IS et acomptes

Le MVP applique une simplification pédagogique :

- IS normal ou réduit selon les paramètres du scénario ;
- ligne d'explication du calcul ;
- pas de vérification complète des conditions légales d'éligibilité au taux réduit.

Les acomptes sont activés et leurs taux, assiettes et échéances sont lus dans le registre daté. La règle historique de 25 % de l'IS N-1 ne doit pas être réutilisée sans inscription explicite dans un scénario rétro.

Les règles exactes des acomptes 2026 restent une donnée à renseigner avant calibration fiscale fine.

## 5. Règles sociales modernisées

Le choix de moderniser les salaires et les indices impose une table sociale propre :

- base de paie mensuelle de l'indice 100 ;
- catégories A, B et C ;
- indice minimal et maximal ;
- rapport au SMIC et date d'effet ;
- règles d'embauche, de licenciement et de démission.

Les anciennes bornes de 90 à 140 ne sont pas conservées comme une contrainte incompatible avec le plancher SMIC. Les nouvelles valeurs doivent être fournies avant calibration. Le moteur signale un indice inférieur au plancher sans bloquer la décision, sauf option bloquante explicite.

## 6. Scénario rétro 2004

Un scénario historique peut conserver, de manière isolée :

- TVA 19,6 % ;
- IS 33 1/3 % et ses acomptes ;
- charges patronales 40 % et impôt sur les salaires 5 % ;
- indice 100 = 1 100 € brut mensuel ;
- livret 3,5 % ;
- amortissements linéaires des postes sur 60 mois et constructions sur 240 mois ;
- autres taux et conditions du scénario historique.

Ce scénario est une comparaison pédagogique, pas le réglage par défaut de Vibe Surfing.

## 7. TVA, IS et écritures

Le moteur suit séparément :

- TVA collectée sur les ventes ;
- TVA déductible sur les achats et immobilisations lorsque le scénario le prévoit ;
- TVA due et son décaissement au mois suivant selon le registre ;
- IS, acomptes et liquidation ;
- charges et écritures en partie double.

Chaque calcul fiscal produit une trace permettant d'expliquer le montant affiché.

## 8. Paiements, découverts et financement

Les délais clients sont des décisions d'équipe dans les limites du scénario. Le banquier applique des critères lisibles et motive son refus.

L'autorisation de découvert est trimestrielle, plafonnée et visible. Les intérêts sont calculés et affichés chaque mois selon le taux daté.

L'épargne, les emprunts, les assurances et les locations ne sont exécutés que si le module correspondant est activé.

## 9. CVAE et autres exclusions

La CVAE est hors périmètre pour l'instant. Elle ne doit pas apparaître comme une fonction disponible dans le MVP ou la V1.

## 10. Validation avant calibration

Avant de présenter les résultats comme réalistes, l'enseignante référente doit valider :

1. la table sociale modernisée ;
2. les coefficients mensuels de référence validés ;
3. les règles datées des acomptes d'IS ;
4. les taux et leur source dans le registre ;
5. les règles simplifiées choisies, afin qu'elles soient explicitement identifiées comme telles.
