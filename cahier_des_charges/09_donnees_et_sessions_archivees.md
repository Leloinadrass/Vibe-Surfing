# 09 — Données et sessions archivées

## 1. Modèle de données

Les données sont organisées en trois niveaux :

- métascénario ;
- scénario ;
- session de jeu.

Chaque niveau a un identifiant, une version et des métadonnées de date. Les paramètres mensuels sont versionnés et conservés avec la session. Les marqueurs de préparation D-1 à D8 peuvent être utilisés pour tracer les changements avant le mois.

Le format canonique des échanges est JSON typé avec schéma de validation. SQLite assure la persistance locale ; les instantanés JSON assurent une archive portable et lisible.

## 2. Contenu d'une session

Une session contient :

- le scénario et ses versions ;
- la liste des équipes et leur situation initiale commune ;
- les décisions validées et leurs motivations ;
- les paramètres datés et le registre de taux ;
- les mois calculés et leurs instantanés ;
- le journal d'événements et la graine aléatoire ;
- les documents et exports générés ;
- les règles de fin de session et les indicateurs.

Les données nominatives sont minimales : nom d'équipe et, si nécessaire, nom du dirigeant. Aucun compte utilisateur distant n'est nécessaire.

## 3. Cycle de vie

Une session peut être :

1. en préparation ;
2. active ;
3. verrouillée après clôture de la classe ;
4. archivée.

En fonctionnement normal, une classe terminée ne rejoue pas. L'archive est consultable et exportable en lecture seule.

Une **importation et poursuite exceptionnelle** est possible pour dépanner en cas de contrainte externe. Elle exige :

- une confirmation explicite de l'enseignant ;
- la vérification de compatibilité des versions ;
- un nouvel identifiant de session ;
- la conservation intacte de l'archive source ;
- une trace de l'import et de la reprise.

L'import ne doit jamais écraser silencieusement une session existante.

## 4. Archives

Les archives sont classées par classe et par année. L'export complet permet de transférer une session sur un autre poste.

L'export comprend les données nécessaires à la consultation, au rejeu et aux exports tableur. Les fichiers temporaires ne sont pas présentés comme des archives validées.

Une sauvegarde locale régulière est recommandée. Le logiciel propose un export avant toute migration de version.

## 5. Exports et interoperabilité

Les exports mensuels par équipe sont au format CSV dès le MVP. Ils permettent :

- le tableur ;
- la grille d'évaluation future ;
- la préparation des exercices de TD ;
- la comparaison des décisions et des résultats.

Les exports conservent les identifiants de session, le mois, la version du scénario et la version des taux.

## 6. Déterminisme et rejeu

Le journal d'événements et la graine aléatoire permettent de rejouer un mois. Les paramètres utilisés sont ceux de la version enregistrée, pas ceux du registre actuel.

Une archive importée doit pouvoir être relue sans modification. Si une version future ne peut pas la lire, le logiciel affiche une erreur explicite et propose un export de secours.

## 7. Confidentialité et fonctionnement local

Le serveur écoute sur localhost et ne dépend pas d'un service en ligne. Les données restent sur le poste de l'enseignant.

L'application ne collecte pas de données personnelles et ne transmet pas les sessions à un service externe. Les exports sont sous le contrôle de l'utilisateur.

## 8. Qualité des données

À l'import, le logiciel vérifie :

- la présence des équipes et de la situation initiale ;
- la cohérence des mois et des décisions ;
- la version du scénario et du registre ;
- la présence des coefficients saisonniers obligatoires ;
- l'absence de stocks, écritures ou soldes incohérents.

Une archive incomplète est signalée. Elle ne doit pas être réparée par une ligne d'équilibrage ou une valeur inventée.
