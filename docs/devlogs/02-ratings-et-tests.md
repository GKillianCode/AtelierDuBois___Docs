# Devlog #2 : Ratings et Qualité Logicielle

**Focus :** Implémentation du système d'avis et mise en place des premiers tests.

### Ce qui a été mis en place :

- **Système de Notation** : Récupération paginée des avis (notes + commentaires) d'un produit via Doctrine.
- **Filtres de Ratings** :
  - Filtrage par date de publication.
  - Filtrage par note spécifique (ex: afficher uniquement les avis 4 ou 5 étoiles).
- **Tests Unitaires** : Couverture initiale des composants critiques :
  - Logique de gestion des produits.
  - Algorithmes de calcul des moyennes de notation.
