# 08 — Invariants et tests

## 1. Objectif

Les tests protègent la cohérence comptable et pédagogique. Un moteur qui produit un bilan équilibré seulement grâce à une ligne d'équilibrage est refusé.

Les tests sont automatisés quand cela est possible et accompagnés de cas de référence lisibles par un enseignant.

## 2. Invariants de gestion

| ID | Invariant | Test attendu |
| --- | --- | --- |
| I01 | Le bilan est équilibré par les écritures et les soldes. | Aucun écart résiduel et aucune ligne bouchon. |
| I02 | Les quantités sont conservées entre entrées, productions, ventes, rebuts et stocks. | Aucun stock négatif inexplicable. |
| I03 | Les stocks de matières sont valorisés au CUMPP. | Les sorties et les valorisations suivent la règle du scénario. |
| I04 | La paie est cohérente avec les indices, la table sociale et les effectifs du mois. | Aucun ancien taux figé dans un scénario modernisé. |
| I05 | Les amortissements sont linéaires et commencent selon la règle de date d'entrée. | Dotation mensuelle et durée cohérentes. |
| I06 | La TVA suit les taux datés et le décalage de décaissement. | TVA collectée, déductible, due et payée sont distinguées. |
| I07 | L'IS et les acomptes sont calculés selon le registre. | L'IS n'est pas inactif sur un bénéfice imposable. |
| I08 | Les en-cours alpha et bêta sont suivis et valorisés selon les étapes. | Aucun en-cours perdu ou compté deux fois. |
| I09 | Le vieillissement et les provisions de stocks sont appliqués. | Règle 2 %/mois et qualité < 50 testées. |
| I10 | Les ventes ne dépassent pas les stocks disponibles. | Vente limitée au stock et écart affiché. |
| I11 | La production respecte la capacité normale et les heures supplémentaires. | Maximum de 125 %, majoration de 50 %, déficit affiché au-delà. |
| I12 | Les délais de paiement clients sont respectés. | Créances et encaissements suivent 0, 30, 45 ou 60 jours. |
| I13 | Le découvert est plafonné et tarifé. | Intérêts et autorisation sont traçables. |
| I14 | Les écritures sont en partie double. | Débits = crédits à l'arrondi prévu. |
| I15 | Une cession ne dépasse pas la valeur nette comptable disponible. | Aucun produit artificiel de cession. |
| I16 | Les mouvements d'effectif et de paie sont cohérents au mois. | Embauche au mois suivant, licenciement et démissions traçables. |
| I17 | La performance utilise le résultat d'exploitation. | Les produits exceptionnels ne gonflent pas le score. |
| I18 | La demande et les ventes sont non négatives. | Aucun volume négatif ou part de marché impossible. |
| I19 | Le nombre d'équipes actives est compris entre 1 et 6. | Aucun concurrent simulé ajouté. |
| I20 | À graine aléatoire, entrées et scénario identiques, le rejeu est identique. | Instantanés et journal identiques. |

## 3. Tests de non-régression des défauts comptables

Quatre tests bloquants spécifiquement :

1. **Bilan** : interdire toute ligne d'équilibrage et tout écart masqué.
2. **Stocks/résultat** : vérifier la conservation des quantités et la cohérence des valorisations.
3. **IS** : vérifier qu'un bénéfice imposable produit un IS et des écritures.
4. **Classement** : vérifier qu'une cession massive ou un produit exceptionnel ne peut pas améliorer le score d'exploitation.

Des bornes strictes sont appliquées aux exploits de paie et de cessions si les modules correspondants sont activés.

## 4. Niveaux de tests

### Tests unitaires

- arrondis et décimaux ;
- CUMPP ;
- heures supplémentaires ;
- qualité et rebuts ;
- saisonnalité ;
- utilité de demande ;
- TVA, IS et acomptes ;
- amortissements et provisions ;
- normalisation du score.

### Tests d'intégration

- enchaînement complet d'un mois ;
- enchaînement de 6 à 12 mois ;
- une à six équipes ;
- achat d'une étude et information payante ;
- modules optionnels activés et désactivés ;
- export CSV et documents ;
- import et poursuite exceptionnelle d'une archive.

### Tests de référence

- reconstitution du mois de juillet 2025 ;
- l'équipe de référence comme meilleure performance ;
- comparaison des ordres de grandeur : production, ventes, rebuts, coûts, prix et trésorerie ;
- validation en aveugle avant calibration finale.

### Tests de robustesse

- valeurs nulles, négatives et très grandes ;
- score avec résultat négatif ;
- session de durée différente de 12 mois ;
- données de scénario invalides ;
- archive incomplète ou version incompatible ;
- interruption et reprise sans perte de données.

## 5. Critères d'acceptation

Une version est acceptée lorsque :

- tous les invariants critiques passent ;
- les documents et les exports concordent avec l'instantané ;
- le rejeu est déterministe ;
- les quatre défauts comptables sont impossibles ;
- les modules optionnels ne modifient pas le socle lorsqu'ils sont désactivés ;
- les cas de 1 à 6 équipes fonctionnent ;
- les erreurs de saisie sont expliquées sans recommandation cachée.

## 6. Calibration

La calibration suit les étapes :

1. dépouillement des archives disponibles ;
2. reconstitution des formules ;
3. récupération des coefficients mensuels de référence validés ;
4. ajustement du modèle de demande ;
5. validation en aveugle ;
6. documentation des écarts restants.

Les PDF de juillet 2025 sont nécessaires pour une calibration fine au centime. Leur absence ne bloque pas les tests structurels avec des données de test clairement marquées.
