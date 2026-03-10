# Déploiement sur Vercel

## Prérequis

- Compte Vercel (https://vercel.com)
- Repository GitHub/GitLab/Bitbucket avec ce projet

## Instructions de déploiement

### 1. Préparer le projet

```bash
# S'assurer que tout fonctionne localement
npm run build
npm run start
```

### 2. Push vers GitHub

```bash
git add .
git commit -m "Configuration Vercel"
git push origin main
```

### 3. Déployer sur Vercel

#### Option A : Via l'interface Vercel (recommandé)

1. Accédez à https://vercel.com/import
2. Connectez votre compte Git (GitHub, GitLab ou Bitbucket)
3. Sélectionnez le repository `Portfolio-Builder`
4. Vercel détectera automatiquement la configuration
5. Cliquez sur "Deploy"

#### Option B : Via la CLI Vercel

```bash
# Installer la CLI Vercel
npm i -g vercel

# Se connecter à Vercel
vercel login

# Déployer
vercel
```

### 4. Configurer les variables d'environnement

Après le déploiement :

1. Allez dans les paramètres du projet Vercel
2. Sélectionnez l'onglet "Environment Variables"
3. Ajoutez les variables nécessaires :
   - `DATABASE_URL` (si vous utilisez une base de données)
   - Autres variables spécifiques à votre application

### 5. Déploiement automatique

Une fois configuré, chaque `git push` sur votre branche principale déclenche un déploiement automatique.

## Structure du déploiement

```
Vercel
├── Build: npm run build
│   ├── Client: Vite bundle → dist/public/
│   └── Server: Node.js bundle → dist/index.cjs
└── Runtime: node dist/index.cjs
```

## Fichiers de configuration

- **vercel.json** : Configuration du déploiement
- **.vercelignore** : Fichiers à ignorer pendant le build
- **package.json** : Scripts de build et start

## Dépannage

### Erreur "Build failed"

1. Vérifiez les logs de build sur Vercel
2. Assurez-vous que `npm run build` fonctionne localement
3. Vérifiez que les variables d'environnement sont configurées

### Erreur "404: NOT FOUND"

La correction du fichier `server/static.ts` a déjà été appliquée. Si vous avez encore des 404 :

1. Vérifiez dans les logs que `dist/public/` contient les fichiers
2. Redéployez avec `npm run build` fraîchement exécuté

### Connexion à la base de données

Si vous utilisez PostgreSQL :

1. Configurez `DATABASE_URL` dans les variables d'environnement Vercel
2. Assurez-vous que la base de données est accessible depuis Vercel
3. Exécutez `npm run db:push` localement si nécessaire

## URLs utiles

- Dashboard Vercel : https://vercel.com/dashboard
- Logs : https://vercel.com/dashboard/projects
- Documentation : https://vercel.com/docs

## Assistance

En cas de problème, consultez les logs détaillés sur le dashboard Vercel ou contactez le support Vercel.
