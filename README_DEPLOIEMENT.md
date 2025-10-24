# Bot Telegram DG2025 - Package de Déploiement Render.com

📅 **Créé le:** 24/10/2025 à 11:42:41 (Heure Bénin UTC+1)
📦 **Version:** DG2025
🌐 **Port:** 10000 (Render.com)
✅ **Protection Anti-Consécutifs Activée**

## 🚀 Instructions de déploiement sur Render.com

### Étape 1: Créer un repository GitHub
1. Créez un nouveau repository sur GitHub
2. Uploadez tous les fichiers de ce package (dg2025.zip)

### Étape 2: Déployer sur Render.com
1. Connectez-vous à [render.com](https://render.com)
2. Cliquez sur **"New +"** → **"Web Service"**
3. Connectez votre repository GitHub
4. Render détectera automatiquement `render.yaml`

### Étape 3: Configurer les Variables d'Environnement
Dans la section **Environment** de Render.com, ajoutez:
- **PORT**: 10000 (déjà configuré dans render.yaml)
- **API_ID**: Obtenez-le sur https://my.telegram.org
- **API_HASH**: Obtenez-le sur https://my.telegram.org
- **BOT_TOKEN**: Créez un bot avec @BotFather sur Telegram
- **ADMIN_ID**: Obtenez votre ID avec @userinfobot sur Telegram

### Étape 4: Déployer
1. Cliquez sur **"Create Web Service"**
2. Attendez le déploiement (2-3 minutes)
3. Le bot sera en ligne 24/7 sur le port 10000 !

## ✅ Fonctionnalités principales

- ✅ **Détection automatique** des parties finalisées (symbole ✅)
- ✅ **Système intelligent** : Détecte carte "6" → Enregistre UNIQUEMENT le jeu N+1 (pas N)
- ✅ **Protection Anti-Consécutifs** : Empêche l'enregistrement de deux numéros consécutifs
- ✅ **Prédiction automatique** :
  - Si total du jeu avec carte 6 > 10,5 → "Joueur" sur le jeu suivant
  - Si total du jeu avec carte 6 ≤ 10,5 → "Banquier" sur le jeu suivant
- ✅ **Export Excel quotidien** à 00h59 (UTC+1)
- ✅ **Reset automatique** à 01h00
- ✅ **Port 10000** configuré pour Render.com
- ✅ **1 SEULE notification** pour le jeu N+1

## 📊 Exemple de fonctionnement

**Jeu #34** avec carte "6" et total=13 → **PAS enregistré** (silence total)
**Jeu #35** (suivant) → **Enregistré dans Excel** avec "Joueur" (car 13 > 10,5)

**Notification unique :**
```
✅ Partie enregistrée (message finalisé)!
Jeu #35 enregistré - Gagnant: Joueur (Suite du jeu #34 avec carte 6)
📊 Statistiques actuelles:
• Total: 4 parties
• Joueur: 3 (75.0%)
• Banquier: 1 (25.0%)
```

## 🚫 Protection Anti-Consécutifs

Le système empêche strictement l'enregistrement de numéros consécutifs :

**Exemple :**
- Jeu #51 avec carte 6 → Enregistre #52 ✅
- Jeu #52 avec carte 6 → **BLOQUÉ** (protection anti-consécutifs) ❌
- Jeu #54 avec carte 6 → Enregistre #55 ✅

## ⚙️ Configuration technique

- **Langage**: Python 3.11
- **Timezone**: Africa/Porto-Novo (UTC+1)
- **Port**: 10000 (Render.com)
- **Framework**: Telethon + aiohttp
- **Export automatique**: 00h59 chaque jour
- **Reset automatique**: 01h00 chaque jour

## 📁 Fichiers inclus dans dg2025.zip

- `main.py` - Script principal du bot
- `game_results_manager.py` - Gestionnaire avec protection anti-consécutifs
- `yaml_manager.py` - Gestionnaire de données YAML
- `requirements.txt` - Dépendances Python
- `render.yaml` - Configuration Render.com (port 10000)
- `.env.example` - Exemple de variables d'environnement
- `README_DEPLOIEMENT.md` - Ce fichier

## 📊 Commandes disponibles

- `/start` - Démarrer le bot et voir les informations
- `/status` - Voir les statistiques actuelles
- `/fichier` - Exporter les résultats en Excel
- `/reset` - Réinitialiser la base de données
- `/deploy` - Créer un nouveau package dg2025.zip
- `/help` - Afficher l'aide complète

---
**Package DG2025 - Optimisé pour Render.com**
*Port 10000 configuré - Protection Anti-Consécutifs - Production Ready*
