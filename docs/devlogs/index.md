# 📓 Journal de Bord (Devlogs)

Bienvenue dans les coulisses techniques de **L'Atelier du Bois**.

Cette section documente l'évolution du projet, de l'initialisation des fondations jusqu'aux problématiques complexes de logistique et d'architecture. Chaque log retrace mes réflexions, les défis rencontrés et les choix technologiques effectués pour garantir une qualité professionnelle.

---

## 🚀 Chronologie du développement

### [Phase 1 : Fondations & Structure](01-fondations.md)

- Mise en place du catalogue, de la pagination et du filtrage dynamique.
- Choix des UUID Base 62 et optimisation des types de données SQL.

### [Phase 2 : Qualité & Évolutions](02-ratings-et-tests.md)

- Implémentation du système d'avis et calculs de moyennes.
- Introduction des premiers tests unitaires.

### [Phase 3 : L'Excellence Architecturale](03-le-grand-refacto.md)

- **Le Grand Refacto** : Passage au modèle Manager/Mapper.
- Standardisation des réponses API et RequestMappers.
- **[Hors-Série]** : [Ma méthodologie d'utilisation de l'IA](03-3-ia-workflow.md).

### [Phase 4 : Logique Métier Avancée](04-logic-shipments.md)

- Découpage des commandes en expéditions (Shipments).
- Calculs de colisage basés sur le poids et les dimensions.

### [Phase 5 : Robustesse & Transporteurs](05-search-and-carriers.md)

- Recherche insensible aux accents via PostgreSQL (`unaccent`).
- Architecture multi-transporteurs et suivi de colis.

---

> [!TIP]
> Si vous souhaitez comprendre ma manière de concevoir une API robuste, je vous recommande de commencer par le **[Devlog #3 (Le Grand Refacto)](03-le-grand-refacto.md)** qui détaille la structure actuelle du code source.
