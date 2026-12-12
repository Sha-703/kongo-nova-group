# Kongo Nova Group

Site vitrine statique du groupe congolais multi-activités **Kongo Nova Group** (RDC).

## 📋 Présentation

Kongo Nova Group est un groupe congolais composé de deux pôles complémentaires :

| Pôle | Activité |
|------|----------|
| **Kongo Nova Tech** | Cabinet de consultation en matière numérique (CCMN) — diagnostic, choix de solutions, conception de systèmes, digitalisation, cybersécurité |
| **Kongo Nova Transport** | Transport de personnes et location de véhicules sur l'axe Matadi – Kimpese – Lukala – Mbanza-Ngungu – Kinshasa |

## 📁 Structure du projet

```
Kongo Nova Group/
├── agent.md                  # Documentation complète pour toute IA / développeur
├── README.md                 # Ce fichier
├── index.html                # Page d'accueil
├── apropos.html              # À propos (CEO, histoire, valeurs)
├── kongo-nova-tech.html      # Kongo Nova Tech (CCMN)
├── kongo-nova-transport.html # Kongo Nova Transport
├── css/
│   └── style.css             # Feuille de styles unique
├── photo/                    # Images du site
└── .gitignore                # Fichiers ignorés par Git
```

## 🚀 Mise en ligne (hébergement statique)

Ce site est **100% statique** (HTML/CSS/JS vanilla, aucun framework, aucun build requis).

### Option 1 — GitHub Pages (recommandé, gratuit)

1. Poussez ce dépôt sur GitHub :
   ```bash
   git remote add origin https://github.com/VOTRE-UTILISATEUR/kongo-nova-group.git
   git branch -M master
   git push -u origin master
   ```

2. Dans les paramètres du dépôt GitHub, allez dans **Settings > Pages**.
3. Sélectionnez la branche `master` et le dossier `/ (root)`.
4. Cliquez sur **Save**.
5. Votre site sera en ligne à l'adresse : `https://VOTRE-UTILISATEUR.github.io/kongo-nova-group/`

### Option 2 — Netlify (gratuit, avec formulaire de contact possible)

1. Glissez-déposez le dossier du site sur [netlify.com/drop](https://app.netlify.com/drop), ou connectez votre dépôt GitHub.
2. Votre site sera déployé automatiquement avec une URL `https://monsite.netlify.app`.
3. Pour activer un vrai formulaire de contact, ajoutez `netlify` à vos balises `<form>` et créez un fichier `netlify.toml` à la racine.

### Option 3 — Vercel

1. Connectez votre dépôt GitHub sur [vercel.com](https://vercel.com).
2. Importez le dépôt `kongo-nova-group`.
3. Déploiement automatique à chaque push.

### Option 4 — Hébergement classique (FTP)

1. Connectez-vous à votre hébergement via FTP.
2. Transférez tous les fichiers du dossier (sauf `.git`, `.gitignore`, `agent.md`, `README.md`) dans le répertoire racine (`public_html` ou `www`).
3. Assurez-vous que `index.html` se trouve à la racine.

## 🛠️ Technologies utilisées

- **HTML5** sémantique
- **CSS3** (variables CSS, grid, flexbox, responsive)
- **JavaScript vanilla** (pas de framework, aucune dépendance)
- Aucune étape de build requise — ouvrez directement `index.html` dans un navigateur

## 📞 Contact

- **E-mail** : shrlongo@gmail.com
- **WhatsApp** : +243 895 499 412
- **Adresse** : Kongo Central — Mbanza-Ngungu, quartier Noki, Av. du Palmier n°313, référence Camp Onatre n°5259

## 📄 Licence

Tous droits réservés © 2026 Kongo Nova Group — République Démocratique du Congo.
