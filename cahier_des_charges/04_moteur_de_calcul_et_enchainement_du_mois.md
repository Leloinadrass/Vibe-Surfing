# 04 — Moteur de calcul et enchaînement du mois

## 1. Exigences générales

Le moteur est pur, déterministe et rejouable. À graine aléatoire identique, scénario et décisions identiques, il produit les mêmes résultats.

Les calculs utilisent des décimaux à précision maîtrisée, avec des règles d'arrondi documentées. Les montants et les pourcentages ne sont pas mêlés dans les mêmes types de calcul.

Chaque mois produit un journal d'événements et un instantané complet. Le journal permet de retrouver l'origine d'un montant et de rejouer le mois.

## 2. Séquence canonique

L'ordre ci-dessous fait foi pour le MVP. Tout écart devra être explicitement paramétré et testé.

1. **Ouverture** : charger la situation du mois précédent, les paramètres datés et les décisions validées.
2. **Ressources humaines** : appliquer les embauches, licenciements, démissions et la paie du mois.
3. **Approvisionnements** : enregistrer les commandes, les livraisons et les consommations ; mettre à jour les stocks et leur coût unitaire moyen pondéré après approvisionnement (CUMPP).
4. **Production** : calculer les besoins en minutes, appliquer les capacités et les heures supplémentaires, produire et calculer la qualité.
5. **Marché et ventes** : calculer la demande, répartir les ventes entre les équipes actives, appliquer les canaux et limiter les ventes aux stocks disponibles.
6. **Finance** : comptabiliser les encaissements, décaissements, études, épargne, emprunts, découvert et investissements.
7. **Comptabilité** : calculer les charges, dotations, provisions, TVA, IS, le résultat et les écritures.
8. **Clôture** : produire le bilan, le compte de résultat, la trésorerie et les indicateurs ; vérifier les invariants.
9. **Publication** : générer les documents, l'explication du mois, les exports et l'archive de la session.

Les dépendances entre étapes sont explicites. Une étape ne doit pas modifier silencieusement une étape déjà calculée.

## 3. Ressources humaines et paie

- Un indice supérieur à 100 améliore la performance du service avec un rendement décroissant.
- Un indice inférieur à 100 dégrade la performance et peut provoquer des démissions selon une probabilité mensuelle croissante, annoncée dans le livret.
- L'embauche est effective le mois suivant.
- Le licenciement est immédiat et coûte trois mois de salaire brut.
- Aucun licenciement n'est autorisé pendant les trois premiers mois simulés.
- La table sociale modernisée du scénario définit la base de paie, l'indice 100, les catégories et les bornes. Les anciennes valeurs figées de 11 € par indice ne sont pas utilisées pour le scénario modernisé.
- Un indice inférieur au plancher SMIC produit un avertissement, pas un blocage, sauf activation d'une règle bloquante explicite.

Les démissions et leurs effets sont déterministes à graine donnée et traçables dans le journal.

## 4. Achats, livraisons et stocks

- Les commandes sont livrées selon le délai et la fiabilité du fournisseur du scénario.
- Les prix matières dépendent du prix de base et de la qualité.
- Les stocks de matières sont valorisés au CUMPP.
- Les quantités sont conservées avec une traçabilité des entrées, sorties et rebuts.
- Le vieillissement des matières et produits finis suit le registre du scénario ; la règle de référence est de 2 % par mois.
- Une provision automatique est calculée lorsque la qualité est inférieure à 50, avec une dotation complémentaire éventuelle si le scénario l'autorise.

Les stocks de matières, les stocks de produits finis, les en-cours et le compte de résultat doivent rester cohérents.

## 5. Production et capacités

Les minutes nécessaires sont calculées à partir des objectifs de production et des nomenclatures.

- Capacité normale : minutes disponibles des postes.
- Heures supplémentaires : jusqu'à 25 % de la capacité normale.
- Coût des minutes supplémentaires : majoration de 50 %.
- Au-delà de la capacité maximale : production écrêtée, déficit affiché.

La note de qualité du produit fini est une moyenne pondérée des quantités de matières utilisées, avec l'effet de l'objectif de qualité et un plafond lié à la qualité des matières. Une bonne qualité de finition ne peut pas compenser des matières de mauvaise qualité.

## 6. Coûts standard et coût réel

Deux colonnes sont affichées côte à côte :

1. **coût standard aux normes** ;
2. **coût réel avec charges fixes et charges indirectes imputées**.

L'ensemble des charges indirectes du mois est réparti au prorata des coûts directs, selon la règle retenue. Le taux d'indirects est visible et réglable dans le registre du scénario.

Le facteur observé dans l'archive, `k = 1 + charges fixes du mois / coûts directs de production`, est une conséquence du mécanisme, pas un paramètre à fixer arbitrairement. Les écarts entre coût standard et coût réel sont expliqués dans les documents.

## 7. Ventes et encaissements

La demande est calculée selon le fichier 05. Les ventes sont :

- non négatives ;
- limitées au stock disponible après production et stocks d'ouverture ;
- réparties entre les équipes actives selon leurs offres ;
- affectées par les remises de canal et les délais de paiement.

Les créances clients sont calculées selon le délai choisi. Les encaissements et la TVA sont suivis séparément afin de relier le compte de résultat et la trésorerie.

## 8. Finance

Le moteur gère :

- les disponibilités et les créances ;
- le compte sur livret, avec le taux 1,7 % modifiable par défaut ;
- les emprunts et leurs échéances ;
- l'autorisation de découvert trimestrielle, plafonnée et tarifée ;
- les critères lisibles d'accord ou de refus du banquier, avec motivation affichée ;
- les études payantes et les investissements.

Le banquier n'accepte pas automatiquement toute demande. Les critères reposent sur l'excédent, les capitaux propres et la capacité de remboursement.

Les modules optionnels ne sont exécutés que s'ils sont activés et validés.

## 9. Amortissements et immobilisations

Les amortissements sont linéaires sur la durée du scénario. La règle de référence issue de l'archive est une dotation mensuelle dès le mois d'achat, sans prorata. La date d'entrée, la durée et la dotation du mois sont visibles et exportables.

Les acquisitions, cessions et locations sont tracées. Une cession ne peut pas dépasser la valeur nette comptable disponible.

## 10. Fiscalité et comptabilité

- TVA collectée et déductible selon les taux datés ; la TVA due est décaissée selon le décalage du registre, avec M+1 comme règle de référence.
- IS activé avec les taux du registre 2026.
- Le taux réduit de 15 % est appliqué selon la règle pédagogique simplifiée choisie et une ligne explique le calcul ; les conditions légales complètes ne sont pas simulées en MVP.
- Les acomptes sont activés et paramétrés par le registre daté. Leur règle ne doit pas reprendre silencieusement celle de 2004.
- Les écritures sont en partie double et exportables au format CSV en V1.
- Aucun compte ou ligne d'équilibrage artificiel n'est autorisé pour forcer le bilan.

## 11. Clôture et indicateurs

La clôture calcule :

- bilan et compte de résultat ;
- tableau de trésorerie ;
- CAF, BFR et seuil de rentabilité ;
- indicateur de performance et score composite ;
- explication factuelle des variations du mois.

Le score de performance utilise le résultat d'exploitation et reste insensible aux produits exceptionnels. Les indicateurs bruts sont conservés avec le score.

## 12. Validation du mois

Le mois n'est publié que si les invariants du fichier 08 sont satisfaits. En cas d'écart, le logiciel affiche l'erreur, le champ concerné et l'étape de calcul. Il ne masque pas l'écart avec une ligne de régularisation.
