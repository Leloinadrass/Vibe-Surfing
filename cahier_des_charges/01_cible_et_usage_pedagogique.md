# 01 — Cible et usage pédagogique

> Version de travail pour validation — aucun code n'a été écrit.

## 1. Objet du projet

**Vibe Surfing** est un nouveau jeu d'entreprise pédagogique destiné à des étudiants de licence DCG, de niveau bac+2 à bac+3. Il simule la gestion mensuelle de petites entreprises sur un marché de combinaisons de surf. Le moteur est générique ; l'univers surf, les noms, les textes et les scénarios sont nouveaux.

Le projet est entièrement nouveau : son nom, ses textes, ses illustrations, ses nomenclatures et ses scénarios sont rédigés pour Vibe Surfing.

## 2. Utilisateurs

| Utilisateur | Besoin principal |
| --- | --- |
| Enseignante référente | Préparer une classe, animer les séances, saisir ou contrôler les décisions, lire les résultats et évaluer les productions. |
| Élèves, en équipes | Prendre des décisions de gestion, justifier leurs choix et analyser les documents produits. |
| Commanditaire et futurs contributeurs | Modifier les scénarios, les taux, les règles et les documents sans réécrire le moteur. |

Le logiciel est prévu pour un usage **mono-poste enseignant**, sans serveur distant obligatoire et sans compte en ligne. Il doit pouvoir être partagé gratuitement.

## 3. Objectifs pédagogiques

Le jeu doit faire travailler notamment :

- la gestion commerciale : prix, canaux, publicité, qualité, notoriété et parts de marché ;
- les achats, les stocks, la production, les capacités, les ressources humaines et les coûts ;
- la comptabilité d'exploitation et les documents de synthèse ;
- la trésorerie, le BFR, la CAF, le seuil de rentabilité et le financement ;
- la TVA, l'impôt sur les sociétés, les charges sociales et les délais de paiement ;
- l'analyse écrite et la justification des décisions.

La priorité est l'**UE11 UGA1**, en comptabilité, finance, droit des sociétés et fiscalité. D'autres unités DCG pourront être mobilisées sans modifier le socle du jeu.

## 4. Format d'une session

- Une classe correspond à **un marché** ; le jeu multi-classes sur un même marché est une évolution ultérieure.
- Le nombre d'équipes dépend des effectifs de la classe, avec **au maximum 6 équipes**.
- La demande totale est calibrée pour **6 entreprises**. Si moins de 6 équipes jouent, les équipes actives se partagent cette même demande : chacune doit donc faire face à une demande plus forte. Il ne faut pas ajouter de concurrents simulés pour combler les places.
- Les achats de capacité de production sont une décision d'investissement des équipes. Ils servent à absorber cette demande supplémentaire.
- Une session comprend **6 à 12 mois simulés**, selon le nombre de séances disponibles. La durée est paramétrable ; 12 mois est la durée de référence, pas une obligation.
- Pour une classe, le scénario peut commencer fin décembre N-1, avec une situation initiale identique pour toutes les équipes.
- Le fonctionnement de référence est mensuel, tour par tour.

## 5. Déroulé pédagogique

1. L'enseignant prépare le métascénario, le scénario et l'état initial commun.
2. Chaque équipe reçoit une feuille de décision et dispose d'un temps de réflexion.
3. L'enseignant saisit ou contrôle les décisions, une feuille par équipe et par mois.
4. Le moteur exécute le mois et produit les documents de gestion.
5. La classe analyse les ventes, les coûts, la trésorerie, les stocks et les choix des autres équipes.
6. Les équipes préparent un exposé ou une analyse écrite.
7. L'enseignant évalue les résultats et les productions à partir des indicateurs fournis.

Une synthèse peut être affichée au vidéoprojecteur pour animer la correction, sans lancer de calcul supplémentaire.

## 6. Évaluation

Le logiciel fournit des **indicateurs bruts**, un **score composite paramétrable** et des exports de données. Il ne calcule pas la note finale des élèves.

Le score composite de référence utilise, par défaut :

- 50 % pour le résultat d'exploitation ;
- 20 % pour la trésorerie ;
- 15 % pour le chiffre d'affaires ;
- 15 % pour la qualité.

Les pondérations, les méthodes de normalisation et le traitement des valeurs négatives sont éditables et documentés. Les indicateurs bruts restent toujours visibles afin que l'enseignant puisse expliquer le score. La grille d'évaluation enrichie et exportable est une fonction de V3 ; un export CSV mensuel et par équipe est disponible dès le MVP.

## 7. Livrables pédagogiques

- livret participant entièrement réécrit avec les formules du nouveau moteur ;
- fiches produits, nomenclatures et aide en ligne ;
- feuilles de décision imprimables ;
- documents comptables, financiers et commerciaux ;
- explication automatique du mois ;
- exports pour le tableur et la préparation des exercices de TD.

Les textes pédagogiques sont validés par l'enseignante référente ; la structure et la cohérence technique sont prises en charge par le contributeur technique.

## 8. Hors périmètre de départ

- concurrence réseau ou jeu en ligne entre classes ;
- note automatique de l'exposé ;
- les défauts comptables suivants sont interdits : ligne d'équilibrage du bilan, incohérence stocks/résultat, IS inactif et exploits de cessions massives ;
- CVAE pour l'instant ;
- la reprise de noms, textes ou illustrations tiers.

## 9. Décisions intégrées au cahier des charges

Les réponses du tableau et les décisions RETENUES ont été confrontées. Les choix suivants font foi pour la rédaction :

- coûts standard et coût réel affichés côte à côte ;
- coefficients saisonniers mensuels **de référence validés** à récupérer, et non des coefficients inventés ;
- registre de taux 2026 éditable et daté ;
- calibrage de référence sur juillet 2025, avec l'équipe de référence comme meilleure performance ;
- taux d'épargne par défaut de 1,7 %, modifiable ;
- paie et indices à moderniser, avec une table sociale 2026 à renseigner ;
- taux réduit d'IS calculé selon une règle pédagogique simplifiée et expliquée, sans simulation des conditions légales complètes en MVP.

## 10. Données à renseigner avant calibration

Ces absences ne bloquent pas la rédaction de l'architecture, mais bloquent une calibration chiffrée fidèle :

1. tableau des coefficients mensuels de saisonnalité validés par l'enseignante ;
2. table sociale 2026 modernisée : base de paie, indice 100, catégories, bornes et rapport au SMIC ;
3. règles datées des acomptes d'IS et des échéances fiscales à utiliser dans le registre ;
4. si une calibration fine au centime est demandée, les archives PDF de juillet 2025.

Ces données doivent être versionnées et tracées dans les scénarios, jamais codées en dur dans le moteur.
