# 02 — Univers et nomenclatures

## 1. Identité du nouveau jeu

Le nom retenu est **Vibe Surfing**. L'univers est celui du surf et des combinaisons de surf. Le moteur reste universel : un autre habillage pourra être défini par un nouveau scénario, sans modifier les calculs.

Le nom, les libellés, les textes, les illustrations et les scénarios sont entièrement nouveaux et rédigés pour Vibe Surfing.

## 2. Principes de paramétrage

Le logiciel distingue trois niveaux :

1. **Métascénario** : univers, listes de produits, règles générales et options disponibles.
2. **Scénario** : marché, période, situation initiale, taux, coefficients et paramètres pédagogiques.
3. **Jeu ou session** : équipes, décisions, mois écoulés, résultats et archives.

Chaque niveau possède un identifiant stable, une version et une date. Les paramètres applicables à un mois sont figés au moment du calcul et restent consultables après coup.

Les fichiers de scénario sont typés et validés. Le format canonique retenu est JSON avec schéma de validation ; une importation YAML peut être ajoutée si elle facilite la préparation par les enseignants.

## 3. Pôles de décision

La feuille de décision conserve quatre pôles :

- approvisionnements ;
- production et ateliers ;
- marketing ;
- administration et finance.

Chaque pôle comporte deux lignes de motivation obligatoires. Ces motivations alimentent la revue de direction et l'analyse des élèves, mais ne modifient pas les calculs.

## 4. Nomenclature de référence

La nomenclature de référence sert de modèle structurel pour le scénario surf :

| Objet | Nombre de référence | Règle |
| --- | ---: | --- |
| Produits finis | 5 | Noms surf à définir dans les textes neufs. |
| Matières premières | 6 | Néoprène et accessoires adaptés au surf, avec qualités et fournisseurs. |
| Fournisseurs | 4 | Prix, qualité et fiabilité de livraison paramétrables. |
| Ateliers en série | 3 | Découpe, assemblage, conditionnement. |
| Canaux de distribution | 4 | Direct, spécialisé, hypermarché, grande surface spécialisée. |
| Axes de communication | 5 | Prix, confort, résistance, esthétique, habillage, adaptés au surf. |
| Études payantes | 5 | Contenu et prix paramétrables. |

Le troisième atelier s'appelle **Conditionnement** dans les textes visibles. Les codes techniques internes peuvent différer si le dictionnaire de champs les documente.

Les noms exacts des cinq combinaisons de surf, les matières et les fournisseurs sont à rédiger dans les textes neufs. Aucun nom, texte ou illustration tiers ne doit être repris.

## 5. Produits, matières et ateliers

Chaque produit possède :

- une nomenclature de matières et des quantités de référence ;
- des temps normalisés par atelier ;
- un profil de qualité et d'attributs ;
- des canaux autorisés et des remises de canal ;
- des coefficients de saisonnalité mensuels ;
- des attentes du marché pour les axes de communication.

Les ateliers sont en série. La capacité d'un poste est exprimée en minutes par mois. L'investissement en postes ou en capacité est une décision distincte de la production du mois.

Les en-cours alpha et bêta sont suivis selon les étapes de transformation et valorisés selon les règles comptables du scénario.

## 6. Canaux et communication

Un produit peut utiliser au maximum deux canaux. Chaque canal a :

- une remise ou un taux de remise ;
- une sensibilité à la qualité ;
- une correspondance avec les attributs du produit ;
- des délais et conditions de paiement paramétrables.

Les axes de communication ne sont pas de simples bonus publicitaires. Chaque axe met en avant un attribut du produit ; le marché possède des attentes par produit et par canal. Un axe mal adapté ne produit pas d'effet commercial.

## 7. Études de marché

Cinq études restent disponibles dans le scénario de référence :

1. parts de marché en volume et en valeur ;
2. prix de vente des concurrents ;
3. satisfaction client ;
4. capacités et besoins des ateliers ;
5. besoin en fonds de roulement.

Le prix unitaire de 5 000 € du scénario de référence est paramétrable. L'achat d'une étude est une décision et une dépense traçable. Les informations ne sont pas affichées avant leur achat, sauf si le scénario les rend publiques.

## 8. Options de scénario

Les modules suivants sont **optionnels et activables par scénario**, seulement s'ils sont entièrement implémentés et testés :

- actions et obligations ;
- dépôt de marque ;
- assurances ;
- produits exceptionnels ;
- crédit-bail ou location de poste.

Ils sont désactivés dans le MVP. Leur activation ne doit pas modifier les règles du socle. Les produits exceptionnels restent exclus du score de performance d'exploitation et sont soumis à des bornes strictes.

La CVAE est explicitement hors périmètre pour l'instant.

## 9. Données sources à récupérer

Le scénario de référence doit contenir le tableau des **coefficients mensuels de saisonnalité validés par l'enseignante**. Ce tableau doit être fourni avant calibration ; aucune valeur provisoire ne doit être présentée comme les coefficients de référence.

La table sociale modernisée doit également être fournie : base de paie, indice de référence 100, catégories A/B/C, bornes autorisées et rapport au SMIC. Les valeurs historiques ne sont pas suffisamment cohérentes avec le choix de modernisation.
