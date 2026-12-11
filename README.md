# Groupe-de-4---Docker-m2

## Reverse proxy

`docker compose up -d` démarre aussi un proxy Caddy (`proxy/Caddyfile`), point
d'entrée par nom d'hôte vers Rallly et Authentik :

- http://rallly.localhost — l'application
- http://authentik.localhost — l'IdP

`*.localhost` résout automatiquement en loopback dans tous les navigateurs
modernes (RFC 6761) : aucune configuration DNS/`/etc/hosts` nécessaire.

Les ports directs (`3000`, `9000`) restent ouverts en parallèle du proxy — la
CI (`.github/workflows/ci.yml`) et les scripts ci-dessous s'appuient encore
dessus ; seule la base de données n'est jamais exposée.

## Vote réservé aux utilisateurs OIDC (Authentik)

Avec `REQUIRE_OIDC_TO_VOTE=true`, il n'est plus possible de voter en invité :
sans session OIDC le formulaire de vote est remplacé par un bouton de
connexion, et le serveur refuse la réponse (`authRequired`). Une fois connecté,
le nom et l'email fournis par l'IdP sont enregistrés sur le vote (non modifiables).

Mise en place :

1. Renseigner `.env` (voir `.env.example`) : `OIDC_CLIENT_SECRET` (`openssl rand -hex 32`),
   `AUTHENTIK_SECRET_KEY` et `AUTHENTIK_DB_PASSWORD`, puis `docker compose up -d`.
   Au démarrage, Authentik crée tout seul le provider OIDC et l'application `rallly`
   (blueprint `authentik/blueprints/rallly.yaml`, redirect URI
   `http://localhost:3000/api/auth/callback/oidc`).
2. Ouvrir http://authentik.localhost:9000/if/flow/initial-setup/ pour créer l'admin,
   puis créer tes utilisateurs (*Nom* et *Email* renseignés : ils s'affichent sur le vote).

Si tu avais créé le provider à la main avec le même `client_id`, supprime-le d'abord :
le blueprint échouerait (erreur loguée par le worker) et ton ancien provider resterait en place.

## Policies par groupe et invitation externe (Authentik)

Le blueprint (`authentik/blueprints/rallly.yaml`) crée en plus deux groupes
aux droits distincts et un flow d'invitation :

- `rallly-users` — seul groupe autorisé à accéder à l'application `rallly`
  (policy binding sur l'application).
- `rallly-externes` — aucun accès : sert de groupe témoin pour démontrer le
  refus.

**Démo policies :** créer deux utilisateurs dans l'UI Authentik (`Directory >
Users`), l'un dans `rallly-users`, l'autre dans `rallly-externes` (ou dans
aucun groupe). Se connecter à Rallly avec chacun : le premier accède à
l'application, le second est refusé par Authentik avant même d'atteindre
Rallly.

**Invitation externe :** le blueprint ajoute un flow d'inscription
`rallly-invitation`, verrouillé par une invitation stage
(`continue_flow_without_invitation: false`) — sans lien d'invitation valide,
l'inscription est bloquée. Les invitations elles-mêmes se créent à la main
(non blueprintables sur cette version d'authentik) :

1. Authentik → `Directory > Invitations` → *New Invitation* → flow
   `Rallly - invitation externe` → copier le lien généré
   (`.../if/flow/rallly-invitation/?itoken=...`).
2. Envoyer ce lien à l'externe (email via Mailpit, ou directement).
3. L'externe ouvre le lien, choisit nom d'utilisateur / mot de passe,
   renseigne nom et email : son compte est créé et ajouté automatiquement
   au groupe `rallly-users` — il peut se connecter à Rallly immédiatement.

## Déploiement sur une VM

La CI (`.github/workflows/publish.yml`, à chaque push sur `main`) construit et publie
sur GHCR : les images `rallly`, `rallly-authentik` (blueprints embarqués) et
`rallly-proxy` (Caddyfile embarqué), ainsi que `docker-compose.yml` lui-même
(`ghcr.io/gabsbaquie/rallly-stack`). La VM n'a besoin ni du repo ni du code source :
seulement d'un `.env` et de Docker Compose ≥ 2.34.

Une fois, après le premier run du workflow : GitHub → Packages → `rallly`,
`rallly-authentik`, `rallly-proxy`, `rallly-stack` → Package settings →
Change visibility → Public (sinon `docker login ghcr.io` sur la VM).

Sur la VM, dans un dossier vide :

```bash
curl -fsSLo .env https://raw.githubusercontent.com/GabsBaquie/Groupe-de-4---Docker-m2/main/.env.example
vi .env   # avec <IP> = IP de la VM :
#   RALLLY_URL=http://<IP>:3000
#   OIDC_DISCOVERY_URL=http://<IP>:9000/application/o/rallly/.well-known/openid-configuration
#   + secrets (SECRET_PASSWORD, POSTGRES_PASSWORD, AUTHENTIK_*, OIDC_CLIENT_SECRET)
export COMPOSE_FILE=oci://ghcr.io/gabsbaquie/rallly-stack:latest
docker compose up -d
```

Mise à jour : `docker compose pull && docker compose up -d`. Retour en arrière :
`COMPOSE_FILE=oci://ghcr.io/gabsbaquie/rallly-stack:sha-<commit>`. Les données
(volumes Docker) sont conservées. Mailpit (8025) n'est pas à exposer publiquement.
En local, `docker compose up -d --build` reconstruit toutes les images depuis le repo.

## Accéder à Rallly déployé sur la VM

La VM est hébergée sur la plateforme **Énov** et n'est joignable que par son VPN
**NetBird** : connectez-le avant tout.

### Se connecter au VPN (une fois)

1. Créer un compte sur [enov.icu](https://enov.icu) avec son adresse `@ynov.com`, puis
   le valider avec le code reçu par e-mail.
2. Ouvrir [le portail NetBird](https://netbird.enov.icu:4443/), cliquer sur
   **Sign in with Keycloak** et utiliser ce même compte.
3. Installer le client NetBird proposé pour son système (droits administrateur requis)
   et lier la machine en suivant les instructions du portail.
4. Lancer NetBird et activer la connexion. À refaire à chaque fois avant d'accéder à Rallly.

Vérification : `curl -I http://10.2.192.10:3000` doit répondre. Si le VPN est connecté
mais que rien ne répond, le compte n'a peut-être pas accès au réseau de la VM :
contacter l'équipe du projet.

Guide détaillé :
[configuration du VPN NetBird](https://github.com/Enov-Salle-Serveur/Documentation_Public/blob/main/Proc%C3%A9dure/SetupVPN.md).

Le compte Énov (VPN) et le compte Authentik (Rallly) sont **deux comptes distincts**.

### Adresses

| Service | Adresse |
|---|---|
| Rallly | http://10.2.192.10:3000 |
| Authentik (mon compte) | http://10.2.192.10:9000 |
| Authentik (administration) | http://10.2.192.10:9000/if/admin/ |
| Mailpit (e-mails envoyés par la stack) | http://10.2.192.10:8025 |

Utilisez l'adresse IP : `rallly.localhost` et `authentik.localhost` désignent votre
propre machine, pas la VM. La connexion est en HTTP, sans TLS.

### Se connecter et voter

1. Demander un compte à un administrateur Authentik.
2. Ouvrir http://10.2.192.10:3000, ou le lien d'un sondage.
3. Cliquer sur le bouton de connexion **Authentik** et saisir ses identifiants.

Voter exige d'être connecté ; le nom et l'e-mail du compte Authentik sont enregistrés
sur le vote.

### Créer un compte (administrateur)

Dans l'administration Authentik : *Directory* → *Users* → créer l'utilisateur en
renseignant *Name* et *Email*, puis lui définir un mot de passe. Si aucun
administrateur n'existe encore, ouvrir
http://10.2.192.10:9000/if/flow/initial-setup/.

### En cas de problème

- La page ne se charge pas : vérifier que NetBird est connecté.
- La connexion échoue : sur la VM, dans le dossier de déploiement, consulter
  `docker compose logs rallly authentik-server` (avec `COMPOSE_FILE` défini comme au
  déploiement).

## CI

`.github/workflows/ci.yml` s'exécute sur chaque PR vers `main` et chaque push
sur `main` : `Quality` (type-check, Biome, structure des features, locales),
`Unit tests`, `Compose config`, `Docker smoke test` et `E2E OIDC (Authentik)`
(Playwright contre une vraie stack Rallly + Authentik : un invité ne peut pas voter,
un utilisateur OIDC vote sous son nom et email IdP). Aucun secret GitHub
n'est nécessaire.

Protéger `main` : GitHub → Settings → Branches → Add rule sur `main` →
*Require status checks to pass* → cocher les 5 jobs ci-dessus (ils n'apparaissent
qu'après un premier run).
