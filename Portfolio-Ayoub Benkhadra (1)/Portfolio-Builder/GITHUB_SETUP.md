# Configuration GitHub & Déploiement Automatique

## 🚀 Workflows GitHub Actions

Deux workflows automatiques ont été configurés :

### 1. **CI Workflow** (`.github/workflows/ci.yml`)
Exécuté sur chaque push et pull request vers `main` ou `develop`:
- ✅ Installe les dépendances
- ✅ Vérifie les types TypeScript
- ✅ Build l'application
- ✅ Rapporte les erreurs

### 2. **Deploy Workflow** (`.github/workflows/deploy.yml`)
Exécuté automatiquement sur push vers `main`:
- 🚀 Déploie automatiquement sur Vercel
- 🔐 Authentification sécurisée avec tokens

## 📋 Configuration Requise

### Étape 1: Créer un Repository GitHub

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/VOTRE_USERNAME/Portfolio-Builder.git
git push -u origin main
```

### Étape 2: Configurer les Secrets GitHub pour Vercel

Les workflows ont besoin de 3 secrets pour fonctionner:

1. **VERCEL_TOKEN** - Token d'authentification Vercel
2. **VERCEL_ORG_ID** - ID de l'organisation Vercel
3. **VERCEL_PROJECT_ID** - ID du projet Vercel

#### Comment obtenir ces informations:

**VERCEL_TOKEN:**
1. Allez sur https://vercel.com/account/tokens
2. Cliquez "Create Token"
3. Copiez le token

**VERCEL_ORG_ID & VERCEL_PROJECT_ID:**
```bash
# Installez la CLI Vercel si ce n'est pas fait
npm i -g vercel

# Liez votre projet à Vercel
vercel link

# Les IDs seront sauvegardés dans .vercel/project.json
cat .vercel/project.json
```

#### Ajouter ces secrets au repository:

1. Allez sur votre repository GitHub
2. Settings → Secrets and variables → Actions
3. Cliquez "New repository secret"
4. Ajoutez les 3 secrets:
   - `VERCEL_TOKEN`: Votre token Vercel
   - `VERCEL_ORG_ID`: Copiez depuis `.vercel/project.json`
   - `VERCEL_PROJECT_ID`: Copiez depuis `.vercel/project.json`

## 🔄 Flux de Déploiement

```
Vous commitez → Push sur GitHub → CI Workflow exécuté →  ✅ Tests & Build
                                                                ↓
                                                    Main branch? → Deploy Workflow
                                                         ↓
                                                    🚀 Déploie sur Vercel
```

## 📝 Fichiers de Configuration

- `.github/workflows/ci.yml` - Tests et build automatiques
- `.github/workflows/deploy.yml` - Déploiement sur Vercel
- `vercel.json` - Configuration Vercel
- `.vercelignore` - Fichiers à ignorer lors du déploiement

## ✅ Vérification

Après chaque push, vous pouvez vérifier:

**Workflows GitHub:**
- Allez sur votre repo → Actions
- Voyez les workflows exécutés avec ✅ ou ❌

**Déploiement Vercel:**
- Dashboard Vercel: https://vercel.com/dashboard
- Logs en temps réel du déploiement

## 🐛 Troubleshooting

**Erreur "Secrets not found":**
- Vérifiez que les secrets sont bien configurés dans Settings → Secrets

**Build échoue:**
- Vérifiez les logs GitHub Actions
- Assurez-vous que `npm run build` fonctionne localement: `npm run build`

**Déploiement échoue:**
- Vérifiez le VERCEL_TOKEN
- Vérifiez les VERCEL_ORG_ID et VERCEL_PROJECT_ID dans `.vercel/project.json`
- Consultez les logs Vercel

## 📚 Ressources

- [GitHub Actions Docs](https://docs.github.com/en/actions)
- [Vercel GitHub Integration](https://vercel.com/docs/deployments/git)
- [Vercel CLI Reference](https://vercel.com/docs/cli)
