# Cityplay

Cityplay est une application de chasse au trésor urbaine : les joueurs résolvent des énigmes liées à des lieux réels (Cotonou, Porto-Novo…), seuls ou en équipe, en temps réel. Un panneau d'administration permet de gérer les villes, les lieux et les énigmes.

**Stack :** Laravel 12 (PHP 8.2+) · Vue 3 + Inertia.js · Tailwind CSS · PrimeVue · Leaflet · Laravel Reverb (WebSockets) · PostgreSQL

Pour l'architecture détaillée (modèles, routes, contrôleurs), voir [DOCUMENTATION_PROJET.md](DOCUMENTATION_PROJET.md).

---

## Sommaire

1. [Prérequis](#1-prérequis)
2. [Récupérer le projet](#2-récupérer-le-projet)
3. [Installer les dépendances](#3-installer-les-dépendances)
4. [Configurer le fichier `.env`](#4-configurer-le-fichier-env)
5. [Créer et remplir la base de données](#5-créer-et-remplir-la-base-de-données)
6. [Lancer le projet](#6-lancer-le-projet)
7. [Se connecter (double authentification)](#7-se-connecter-double-authentification)
8. [Tester le multijoueur en temps réel](#8-tester-le-multijoueur-en-temps-réel)
9. [Commandes utiles](#9-commandes-utiles)
10. [Dépannage](#10-dépannage)

---

## 1. Prérequis

| Outil | Version | Vérifier avec |
|---|---|---|
| PHP | 8.2 ou plus | `php -v` |
| Composer | 2.x | `composer --version` |
| Node.js | 20 ou plus (18 minimum) | `node -v` |
| npm | fourni avec Node.js | `npm -v` |
| PostgreSQL | 14 ou plus recommandé | `psql --version` ou pgAdmin |
| Git | — | `git --version` |

> ⚠️ **PostgreSQL est obligatoire.** Une migration crée une fonction PL/pgSQL (`lock_game_riddle`) utilisée pour verrouiller les énigmes pendant une partie, et la recherche de lieux proches utilise des fonctions mathématiques SQL. Le projet ne fonctionne ni avec SQLite ni avec MySQL.

### Extensions PHP nécessaires

`pdo_pgsql`, `pgsql`, `mbstring`, `openssl`, `fileinfo`, `curl`, `zip` (plus celles activées par défaut : `ctype`, `tokenizer`, `json`…).

Vérifier qu'elles sont actives :

```bash
php -m
```

**Sous Windows**, si `pdo_pgsql` ou `pgsql` n'apparaissent pas, ouvrir le `php.ini` (son chemin est donné par `php --ini`) et décommenter ces lignes (retirer le `;` au début) :

```ini
extension=pdo_pgsql
extension=pgsql
```

---

## 2. Récupérer le projet

```bash
git clone https://github.com/Eg0ss/cityplay.git
cd cityplay
```

---

## 3. Installer les dépendances

```bash
composer install
npm install
```

---

## 4. Configurer le fichier `.env`

Le dépôt ne contient pas de `.env.example`. Créer un fichier `.env` à la racine du projet et y coller la configuration suivante, en adaptant `DB_USERNAME` et `DB_PASSWORD` à votre installation PostgreSQL :

```dotenv
APP_NAME=Cityplay
APP_ENV=local
APP_KEY=
APP_DEBUG=true
APP_URL=http://localhost:8000

LOG_CHANNEL=stack
LOG_LEVEL=debug

# --- Base de données (PostgreSQL obligatoire) ---
DB_CONNECTION=pgsql
DB_HOST=127.0.0.1
DB_PORT=5432
DB_DATABASE=cityplay
DB_USERNAME=postgres
DB_PASSWORD=votre_mot_de_passe
# La config du projet exige SSL par défaut : "prefer" est nécessaire en local
DB_SSLMODE=prefer

SESSION_DRIVER=database
CACHE_STORE=database
QUEUE_CONNECTION=database
FILESYSTEM_DISK=local

# --- Temps réel (Laravel Reverb) ---
BROADCAST_CONNECTION=reverb

REVERB_APP_ID=cityplay
REVERB_APP_KEY=cityplay-local-key
REVERB_APP_SECRET=cityplay-local-secret
REVERB_HOST=localhost
REVERB_PORT=8080
REVERB_SCHEME=http

VITE_APP_NAME="${APP_NAME}"
VITE_REVERB_APP_KEY="${REVERB_APP_KEY}"
VITE_REVERB_HOST="${REVERB_HOST}"
VITE_REVERB_PORT="${REVERB_PORT}"
VITE_REVERB_SCHEME="${REVERB_SCHEME}"

# --- E-mails ---
# "log" écrit les e-mails (dont les codes 2FA) dans storage/logs/laravel.log
MAIL_MAILER=log
MAIL_FROM_ADDRESS="no-reply@cityplay.local"
MAIL_FROM_NAME="${APP_NAME}"
```

Puis générer la clé de l'application (elle remplit `APP_KEY`) :

```bash
php artisan key:generate
```

**Notes :**

- Les valeurs `REVERB_APP_*` sont libres en local : ce sont juste des identifiants partagés entre le serveur Reverb et le frontend.
- Les variables `VITE_REVERB_*` sont **indispensables** : sans elles, Laravel Echo plante au chargement et toute l'interface reste blanche.
- `APP_URL` doit correspondre à l'adresse réelle du serveur (port compris), sinon les images téléversées ne s'affichent pas.

---

## 5. Créer et remplir la base de données

### 5.1 Créer la base

Avec **pgAdmin** : clic droit sur *Databases* → *Create* → *Database…* → nom : `cityplay`.

Ou en ligne de commande :

```bash
psql -U postgres -c "CREATE DATABASE cityplay;"
```

### 5.2 Lancer les migrations et les données de test

```bash
php artisan migrate --seed
```

Le seeder crée :

- **1 administrateur** et **5 joueurs** (voir [section 7](#7-se-connecter-double-authentification)) ;
- **2 villes** (Cotonou, Porto-Novo) avec **10 lieux** chacune ;
- **9 énigmes par lieu** (3 par niveau de difficulté), avec indices et images.

### 5.3 Lier le dossier de stockage public

Les images de lieux et d'énigmes téléversées depuis l'admin sont stockées sur le disque `public` :

```bash
php artisan storage:link
```

---

## 6. Lancer le projet

Le projet a besoin de **trois processus en parallèle**. Ouvrir trois terminaux à la racine du projet :

| Terminal | Commande | Rôle |
|---|---|---|
| 1 | `php artisan serve` | Serveur Laravel sur http://localhost:8000 |
| 2 | `php artisan reverb:start` | Serveur WebSocket sur le port 8080 (lobby, verrouillage des énigmes, scores en direct) |
| 3 | `npm run dev` | Serveur Vite (compilation Vue/Tailwind à chaud) |

Ouvrir ensuite **http://localhost:8000**. Toutes les pages, y compris l'accueil, demandent d'être connecté : vous arrivez donc directement sur l'écran de connexion.

> ℹ️ Reverb n'est pas optionnel : les événements de jeu sont diffusés immédiatement. Si Reverb n'est pas lancé, les actions multijoueur (rejoindre un lobby, démarrer la partie, verrouiller une énigme, répondre) renvoient une erreur 500.

Pour voir les messages WebSocket passer, lancer Reverb en mode debug :

```bash
php artisan reverb:start --debug
```

### Variante : une seule commande (+ Reverb)

```bash
composer run dev
```

Cette commande lance en parallèle le serveur Laravel, un worker de file d'attente, les logs (Laravel Pail) et Vite. **Elle ne lance pas Reverb** : il faut toujours exécuter `php artisan reverb:start` dans un autre terminal.

Sous Windows, la fenêtre `logs` (Pail) peut s'arrêter en signalant l'extension PCNTL, qui n'existe pas sous Windows. Ce n'est pas bloquant : les autres processus continuent, et les logs restent lisibles dans `storage/logs/laravel.log`.

---

## 7. Se connecter (double authentification)

### Comptes créés par le seeder

| Rôle | E-mail | Mot de passe |
|---|---|---|
| Administrateur | `admin@cityplay.com` | `password` |
| Joueur | `joueur1@cityplay.com` … `joueur5@cityplay.com` | `password` |

Vous pouvez aussi créer un compte joueur via la page d'inscription.

### Code de vérification (2FA)

À la **première connexion** de chaque compte, un code à 6 chiffres est envoyé par e-mail. Il est **valable 1 minute**.

En local, avec `MAIL_MAILER=log`, aucun e-mail n'est réellement envoyé : le message complet est écrit à la fin de `storage/logs/laravel.log`. Pour l'afficher :

```powershell
# PowerShell
Get-Content storage/logs/laravel.log -Tail 60
```

```bash
# Git Bash / macOS / Linux
tail -n 60 storage/logs/laravel.log ou grep -oE "[0-9]{6}" storage/logs/laravel.log | tail -n 1
```

Repérer le code sous la ligne *« Voici votre code de double authentification… »* et le saisir dans la fenêtre de vérification. Si le code a expiré, il suffit de se reconnecter pour en recevoir un nouveau. Une fois le code validé, il n'est plus redemandé pour ce compte.

> Pour recevoir les e-mails dans une vraie boîte de test, vous pouvez utiliser un outil comme [Mailpit](https://mailpit.axllent.org/) : `MAIL_MAILER=smtp`, `MAIL_HOST=127.0.0.1`, `MAIL_PORT=1025`.

Après connexion, l'administrateur arrive sur `/admin` et les joueurs sur `/game/dashboard`.

---

## 8. Tester le multijoueur en temps réel

1. Ouvrir deux navigateurs différents (ou une fenêtre normale + une fenêtre de navigation privée).
2. Se connecter avec deux comptes différents (par ex. `joueur1` et `joueur2`).
3. Avec le premier joueur : **Configurer une partie** (`/game/setup`), choisir une ville ou un lieu et un niveau, puis créer la session.
4. Copier le lien du lobby (`/game/lobby/{token}`) et l'ouvrir avec le second joueur.
5. Démarrer la partie : quand un joueur verrouille ou résout une énigme, l'autre doit le voir instantanément.

Si rien ne se met à jour, vérifier que `php artisan reverb:start` tourne et consulter la console du navigateur (F12).

---

## 9. Commandes utiles

| Commande | Effet |
|---|---|
| `php artisan migrate:fresh --seed` | ⚠️ Supprime toutes les tables, les recrée et remet les données de test |
| `php artisan optimize:clear` | Vide tous les caches (config, routes, vues) — utile après une modification du `.env` |
| `php artisan route:list` | Liste toutes les routes |
| `php artisan tinker` | Console interactive Laravel |
| `npm run build` | Compile les assets pour la production (dans `public/build`) |
| `./vendor/bin/pint` | Formate le code PHP |

### Lancer les tests

> ⚠️ Les tests utilisent `RefreshDatabase` et `phpunit.xml` ne définit pas de base dédiée : **lancés tels quels, ils vident la base de développement**.

Créer d'abord une base de test séparée, puis un fichier `.env.testing` (copie du `.env` avec une autre base) :

```bash
psql -U postgres -c "CREATE DATABASE cityplay_test;"
cp .env .env.testing
```

Dans `.env.testing`, remplacer `DB_DATABASE=cityplay` par `DB_DATABASE=cityplay_test`, puis :

```bash
php artisan test
```

---

## 10. Dépannage

| Symptôme | Cause probable | Solution |
|---|---|---|
| `could not find driver` | Extension PHP PostgreSQL désactivée | Activer `pdo_pgsql` et `pgsql` dans `php.ini` ([section 1](#extensions-php-nécessaires)) |
| `server does not support SSL, but SSL was required` | La config exige SSL par défaut | Mettre `DB_SSLMODE=prefer` (ou `disable`) dans le `.env` |
| `database "cityplay" does not exist` | Base non créée | Voir [section 5.1](#51-créer-la-base) |
| Erreur de syntaxe SQL sur `CREATE OR REPLACE FUNCTION` pendant la migration | Mauvais moteur de base de données | Vérifier `DB_CONNECTION=pgsql` |
| Page blanche, console : *You must pass your app key…* | Variables `VITE_REVERB_*` absentes | Les ajouter au `.env` puis **relancer `npm run dev`** |
| `Vite manifest not found` | Vite non lancé | Lancer `npm run dev` (ou `npm run build`) |
| Erreur 500 en partie, logs : *Pusher error: cURL error 7…* | Reverb non lancé ou mal configuré | Lancer `php artisan reverb:start` et vérifier `REVERB_HOST/PORT/SCHEME` (essayer `REVERB_HOST=127.0.0.1` si `localhost` ne répond pas) |
| Images téléversées introuvables (404) | Lien de stockage absent ou `APP_URL` incorrect | `php artisan storage:link` et vérifier `APP_URL=http://localhost:8000` |
| Code 2FA refusé (« expiré ») | Validité de 1 minute dépassée | Se reconnecter pour recevoir un nouveau code |
| Les modifications du `.env` ne sont pas prises en compte | Cache de configuration | `php artisan optimize:clear`, puis relancer les serveurs |
