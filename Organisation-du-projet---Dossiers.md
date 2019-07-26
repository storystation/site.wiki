# Dossiers
> N.B: Des `README` sont présents dans les dossiers pour ré-expliquer leurs utilitées.

## Dossier `/dist`
Dossier de build, créé automatiquement après la commande de build d'Angular (`ng build --prod`), le dossier est non commitable.

## Dossier `/e2e`
Dossier contenant les tests d'intégration, généré par Angular lors de la création de l'application.

## Dossier `/src`
Contenant toute l'application.

## Dossier `/src/app`
Contient toute la logique de l'application.

## Dossier `/src/app/core`
Dans ce dossier sont présents tous les éléments cœurs à l'application, les **composants**, ces composants sont partagés dans toutes les pages du site, par exemple la barre de navigation.

## Dossier `/src/app/pages`
Concentre toutes les pages de l'application.

## Dossier `/src/app/services`
Regroupe tous les fichiers permettant de faire des requêtes, l'utilité de faire ceci est que pour qu'une requête spécifique soit faite sur plusieurs pages, il suffit d'importer le fichier et d'utiliser la requête déjà préparée.

## Dossier `/src/assets`
Contient tous les éléments graphiques, comme les librairies, les polices, les scripts js supplémentaires, ...

## Dossier `/src/assets/icons`
Regroupe toutes les icônes de l'application (PWA  et site compris)

## Dossier `/src/environments`
Contient tous les environnements disponibles pour les différentes configurations (pour charger un environnement différent de celui de base, rajouter cette commande au `ng serve` => `ng serve --env=nouvelEnvironnement`).

## Dossier `/src/shared`
Contient tous les éléments partagés (scripts, ...) au sein de l'application.

## Dossier `/src/shared/interfaces`
Contient toutes les interfaces.