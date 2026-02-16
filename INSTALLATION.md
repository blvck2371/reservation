# Instructions d'installation - Bus Cameroun

Guide étape par étape pour exécuter ce projet sur **Windows**.

---

## Étape 1 : Vérifier les prérequis

Avant de commencer, installez sur Windows :

| Logiciel | Version | Où l'installer |
|----------|---------|----------------|
| **PHP** | 7.3, 7.4 ou 8.x | Inclus dans XAMPP, Laragon ou WAMP |
| **Composer** | 2.x | https://getcomposer.org/download/ |
| **MySQL** | 5.7 ou 8.x | Inclus dans XAMPP, Laragon ou WAMP |

**Recommandé** : Installez **XAMPP** ou **Laragon** (PHP + MySQL en une seule installation).

Pour vérifier dans PowerShell ou CMD :
```
php -v
composer -v
```

---

## Étape 2 : Copier le projet sur le nouvel PC

- Copiez tout le dossier du projet (ex. `reservation site`) sur le nouvel ordinateur.
- Exemple de chemin : `C:\Users\VotreNom\Desktop\reservation site`
- **Important** : Évitez les chemins avec trop d'espaces ou caractères spéciaux.

---

## Étape 3 : Créer la base de données MySQL

1. Démarrez **XAMPP** (ou Laragon) et lancez **Apache** et **MySQL**.
2. Ouvrez **phpMyAdmin** : http://localhost/phpmyadmin
3. Cliquez sur « Nouvelle base de données ».
4. Nom de la base : **laravel**
5. Interclassement : **utf8mb4_unicode_ci**
6. Cliquez sur « Créer ».

> Si la base `laravel` existe déjà (créée par défaut), vous pouvez l'utiliser telle quelle.

---

## Étape 4 : Configurer le fichier .env

1. Ouvrez **l'Invite de commandes** (CMD) ou **PowerShell**.
2. Allez dans le dossier du projet :
   ```
   cd "C:\Users\VotreNom\Desktop\reservation site"
   ```
   (Remplacez par votre chemin réel.)

3. Copiez le fichier `.env.example` en `.env` :
   ```
   copy .env.example .env
   ```

4. Ouvrez `.env` avec le Bloc-notes ou un éditeur et modifiez :
   ```
   APP_NAME="Bus Cameroun"
   APP_URL=http://localhost:8000

   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=laravel
   DB_USERNAME=root
   DB_PASSWORD=
   ```

5. **DB_DATABASE** doit être **laravel** (nom de la base).
6. **DB_PASSWORD** : laissez vide si MySQL n'a pas de mot de passe (XAMPP par défaut). Sinon, mettez votre mot de passe.

---

## Étape 5 : Installer les dépendances PHP

Dans **CMD** ou **PowerShell**, assurez-vous d'être dans le dossier du projet, puis :

```
composer install
```

> Si une erreur apparaît, essayez : `composer update`

---

## Étape 6 : Générer la clé d'application

```
php artisan key:generate
```

Cela remplit automatiquement `APP_KEY` dans le fichier `.env`.

---

## Étape 7 : Exécuter les migrations

```
php artisan migrate
```

Si demandé « Do you want to run the migrations? », tapez **yes** puis Entrée. Les tables seront créées dans la base **laravel**.

---

## Étape 8 : Charger les données de démonstration

```
php artisan db:seed
```

Cela crée : villes, compagnies, agences, bus, trajets, horaires et le compte admin.

---

## Étape 9 : Créer le lien symbolique storage

```
php artisan storage:link
```

Permet d’accéder aux logos des compagnies et agences uploadés.

---

## Étape 10 : Vérifier les assets (logos et partenaires)

Assurez-vous que ces dossiers/fichiers existent :

- `public\vendor\assets\logo-blanc-fond-vert.png` – logo pour fond vert
- `public\vendor\assets\logovert-fond-blanc.png` – logo pour fond blanc
- `public\vendor\assets\partners\` – logos des partenaires (1.jpg, 2.png, 3.png, 4.png, 5.jpg, 6.png)

Si ces fichiers manquent, copiez-les depuis le projet d’origine ou ajoutez-les manuellement.

---

## Étape 11 : Lancer le serveur de développement

```
php artisan serve
```

Le serveur démarre. Ouvrez **http://127.0.0.1:8000** dans votre navigateur.

---

## Étape 12 : Tester l'application

1. Ouvrez un navigateur et allez sur **http://127.0.0.1:8000**.
2. Testez la recherche de trajets.
3. Connectez-vous à l’admin : **http://127.0.0.1:8000/login**
   - Email : `admin@buscameroun.cm`
   - Mot de passe : `password`

---

## Récapitulatif des commandes (Windows – CMD ou PowerShell)

Ouvrez CMD ou PowerShell dans le dossier du projet, puis exécutez dans l'ordre :

```
cd "C:\Users\VotreNom\Desktop\reservation site"
copy .env.example .env
composer install
php artisan key:generate
php artisan migrate
php artisan db:seed
php artisan storage:link
php artisan serve
```

> Remplacez le chemin par le vôtre. La base de données doit s'appeler **laravel** dans `.env`.

---

## Dépannage (Windows)

| Problème | Solution |
|----------|----------|
| `php` n'est pas reconnu | Ajoutez PHP au PATH ou utilisez le chemin complet (ex. `C:\xampp\php\php.exe artisan serve`) |
| Erreur de connexion MySQL | Vérifier que MySQL est démarré dans XAMPP. Vérifier `DB_DATABASE=laravel`, `DB_USERNAME=root`, `DB_PASSWORD=` dans `.env` |
| `Class not found` | `composer dump-autoload` |
| Erreur 500 | Consulter `storage\logs\laravel.log` |
| PDF ne se génère pas | Vérifier que `composer install` a bien installé `barryvdh/laravel-dompdf` |

---

## Production (optionnel)

Pour un déploiement en production :

1. Mettre `APP_DEBUG=false` et `APP_ENV=production` dans `.env`.
2. Configurer un serveur web (Apache/Nginx) pointant vers `public/`.
3. Planifier le cron : `* * * * * php /chemin/artisan schedule:run` pour expirer les réservations.
