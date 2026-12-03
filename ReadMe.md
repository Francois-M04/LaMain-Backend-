# AVANT DE COMMENCER, DANS LE DOSSIE BACKEND IL Y A LE DOSSIER SQL Files QUI CONTIENT LE FICHIERS DE REQUETE : gestion_equipements_requetes.SQL POUR POUVOIR EFFECTUER LES DIFFERENTS TESTS NECESSAIRES.


# La Main — Système de Gestion Préventive

Application web de gestion préventive d'équipements pour établissements
(écoles, hôtels, hôpitaux…). Multi-institutions


## Prérequis (à installer sur VOTRE ordinateur)

| Logiciel | Version minimale | Téléchargement |
|---|---|---|
| **Node.js** | 18 ou plus | https://nodejs.org/ (choisir "LTS") |
| **PostgreSQL** | 14 ou plus | https://www.postgresql.org/download/ |
| **PG Admin** | 7 ou plus | https://www.pgadmin.org/download/ |

**Après avoir installé Node.js**, ouvrez un terminal et vérifiez :
```bash
node --version    # doit afficher v18.x.x ou plus
npm --version     # doit afficher 9.x.x ou plus
```

---

## Installation pas à pas

### ÉTAPE 1 — Créer la base de données

#### Option A — Via **PG Admin** (interface graphique)
1. Ouvrir PG Admin
2. Se connecter à votre serveur PostgreSQL (mot de passe que vous avez défini à l'installation)
3. Clic droit sur "Databases" → **Create** → **Database**
4. Nom : **`gestion_equipements`**
5. Cliquer **Save**

#### Option B — Via la ligne de commande (plus rapide)
```bash
# Windows (dans un terminal, PAS PG Admin)
# Adapter le chemin si PostgreSQL est installé ailleurs
"C:\Program Files\PostgreSQL\16\bin\psql" -U postgres -c "CREATE DATABASE gestion_equipements_db;"
```

### ÉTAPE 2 — Créer les tables

Dans le dossier `backend/`, vous avez 3 fichiers SQL. **Exécutez-les DANS CET ORDRE** :

#### 2.1 — `gestion_equipements.sql` (crée les tables)
- **Via PG Admin** :
  1. Sélectionner `lamain_db` dans l'arborescence
  2. Clic droit → **Query Tool**
  3. Ouvrir le fichier `gestion_equipements.sql` (icône dossier)
  4. Cliquer sur ▶️ **Execute** (ou F5)


#### 2.2 — `gestion_equipements_donnees.sql` (données de test — **optionnel**)
- Même procédure
- Ce fichier insère des données d'exemple (ISTEAH, Hôpital Central). pour tester.

**Vérification** : dans PG Admin, clic droit sur `gestion_equipements.db` → **Refresh**, puis parcourir `Schemas` → `public` → `Tables`. Vous devez voir : `institution`, `equipement`, `responsable`, `tache`, `intervention`, `notification`.

### ÉTAPE 3 — Configurer l'application

1. Dans le dossier `backend/`, copiez le fichier `.env.example` et renommez la copie en **`.env`**
   - Windows : clic droit → Copier → Coller → renommer en `.env`

2. Ouvrez `.env` avec Visual Studio et **remplacez les valeurs** :

```env
DB_PASSWORD=VOTRE_MOT_DE_PASSE_POSTGRES
et autres si necessaires 
```
**Le mot de passe PostgreSQL est celui que vous avez défini à l'installation de PostgreSQL.**

3. **(Optionnel)** Modifiez `ADMIN_EMAIL` et `ADMIN_PASSWORD` par vos propres identifiants.

### ÉTAPE 4 — Installer les dépendances

Ouvrez un **terminal**

```bash
# Se placer dans le dossier backend
cd chemin/vers/LaMain/backend

# Installer les dépendances
npm install
```

### ÉTAPE 5 — Créer le compte SuperAdmin

Toujours dans `backend/` :

```bash
node seed-superadmin.js
```

**Résultat attendu :**
```
✅ SuperAdmin créé : votre.email@exemple.com (id=2)
   Email : votre.email@exemple.com
   Nom   : M. François
   Rôle  : SuperAdmin (id_inst=1)
```

**Notez bien** l'email et le mot de passe — vous en aurez besoin pour vous connecter.

### ÉTAPE 6 — Démarrer le serveur

Toujours dans `backend/` :

```bash
npm start
```

**Résultat attendu :**
```
✅ Connexion à PostgreSQL réussie !
Serveur SMTP prêt à envoyer des emails     ← ou "SMTP non disponible" (pas bloquant)
Serveur démarré sur http://localhost:5000
```
**Laissez ce terminal ouvert.** Le serveur doit rester en marche pendant les tests.

### ÉTAPE 7 — Ouvrir l'application

1. Ouvrez **un nouveau terminal** (gardez le premier avec le serveur ouvert)
2. Placez-vous dans le dossier `backend/Public` :
```bash
cd chemin/vers/LaMain-SystemeDeGestion/backend/Public
npx serve .
```
3. Le terminal affiche :
```
Serving!
- Local: http://localhost:3000
```
4. Ouvrez votre navigateur sur **http://localhost:3000/LaMain.html**

Pour plus simple **Alternative sans `npx serve`** : double-cliquez simplement sur `Index.html`Qui se trouve dans le dossier Public.

### ÉTAPE 8 — Se connecter

Sur l'écran de login, utilisez :
- **Email** : celui de l'étape 5 (ou `ADMIN_EMAIL` de `.env`)
- **Mot de passe** : celui de l'étape 5 (ou `ADMIN_PASSWORD` de `.env`)

**Vous êtes connecté !** Le dashboard s'affiche.

---

## Scénario de test recommandé
1. **En tant qu'Admin de l'ISTEAH** (le compte que vous venez de créer) :
   - Se connecter avec l'email/mot de passe de l'admin de l'Hôtel
   - Ajouter des équipements
   - Créer des tâches
   - Déconnexion
---
