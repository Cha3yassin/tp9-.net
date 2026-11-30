# TP9 – Sécuriser une API REST avec JWT (ASP.NET Core Identity)

Projet **SecureAPI_JWT** (ASP.NET Core Web API) :

- gestion des utilisateurs et authentification avec **ASP.NET Core Identity** ;
- génération de **tokens JWT** et protection des endpoints ;
- **autorisation par rôles** (`User`, `admin`).

## Vidéo de démonstration

Démo de 1 min 51, sans son, sous-titrée en français. Contenu : Swagger et bouton **Authorize**,
`GET /WeatherForecast` sans token (**401**), inscription (`register`), connexion (`token`),
accès avec le rôle User (**403**), tables Identity dans SQL Server, ajout du rôle admin (`addrole`),
nouveau token puis accès autorisé (**200**).

### 1. Voir la démo directement sur GitHub (rien à installer)

La version animée (GIF) est dans la branche **[`demo`](https://github.com/Cha3yassin/tp9-.net/tree/demo)** :
👉 **https://github.com/Cha3yassin/tp9-.net/tree/demo** – elle se lance toute seule dans le README de cette branche.

Sur la page du dépôt, on peut aussi choisir la branche **`demo`** dans le menu des branches (en haut à gauche, à côté de `main`).

### 2. Vidéo complète HD (cette branche `main`)

Fichier : [`demo/TP9_demo.webm`](demo/TP9_demo.webm) – 1280×720, meilleure qualité.

GitHub ne lit pas ce format dans la page : ouvrir le fichier puis cliquer sur **Download** (ou **View raw**).
La vidéo se lit ensuite dans **Chrome / Edge / Firefox** (glisser le fichier dans le navigateur),
le **Lecteur multimédia de Windows** ou **VLC**.

Lien direct de téléchargement :
https://github.com/Cha3yassin/tp9-.net/raw/main/demo/TP9_demo.webm

## Endpoints

| Méthode | Route | Rôle |
|---|---|---|
| `POST` | `/api/Auth/register` | Inscription (rôle `User` + token JWT) |
| `POST` | `/api/Auth/token` | Connexion (email + mot de passe) → token JWT |
| `POST` | `/api/Auth/addrole` | Ajouter un rôle à un utilisateur (`userId`, `role`) |
| `GET` | `/WeatherForecast` | Protégé par `[Authorize(Roles = "admin")]` |

## Lancer le projet

1. Créer la base (Console du Gestionnaire de package) :
   ```
   Update-Database
   ```
2. Lancer le projet (profil **https**) : Swagger s'ouvre sur https://localhost:7005/swagger
3. `register` puis `token`, cliquer sur **Authorize** et coller `Bearer <token>`.
4. Pour tester le rôle **admin** : ajouter le rôle `admin` dans la table `AspNetRoles`
   (`Name = admin`, `NormalizedName = ADMIN`), appeler `addrole`, puis redemander un token.

## Configuration JWT (`appsettings.json`)

| Clé | Valeur |
|---|---|
| `JWT:Issuer` | `SecureApi` |
| `JWT:Audience` | `SecureApiUser` |
| `JWT:DurationInDays` | `30` |
