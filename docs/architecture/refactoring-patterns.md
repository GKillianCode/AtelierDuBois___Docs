# Évolution de l'Architecture : Du Service au Manager

Au cours du développement, la structure initiale `Controller <-> Service <-> Repository` a montré ses limites (Services "fourre-tout"). Un refactoring complet a été opéré pour adopter des patterns plus granulaires.

## 🏗️ Nouveaux Patterns implémentés

- **Managers :** Responsables exclusifs des opérations CRUD et de l'interaction avec les Repositories. Ils portent la logique de persistance (ex: `validateAndSave`).
- **Mappers :** Dédiés à la transformation bidirectionnelle `Entity <-> DTO`. Cela isole la logique de présentation de la logique de données.
- **Traits :** Utilisés pour la réutilisabilité horizontale (ex: gestion automatique des `createdAt`/`updatedAt` et factorisation du `validateAndSave`).
- **Utils :** Classes utilitaires pures pour des besoins structurels (génération UUID Base 62, méta-données de pagination).

## 🧠 Pourquoi ce choix ?

Cette structure réduit drastiquement la **dette technique**. En séparant les responsabilités, chaque classe devient plus courte, plus lisible et, surtout, beaucoup plus simple à tester unitairement.
