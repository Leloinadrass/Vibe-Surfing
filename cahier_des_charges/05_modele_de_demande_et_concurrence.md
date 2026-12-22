# 05 — Modèle de demande et concurrence

## 1. Principes

Les équipes qui jouent sont les concurrents. Il n'y a **aucun concurrent simulé** dans le scénario de référence.

Le marché est de taille fixe par produit et par mois, avec une saisonnalité. Les offres des équipes se disputent cette demande selon un modèle d'utilité lisible pour les élèves.

Si moins de 6 équipes participent, la demande reste celle d'un marché de 6 entreprises et est répartie entre les équipes actives. Il ne faut pas créer de faux concurrents pour conserver le nombre initial.

## 2. Demande totale

Pour chaque produit et chaque mois :

- une demande de base est définie par le scénario ;
- un coefficient mensuel de saisonnalité validé par le scénario est appliqué ;
- la saisonnalité est publiée par défaut et peut être masquée par scénario ;
- la demande totale reste non négative et ne dépend pas du nombre d'équipes actives.

Les coefficients mensuels de référence sont des données du scénario. Leur absence doit bloquer la calibration du scénario de référence, pas le fonctionnement technique avec un scénario de test explicitement fictif.

## 3. Utilité des offres

Chaque offre reçoit une utilité fondée sur :

- le prix net, remise de canal comprise ;
- la qualité du produit ;
- la notoriété ;
- la correspondance entre le produit et le canal ;
- la publicité globale et spécifique ;
- la correspondance des axes de communication avec les attributs et les attentes du marché.

Les pondérations sont paramétrables et documentées. Le modèle doit permettre d'expliquer pourquoi une offre a perdu des ventes, sans boîte noire.

L'élasticité au prix de référence est moyenne à forte : une hausse d'environ 10 % de prix correspond à une baisse de volume d'environ 15 à 20 %, toutes choses égales par ailleurs. Cette élasticité sert à calibrer le poids du prix dans l'utilité ; il ne doit pas être appliqué une seconde fois comme un multiplicateur indépendant.

## 4. Publicité

La publicité a un effet croissant à rendement décroissant. Son effet maximal est plafonné à **+25 % de volume**.

Un budget colossal ne peut donc pas acheter tout le marché. Les dépenses publicitaires sont tracées dans les charges et la trésorerie.

## 5. Qualité et canaux

La qualité influence fortement les canaux spécialisés et faiblement l'hypermarché. Sous 40/100, un produit est invendable dans les canaux sérieux, sauf exception explicitement paramétrée.

La qualité des matières, les rebuts, le vieillissement et les objectifs de production ont des effets cohérents sur la qualité commercialisée.

## 6. Notoriété et satisfaction

La notoriété et la satisfaction persistent d'un mois à l'autre avec une inertie modérée.

L'inertie doit permettre à une équipe de faire évoluer sa notoriété en moins de trois mois. La satisfaction du mois influence les ventes du mois suivant. Les variations sont expliquées dans le document du mois.

## 7. Axes de communication

Chaque produit a un profil d'attributs : prix perçu, confort, résistance, esthétique et habillage, adaptés au surf.

Chaque axe choisi met en avant un attribut. Le marché a des attentes par produit et par canal. Un bon choix rapporte ; un axe hors sujet ne rapporte rien ou peut dégrader la correspondance de l'offre.

## 8. Information et études payantes

Les parts de marché et les prix des autres équipes ne sont pas diffusés gratuitement en temps réel. Ils sont accessibles par les études payantes ou selon les règles de publication du scénario.

Les cinq études de référence sont :

1. parts de marché ;
2. prix de vente ;
3. satisfaction client ;
4. capacités et besoins des ateliers ;
5. besoin en fonds de roulement.

Leur prix de 5 000 € est paramétrable. Chaque achat est daté, facturé et disponible dans le journal.

## 9. Classement et score

Le score composite de référence est :

- 50 % résultat d'exploitation ;
- 20 % trésorerie ;
- 15 % chiffre d'affaires ;
- 15 % qualité.

Les quatre indicateurs bruts restent affichés. Les autres indicateurs demandés dans les notes — résultat net, capacité financière (BFRE et trésorerie), part de marché et capital — peuvent être affichés sans modifier les poids par défaut.

La normalisation doit gérer les valeurs nulles, négatives et les sessions de durées différentes. Elle est paramétrable, documentée et testée. Le score ne remplace pas l'évaluation de l'enseignant.

Les trois derniers mois sont pondérés selon la règle de fin de session. Une prime de continuité portant sur les stocks, les effectifs et les équipements est annoncée dès le début du jeu pour limiter les stratégies de liquidation ou de publicité excessive en fin de partie.

## 10. Difficulté et cessation d'activité

Une équipe en trésorerie négative persistante malgré un découvert ouvert suit une procédure de difficulté en deux mois. Elle devient un cas pédagogique, pas un simple écran d'erreur.

Les règles de cessation, de reprise et d'import d'une session sont distinguées dans le fichier 09.
