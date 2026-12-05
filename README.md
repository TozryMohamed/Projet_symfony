# 📚 BiblioManager

Application web de **gestion de bibliothèque** développée avec **Symfony 7.4**. Elle gère le catalogue, les réservations et les emprunts, et ajoute deux fonctions d'intelligence artificielle exécutées **en local** avec Ollama : une **recommandation de livres** en langage naturel et un **reporting intelligent** rédigé par un modèle de chat.

![Page d'accueil](docs/screenshots/accueil.png)

## Sommaire

- [Fonctionnalités](#fonctionnalités)
- [Rôles](#rôles)
- [Technologies](#technologies)
- [Installation](#installation)
- [Fonctions IA](#fonctions-ia)
- [Captures d'écran](#captures-décran)
- [Structure du projet](#structure-du-projet)
- [Documentation](#documentation)
- [Auteur](#auteur)

## Fonctionnalités

| Fonctionnalité | Description |
|---|---|
| Catalogue | Pagination (8 livres par page) et recherche sur le titre, l'auteur, l'éditeur et la catégorie |
| Disponibilité | Stock moins les emprunts en cours moins les réservations validées non expirées |
| Réservations | Demande par l'étudiant, validation ou refus par le personnel, expiration après 48 heures, conversion en emprunt |
| Emprunts | Création, retour, prolongation, statut calculé (En cours, En retard, Retourné) |
| Recommandation IA | Recherche sémantique puis choix par un modèle de chat |
| Reporting intelligent | Statistiques SQL puis analyse en quatre sections rédigée par un modèle de chat |
| Comptes | Inscription avec vérification par email, connexion par formulaire, redirection selon le rôle |

## Rôles

| Rôle | Zone d'accès | Fonctionnalités |
|---|---|---|
| Étudiant (`ROLE_ETUDIANT`) | `/etudiant/…` | Catalogue, fiche livre, réservations, emprunts, profil, recommandations IA |
| Bibliothécaire (`ROLE_BIBLIOTHECAIRE`) | `/bibliothecaire/…` | Gestion des livres, auteurs, éditeurs, catégories, réservations et emprunts |
| Administrateur (`ROLE_ADMIN`) | `/admin` (EasyAdmin) | Gestion des utilisateurs, du catalogue, des réservations et des emprunts, reporting intelligent |

## Technologies

| Technologie | Version | Rôle |
|---|---|---|
| PHP | ≥ 8.2 | Langage |
| Symfony | 7.4 | Framework |
| Doctrine ORM / DBAL | 3.7 / 4.5 | Persistance, migrations |
| MariaDB | 10.11 | Base de données |
| Twig | 3.30 | Templates |
| EasyAdmin | 5.10 | Interface d'administration |
| KnpPaginatorBundle | 6.11 | Pagination |
| Symfony AI | 0.15 | Agents, embeddings, recherche sémantique |
| Ollama | — | Exécution locale des modèles |
| Symfony Security, Rate Limiter, Cache | 7.4 | Accès, limitation de débit, cache |
| VerifyEmailBundle, Mailer | 1.18 / 7.4 | Vérification de l'email |
| Bootstrap, Bootstrap Icons | 5.3 / 1.11 | Interface (via CDN) |

## Installation

### Prérequis

- PHP 8.2 ou plus avec Composer
- MariaDB 10.11 (ou MySQL compatible)
- [Symfony CLI](https://symfony.com/download) (facultatif)
- [Ollama](https://ollama.com) pour les fonctions IA

### Étapes

```bash
# 1. Récupérer le projet
git clone https://github.com/<votre-utilisateur>/gest_biblio.git
cd gest_biblio

# 2. Installer les dépendances
composer install

# 3. Configurer l'environnement
cp .env .env.local
#   puis modifier .env.local : DATABASE_URL (base gestion_biblio) et le Mailer

# 4. Créer la base et le schéma
php bin/console doctrine:database:create
php bin/console doctrine:migrations:migrate

# 5. Télécharger les modèles IA
ollama pull qwen3.5:4b
ollama pull nomic-embed-text-v2-moe

# 6. Construire l'index vectoriel du catalogue
php bin/console app:index-books

# 7. Lancer le serveur de développement
symfony server:start        # ou : php -S 127.0.0.1:8000 -t public
```

L'application est ensuite accessible sur <http://127.0.0.1:8000>.

> **Note :** Ollama doit être démarré (`http://127.0.0.1:11434`) pour que la recommandation et le reporting IA fonctionnent. Le reste de l'application fonctionne sans lui.

## Fonctions IA

### Recommandation intelligente (étudiant)

L'étudiant décrit un sujet ou un besoin (par exemple « Apprendre PHP et Symfony »). Le service :

1. cherche jusqu'à 6 livres candidats par **recherche sémantique** (embeddings `nomic-embed-text-v2-moe`) ;
2. demande au modèle de chat `qwen3.5:4b` de choisir et de justifier les livres ;
3. vérifie en base les identifiants renvoyés, met le résultat en cache pendant une heure et l'affiche avec un lien vers chaque livre.

La demande est limitée à 10 requêtes par minute et par utilisateur, et la saisie de l'étudiant est traitée comme une donnée, jamais comme une instruction.

### Reporting intelligent (administrateur)

Les statistiques (emprunts par statut, évolution mensuelle, livres les plus empruntés) sont **calculées en SQL**, jamais par l'IA. Le modèle ne fait que les interpréter et rédige quatre sections : analyse générale, points forts, problèmes détectés et recommandations.

> ⚠️ Le modèle étant exécuté localement et de petite taille, relisez toujours l'analyse en la comparant aux compteurs du tableau de bord.

## Captures d'écran

### Accès au compte

| Connexion | Inscription |
|---|---|
| ![Login](docs/screenshots/login.png) | ![Register](docs/screenshots/register.png) |

### Espace étudiant : recommandation IA

| Recherche | Résultats |
|---|---|
| ![Recherche](docs/screenshots/recommandation-recherche.png) | ![Résultats](docs/screenshots/recommandation-resultats.png) |

### Espace bibliothécaire

![Tableau de bord bibliothécaire](docs/screenshots/bibliothecaire-dashboard.png)

### Espace administrateur

![Tableau de bord administrateur](docs/screenshots/admin-dashboard.png)

![Gestion des utilisateurs](docs/screenshots/admin-utilisateurs.png)

| Reporting IA (1/2) | Reporting IA (2/2) |
|---|---|
| ![Reporting 1](docs/screenshots/admin-reporting-1.png) | ![Reporting 2](docs/screenshots/admin-reporting-2.png) |

## Structure du projet

```
gest_biblio/
├── config/            # Configuration (security, ai, rate_limiter, doctrine…)
├── src/
│   ├── Controller/    # 24 contrôleurs, dont 9 pour EasyAdmin
│   ├── Entity/        # 7 entités Doctrine
│   ├── Repository/    # 8 repositories
│   ├── Service/       # BookIndexer, BookRecommenderService, ReportingService…
│   ├── Command/       # app:index-books
│   └── Migrations/    # 5 migrations
├── templates/         # 56 templates Twig
└── assets/            # admin.css, app.css
```

## Documentation

Le rapport technique complet (modélisation, emprunts, réservations, IA, EasyAdmin, architecture) est fourni dans le dépôt : `Rapport_BiblioManager.docx`.

## Auteur

**TOZRI Mohamed**, ISET SFAX, année universitaire 2026.
Encadrant : Mr CHARFI Faiez

## Licence

À définir.
