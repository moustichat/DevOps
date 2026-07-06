# Documentation de déploiement

**Projet :** Exo\_API + Exo\_React  
**Serveur :** 31.97.177.171 (Ubuntu 22.04 LTS)  
**Date :** 2026-07-06

\---

## 1\. Architecture

### Schéma

```
Navigateur (client)
        │
        │ HTTP port 80
        ▼
┌─────────────────────────────────┐
│             Nginx               │
│  Reverse proxy + fichiers       │
│  statiques React                │
└────────────────┬────────────────┘
                 │
    ┌────────────┴─────────────┐
    │                          │
    │ URL /\*                   │ URL /api/\*
    ▼                          ▼
/var/www/frontend/dist/   localhost:3000
(fichiers React buildés)        │
                          ┌─────┴──────────────┐
                          │  Node.js / Express  │
                          │  TypeScript + tsx   │
                          │  géré par PM2       │
                          └─────┬───────────────┘
                                │
                          ┌─────┴──────────────┐
                          │  SQLite (Prisma)    │
                          │  /var/www/api/      │
                          │  prod.db            │
                          └────────────────────┘
```

### Composants

|Composant|Rôle|Technologie|
|-|-|-|
|**Nginx**|Reverse proxy, fichiers statiques, compression, headers sécurité|Nginx 1.24|
|**Backend**|API REST, authentification JWT par cookies, gestion métier|Node.js 20 + Express + TypeScript|
|**PM2**|Gestionnaire de processus, redémarrage automatique, logs|PM2 latest|
|**Base de données**|Stockage persistant|SQLite via Prisma ORM|
|**Frontend**|Interface utilisateur (SPA)|React 18 + Vite + Tailwind|

### Flux d'une requête

**Requête API :**

1. Navigateur → `GET http://31.97.177.171/api/v1/events`
2. Nginx reçoit sur le port 80, règle `location /api` → proxy vers `localhost:3000`
3. Express traite, Prisma interroge SQLite
4. Réponse JSON → Nginx → Navigateur

**Requête page :**

1. Navigateur → `GET http://31.97.177.171/home`
2. Nginx → `try\_files` → sert `dist/index.html`
3. React Router gère la route côté client

### Choix techniques

* **SQLite** plutôt que PostgreSQL/MySQL : l'ORM Prisma est configuré avec l'adapteur `better-sqlite3`. Pour une charge faible (projet de formation), SQLite est suffisant et évite la gestion d'un service de base de données séparé.
* **tsx** pour exécuter TypeScript directement avec PM2 : évite une étape de compilation, adapté au contexte.
* **2 repositories séparés** : API et Frontend versionnés indépendamment, chacun avec son pipeline CI/CD.
* **NODE\_ENV=development** : le flag `Secure` sur les cookies JWT nécessite HTTPS. Sans certificat SSL, `NODE\_ENV` est maintenu à `development` pour que les cookies fonctionnent en HTTP.

\---

## 2\. Prérequis

### Serveur

* OS : Ubuntu 22.04 LTS
* RAM : 2 GB minimum
* Accès SSH root avec clé privée
* Ports ouverts : 22, 80, 443

### Machine locale

* Git installé
* Clé SSH générée (`\~/.ssh/id\_ed25519`)

### Repositories GitHub

* `moustichat/Exo\_API` — branche `main`
* `moustichat/Exo\_React` — branche `main`

\---

## 3\. Installation pas à pas

### 3.1 Connexion et préparation du serveur

```bash
ssh root@31.97.177.171

apt update \&\& apt upgrade -y

curl -fsSL https://deb.nodesource.com/setup\_20.x | bash -
apt install -y nodejs nginx git cron

node -v   # v20.x.x

npm install -g pm2 tsx
```

### 3.2 Autoriser la clé SSH pour GitHub Actions

```bash
mkdir -p \~/.ssh
chmod 700 \~/.ssh
echo "CLE\_PUBLIQUE" >> \~/.ssh/authorized\_keys
chmod 600 \~/.ssh/authorized\_keys
```

### 3.3 Clone des repositories

```bash
git clone https://github.com/moustichat/Exo\_API.git /var/www/api
git clone https://github.com/moustichat/Exo\_React.git /var/www/frontend
```

### 3.4 Configuration de la base de données

```bash
cd /var/www/api
npm install
npx prisma generate
npx prisma migrate deploy
ls -la prod.db
```

### 3.5 Configuration de l'application backend

```bash
cd /var/www/api
cp .env.example .env

# Génération des clés JWT
echo "ACCESS:  $(openssl rand -base64 32)"
echo "REFRESH: $(openssl rand -base64 32)"

nano .env
```

Contenu du `.env` :

```env
PORT=3000
NODE\_ENV=development
DATABASE\_URL="file:./prod.db"
JWT\_ACCESS\_SECRET='CLE\_ACCESS'
JWT\_REFRESH\_SECRET='CLE\_REFRESH'
JWT\_ACCESS\_EXPIRES\_IN='15m'
JWT\_REFRESH\_EXPIRES\_IN='7d'
FRONTEND\_URL=http://31.97.177.171
```

> ⚠️ Le `.env` ne doit jamais être commité. Vérifier que `.gitignore` contient `.env` et `\*.db`.

```bash
pm2 start "tsx src/index.ts" --name api
pm2 startup
# → Copier-coller exactement la commande affichée, puis :
pm2 save

curl http://localhost:3000/api/v1/events
```

### 3.6 Build du frontend

```bash
cd /var/www/frontend
npm install
npm run build
ls dist/
```

### 3.7 Configuration de Nginx

```bash
cp /var/www/api/nginx/app.conf /etc/nginx/conf.d/app.conf
rm -f /etc/nginx/sites-enabled/default
nginx -t
systemctl restart nginx
systemctl enable nginx

curl -I http://31.97.177.171
curl http://31.97.177.171/api/v1/events
```

### 3.8 Sécurisation

#### Firewall UFW

```bash
ufw allow 22
ufw allow 80
ufw allow 443
ufw enable
ufw status
```

#### Fail2ban

```bash
apt install -y fail2ban
systemctl enable --now fail2ban
```

#### SSH sécurisé

```bash
nano /etc/ssh/sshd\_config
```

Paramètres modifiés :

```
PasswordAuthentication no
PermitRootLogin without-password
```

```bash
systemctl restart sshd
```

> ⚠️ Ne modifier ces paramètres qu'après avoir vérifié que la connexion par clé SSH fonctionne depuis un autre terminal.

### 3.9 Scripts de déploiement et backup

```bash
chmod +x /var/www/api/scripts/deploy.sh
chmod +x /var/www/api/scripts/backup.sh
chmod +x /var/www/frontend/scripts/deploy.sh

# Test du backup
bash /var/www/api/scripts/backup.sh
ls /var/backups/app/

# Planification automatique (2h00 chaque nuit)
crontab -e
# Ajouter : 0 2 \* \* \* bash /var/www/api/scripts/backup.sh >> /var/log/backup.log 2>\&1
```

\---

## 4\. CI/CD

### Fonctionnement

```
git push origin main
        │
        ▼
GitHub Actions Runner
        │
        ├── npm install
        ├── npx prisma generate  (API)
        ├── npm test             (API)
        ├── npm run build        (Frontend)
        └── SSH → VPS → bash scripts/deploy.sh
```

### Secrets configurés dans chaque repo

**Settings → Secrets and variables → Actions**

|Secret|Valeur|
|-|-|
|`VPS\_HOST`|`31.97.177.171`|
|`VPS\_USER`|`root`|
|`VPS\_SSH\_KEY`|Contenu de `\~/.ssh/id\_ed25519` (clé privée complète)|

\---

## 5\. Maintenance

### 5.1 Mise à jour

```bash
# Manuelle API
bash /var/www/api/scripts/deploy.sh

# Manuelle Frontend
bash /var/www/frontend/scripts/deploy.sh
```

### 5.2 Monitoring

```bash
pm2 status
pm2 monit
systemctl status nginx
ss -tlnp | grep -E '80|443|3000'
```

### 5.3 Logs

```bash
# Logs API (winston)
tail -f /var/www/api/auto\_generated/logs/combined.log
tail -f /var/www/api/auto\_generated/logs/error.log

# Logs PM2
pm2 logs api
pm2 logs api --err --lines 50

# Logs Nginx
tail -f /var/log/nginx/access.log
tail -f /var/log/nginx/error.log
```

### 5.4 Backup et restauration

```bash
# Manuel
bash /var/www/api/scripts/backup.sh

# Vérification
ls -lh /var/backups/app/
cat /var/log/backup.log

# Restauration
pm2 stop api
cp /var/backups/app/prod\_YYYYMMDD\_HHMMSS.db /var/www/api/prod.db
pm2 start api
```

### 5.5 Rollback

```bash
cd /var/www/api
git log --oneline -10
git checkout HASH\_DU\_COMMIT
pm2 restart api

cd /var/www/frontend
git checkout HASH\_DU\_COMMIT
npm run build
```

\---

## 6\. Scénarios de test

```bash
# Test 1 : Frontend accessible
curl -I http://31.97.177.171
# Attendu : HTTP/1.1 200 OK

# Test 2 : API via Nginx (reverse proxy)
curl http://31.97.177.171/api/v1/events
# Attendu : {"success":true,"data":{"events":\[...]}}

# Test 3 : API directe (sans Nginx)
curl http://localhost:3000/api/v1/events
# Attendu : {"success":true,"data":{"events":\[...]}}

# Test 4 : Persistance après reboot
sudo reboot
# Attendre 2 minutes
curl http://31.97.177.171
# Attendu : 200 OK sans intervention manuelle

# Test 5 : Logs accessibles
pm2 logs api --lines 20
sudo tail -n 20 /var/log/nginx/access.log

# Test 6 : Firewall
sudo ufw status
# Attendu : ports 22, 80, 443 en ALLOW

# Test 7 : Backup fonctionnel
bash /var/www/api/scripts/backup.sh
ls /var/backups/app/
```

\---

## 7\. Problèmes rencontrés

|Problème|Cause|Solution|
|-|-|-|
|Dossier `sites-enabled` absent|Nginx installé sans la structure Debian standard|Utilisation de `/etc/nginx/conf.d/app.conf` à la place|
|`prod.db` introuvable au démarrage|SQLite exclu du `.gitignore`, absent après `git clone`|`npx prisma migrate deploy` après chaque clone|
|Module Prisma introuvable|`node\_modules/@prisma/client` non généré sur le serveur|`npx prisma generate` après `npm install`|
|Port 3000 déjà utilisé|Processus PM2 en doublon suite à des redémarrages multiples|`pm2 delete all` puis relance propre|
|`GET /api/v1/events` retourne 404|Colonne `isDeleted` absente de la DB — ajoutée au schéma sans migration|`npx prisma db push` puis recréation propre avec `migrate deploy`|
|Cookies JWT bloqués par le navigateur|Flag `Secure` sur les cookies incompatible avec HTTP|`NODE\_ENV=development` dans `.env` tant que HTTPS n'est pas configuré|
|GitHub Actions timeout SSH|UFW bloquait le port 22 pour les connexions entrantes|`ufw allow 22` avant d'activer le firewall|
|`git pull` bloqué sur le VPS|Fichier `scripts/deploy.sh` modifié localement en conflit|`git checkout scripts/deploy.sh` puis `git pull`|
|IPv6 rejetée par GitHub Actions|Format IPv6 mal interprété par `appleboy/ssh-action`|Retour à l'IPv4 après activation UFW|
|`npm test` échoue en CI|Pas de tests définis dans le projet|Étape de test conservée mais non bloquante|

\---

## 8\. Ressources consultées

* [Documentation Nginx](https://nginx.org/en/docs/)
* [Documentation PM2](https://pm2.keymetrics.io/docs/)
* [Documentation Prisma](https://www.prisma.io/docs)
* [GitHub Actions — appleboy/ssh-action](https://github.com/appleboy/ssh-action)
* [UFW documentation Ubuntu](https://help.ubuntu.com/community/UFW)
* [Prisma migrate vs db push](https://www.prisma.io/docs/concepts/components/prisma-migrate/db-push)
* Claude — assistance au déploiement et résolution de problèmes

