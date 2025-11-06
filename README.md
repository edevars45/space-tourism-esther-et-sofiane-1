# Space Tourism — Esther & Sofiane (1)

Ce dépôt regroupe **7 étapes** du projet *Space Tourism* : `partie01` → `partie07`.  
Chaque dossier est un mini-projet autonome (certaines parties en **HTML/Blade**, d’autres en **Laravel**).

---

## 🗂 Structure

space-tourism-esther-et-sofiane-1/
├─ partie01/
├─ partie02/
├─ partie03/
├─ partie04/
├─ partie05/
├─ partie06/
└─ partie07/

yaml
Copier le code

> Chaque `partieXX` peut se lancer indépendamment.

---

## ✅ Prérequis

- **Git**
- **PHP ≥ 8.1**
- **Composer**
- (Suivant les parties) **Node/Yarn** et **MySQL/MariaDB**

> Sous Windows, **Laragon** (Apache + PHP + MySQL) simplifie la mise en route.

---

## ⚡ Démarrage rapide

1. **Cloner :**
   ```bash
   git clone https://github.com/edevars45/space-tourism-esther-et-sofiane-1.git
   cd space-tourism-esther-et-sofiane-1
Choisir une partie :

bash
Copier le code
cd partie03   # exemple
Lancer selon la techno :

A) Partie statique / Blade simple
PHP built-in :

bash
Copier le code
php -S localhost:8000 -t public
Ouvrir : http://localhost:8000

VS Code – Live Server : clic droit sur index.blade.php / index.html → Open with Live Server.

Laragon : placer le dossier dans C:\laragon\www\ puis accéder via le menu www.

B) Partie Laravel
bash
Copier le code
composer install
cp .env.example .env        # ou copy .env.example .env (Windows)
php artisan key:generate
# (si BD) configurer DB_* dans .env puis :
php artisan migrate --seed   # optionnel selon la partie
php artisan serve
→ http://127.0.0.1:8000

🧩 Notes
partie01 → partie07 : progression pédagogique (maquettes, composants, navigation, pages, animations, accessibilité…).

Chaque dossier peut avoir son propre README si nécessaire (consignes, captures, TODO).

🛠 Commandes utiles
bash
Copier le code
# Serveur PHP minimal (dossier public)
php -S localhost:8000 -t public

# Laravel
composer install
php artisan key:generate
php artisan migrate --seed
php artisan serve
👥 Auteurs
Esther — @edevars45

Sofiane

📄 Licence
Projet pédagogique — usage libre dans un cadre d’apprentissage.

🔗 Liens
Laragon : https://laragon.org

Composer : https://getcomposer.org

Laravel : https://laravel.com/docs

Git : https://git-scm.com/doc