# 🛠️ Guide d'installation globale

Ce guide vous accompagne dans la mise en place de l'écosystème complet du laboratoire **L'Atelier du Bois**.

## 📦 Récupération des projets

Le projet est divisé en deux parties distinctes. Vous pouvez cloner les dépôts via les liens suivants :

- **Backend (Symfony 7) :** [Repository GitHub](https://github.com/GKillianCode/AtelierDuBois___Backend)
- **Frontend (Vue.js/Vite) :** [Repository GitHub](https://github.com/GKillianCode/AtelierDuBois___Frontend)

---

## 📂 Structure des répertoires

Pour assurer le bon fonctionnement des communications entre les services, il est recommandé de suivre cette arborescence :

1. Créer un répertoire racine (ex: `AtelierDuBois/`).
2. À l'intérieur, créer deux sous-répertoires : `backend/` et `frontend/`.
3. Cloner chaque projet dans son dossier respectif.

```text
AtelierDuBois/
├── backend/   <-- Clone du repo Backend
└── frontend/  <-- Clone du repo Frontend
```

---

## 🚀 Procédures de démarrage

Une fois les sources récupérées, suivez les guides spécifiques :

| Composent                    | Guide détaillé                                      |
| ---------------------------- | --------------------------------------------------- |
| Server API & base de données | [Installation Backend](./installation-backend.md)   |
| Interface utilisateur        | [Installation Frontend](./installation-frontend.md) |

> [!TIP]
> Il est conseillé de configurer et démarrer le Backend en premier afin que l'API soit disponible dès le lancement du Frontend.
