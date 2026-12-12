# agent.md — Contexte projet Kongo Nova Group

> Fichier de référence pour toute IA (ou développeur) intervenant sur ce projet.
> **Dernière mise à jour : 12 décembre 2026** — à mettre à jour à chaque évolution significative du site.

---

## 1. Résumé du projet

**Kongo Nova Group** est un site vitrine statique (HTML/CSS/JS, sans framework ni build) pour un groupe congolais multi-activités basé en République Démocratique du Congo (RDC).

- **Slogan / positionnement :** « L'innovation au service du développement congolais »
- **Zone d'activité :** Kinshasa et Kongo Central (RDC)
- **3 pôles :**
  - **Kongo Nova Tech** — cabinet numérique (systèmes, web, applications, maintenance)
  - **Kongo Nova Transport** — transport de personnes (ligne Kimpese–Kinshasa) et fret
  - **Kongo Nova Transformation** — transformation/conditionnement du manioc (poudre et feuilles/pondu)
- **Public cible :** entreprises, ménages, collectivités congolaises
- **Objectif du site :** présenter le groupe, ses 3 pôles et générer des contacts (téléphone, e-mail, WhatsApp)
- **Langue :** français exclusivement (`<html lang="fr">`)
- **Année de copyright affichée :** 2026

---

## 2. Stack technique

| Élément | Détail |
|---|---|
| Type de site | Statique, multi-pages |
| HTML | HTML5 sémantique, 5 pages |
| CSS | 1 seul fichier : `css/style.css` (~838 lignes, ~15 Ko) |
| JS | JavaScript vanilla **inline** en bas de chaque page (pas de fichier `.js`) |
| Frameworks / dépendances | **Aucun** (pas de npm, pas de Tailwind, pas de jQuery) |
| Build / bundler | **Aucun** |
| Police | Pile système : `-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif` |
| Encodage | UTF-8 |
| Versioning | Le dossier n'est **pas** un dépôt Git (aucun `.git`) |

### Lancer le site

Aucune installation requise :

- Ouvrir directement `index.html` dans un navigateur, **ou**
- Servir le dossier (recommandé pour un rendu identique à la prod) :
  ```powershell
  cd "E:\Default Project\Kongo Nova Group"
  npx serve .
  # ou : python -m http.server 8000
  ```

### Arborescence réelle

```
Kongo Nova Group/
├── agent.md                          ← ce fichier
├── index.html                        ← Accueil (10,9 Ko)
├── apropos.html                      ← À propos (7,9 Ko)
├── kongo-nova-tech.html              ← Pôle numérique (5,0 Ko)
├── kongo-nova-transport.html         ← Pôle transport (5,1 Ko)
├── kongo-nova-transformation.html    ← Pôle manioc (5,1 Ko)
├── css/
│   └── style.css                     ← styles globaux (15 Ko)
└── photo/                            ← 11 images JPG (~66 Mo au total)
    ├── admin-data-center-using-system-monitoring-software-tablet-device.jpg
    ├── arrangement-nutritious-cassava-roots.jpg
    ├── arrangement-nutritious-cassava-roots (1).jpg
    ├── arrangement-nutritious-cassava-roots (2).jpg
    ├── close-up-hot-freshly-fried-french-fries-metal-basket.jpg
    ├── close-up-man-working-computer-chips.jpg
    ├── delicious-french-fried-potato-mix-with-chilly-powder-wooden-table.jpg   (non utilisé)
    ├── delicious-french-fried-potato-mix-with-chilly-powder-wooden-table (1).jpg (non utilisé)
    ├── flat-lay-french-fries-bowl.jpg
    ├── group-multinational-busy-people-working-office.jpg
    ├── images (1).jpg
    └── images (2).jpg
```

> ⚠️ Les noms d'images contiennent des **espaces** et des **parenthèses** (`arrangement-... (1).jpg`). Ne jamais les renommer sans mettre à jour **toutes** les balises `<img>` correspondantes.

---

## 3. Identité de marque

| Élément | Valeur |
|---|---|
| Nom | **KONGO NOVA GROUP** (logo texte : « KONGO NOVA » + « GROUP » en jaune) |
| Couleur primaire | `#005a8c` (bleu institutionnel) |
| Primaire foncée | `#003d66` (header/footer/CTA) |
| Accent | `#fcd303` (jaune, référence au drapeau RDC) |
| Texte | `#1a1a2e` |
| Texte secondaire | `#5b6575` |
| Fond clair | `#f4f6f9` |
| Bordure | `#e2e6ea` |
| Rayon de bordure | 6–12 px |
| Ombre standard | `0 4px 12px rgba(0,0,0,0.08)` |
| Ton éditorial | Professionnel, chaleureux, patriotique, orienté impact local |

Toutes ces valeurs sont centralisées dans `:root` au début de `css/style.css`. **Toujours passer par les variables CSS** plutôt que coder des couleurs en dur.

---

## 4. Inventaire des pages

Toutes les pages partagent la **même structure** : `<header>` sticky avec logo + nav + burger, puis contenu, puis section CTA `#contact`, bouton retour en haut, `<footer>`, et un `<script>` inline.

| Page | Titre `<title>` | Contenu principal | Ancres internes |
|---|---|---|---|
| `index.html` | Kongo Nova Group — innovation et développement en RDC | Hero plein écran (photo de fond floutée + texte par-dessus), section pôles avec **Tech et Transport uniquement**, chiffres clés animés, galerie produits (manicoc), contact | `#poles`, `#galerie-manioc`, `#contact` |
| `apropos.html` | Kongo Nova Group — À propos \| RDC | Hero, « Notre CEO » (Kibambe Longo Charia, photo moi.jpeg), « Notre histoire », « Nos valeurs » (5 cartes), « Notre impact » (chiffres), contact | `#contact` |
| `kongo-nova-tech.html` | Kongo Nova Tech — Conseil en systèmes numériques | RDC | Hero (CCMN), « Ce que nous sommes », 5 domaines d'intervention, « Notre approche », « Pourquoi Kongo Nova Tech », « Ce que nous ne faisons pas », contact | `#contact` |
| `kongo-nova-transport.html` | Kongo Nova Transport — Voyage et location de véhicules | Kongo Central | Hero (H1 : « Voyagez en toute sécurité, sur l'axe Matadi – Kinshasa »), « Ce que nous sommes », 4 services (transport personnes, location avec/sans chauffeur, occasions/cérémonies, déplacements sur mesure), grille zone d'activité (Matadi · Kimpese · Lukala · Mbanza-Ngungu · Kinshasa), 5 engagements, « Comment réserver », contact | `#contact` |
| `kongo-nova-transformation.html` | Kongo Nova Transformation — manioc transformé en RDC | Hero, 2 produits (poudre, pondu), 3 garanties, contact | `#contact` |

### Navigation (identique sur les 5 pages)

Ordre exact : `Accueil` → `Kongo Nova Tech` → `Kongo Nova Transport` → `Kongo Nova Transformation` → `À propos` → bouton `Contact`.

- La page courante porte la classe `active` sur son lien (présent uniquement dans `apropos.html` actuellement ; les autres pages n'ont pas de lien actif stylé).
- Le bouton Contact pointe vers `#contact` (section présente sur **chaque** page).

### Détail des contenus métier

**Chiffres clés (répétés sur index + apropos) :**
- 3 pôles d'activité
- 2 villes couvertes (Kinshasa, Kimpese/Kongo Central)
- 100 % hygiène et qualité

**Valeurs (apropos) :** Ancrage local, Innovation, Fiabilité, Hygiène et qualité, Impact.

**Offres Tech (CCMN — Cabinet de Conseil en Matière Numérique) :**
- Conseil en stratégie numérique et systèmes d'information (diagnostic, feuille de route, cahiers des charges)
- Assistance au choix et à l'acquisition de solutions (analyse des besoins, comparaison, sélection de prestataire, évaluation des coûts)
- Conception de systèmes informatiques sur mesure (gestion, applications métiers légères, intégration, documentation, formation)
- Digitalisation des opérations et des processus (suivi commandes/livraisons, stocks, automatisation, accompagnement au changement)
- Conseil en cybersécurité et protection des données (diagnostic sécurité, sensibilisation, recommandations)
- Approche : écoute, partir de l'existant, livrer progressivement, former jusqu'à l'autonomie. Indépendance éditoriale (lié à aucun éditeur).

**Offres Transport :** ligne régulière Kimpese–Kinshasa, fret de marchandises (matières premières et produits transformés), ponctualité, véhicules entretenus, sécurité, tarifs clairs.

**Produits Transformation :** poudre/farine de manioc en sachets, feuilles de manioc (pondu) emballées ; hygiène certifiée, prix stables, qualité constante.

---

## 5. Coordonnées (source de vérité)

Ces informations sont **dupliquées dans les 5 pages** (section `.cta#contact`). Toute modification doit être appliquée partout.

| Champ | Valeur actuelle |
|---|---|
| Téléphone | `+243 895 499 412` |
| WhatsApp | `+243 895 499 412` |
| E-mail | `shrlongo@gmail.com` (lien `mailto:`) |
| Adresse | Kongo Central — Mbanza-Ngungu, quartier Noki, Av. du Palmier n°313, référence Camp Onatre n°5259 |

Libellés des boutons CTA selon la page : « Nous envoyer un message » (accueil, à propos), « Demander un devis » (tech), « Réserver un transport » (transport), « Passer commande » (transformation).

---

## 6. Architecture CSS (`css/style.css`)

Le fichier est organisé en blocs commentés :

1. **Variables + reset** (`:root`, `box-sizing`, `img`, anti-scroll horizontal)
2. **Galerie** (`.gallery-grid`, `.gallery-item`, `.gallery-img`)
3. **Base** (`.container` max 1140 px, `a`, `ul`, `.section`, `.section-title`)
4. **Boutons** (`.btn`, `.btn-primary`, `.btn-outline`, `.btn-3d`)
5. **Header / nav** (`.topbar`, `.logo`, `.nav-links`, `.menu-toggle`)
6. **Hero** (`.hero`, `.hero-actions`)
7. **Cartes** (`.poles-grid`, `.pole-card`, `.arguments-grid`, `.arg-card`, `.features-list`, `.two-col`)
8. **CTA + footer + contact**
9. **Responsive** (`768px`, `480px`)
10. **Animations** (`fadeIn`, `slideUp`, `pulse`, `reveal`, `typewriter`, `draw-line`, `float`)
11. **Effets 3D** (`.scene-3d`, `.card-3d`, `.image-3d`, `.pole-card-3d`)
12. **`prefers-reduced-motion`** (désactive les animations)

### Animation 3D du titre hero (accueil)
La classe `.title-3d` appliquée au `<h1>` du hero de `index.html` ajoute une animation 3D continue (flottement + légère rotation X/Y) et un effet de rotation au survol. Désactivée avec `prefers-reduced-motion`.

### Classes utilitaires / composants à réutiliser

| Classe | Usage |
|---|---|
| `.container` | Largeur max 1140 px + padding |
| `.section` | Padding vertical 60 px |
| `.section-title` | Titre de section bleu centré |
| `.two-col` | Grille 2 colonnes (passe en 1 colonne < 768 px) |
| `.features-list` | Grille de listes à puce jaune |
| `.arguments-grid` / `.arg-card` | Grille de cartes d'arguments/valeurs |
| `.poles-grid` / `.pole-card` | Cartes des 3 pôles |
| `.btn .btn-primary` / `.btn-outline` | Boutons |
| `.gallery-grid` / `.gallery-item` | Galerie produits |
| `.reveal` + `.reveal-delay-1/2/3` | Apparition au scroll (gérée par JS) |
| `.stagger-1/2/3` | Décalage d'animation (alias des delays) |
| `.counter` + `data-target` | Compteurs animés |
| `.typewriter` | Effet machine à écrire (voir limites §9) |
| `.scene-3d` / `.image-3d` | Effets de perspective 3D sur images |
| `.scroll-top` | Bouton « retour en haut » flottant |

### Media queries

- `max-width: 768px` : menu burger, `two-col` sur 1 colonne, hero réduit, CTA ajusté.
- `max-width: 480px` : titres réduits, galerie en 2 colonnes.
- `prefers-reduced-motion: reduce` : toutes les animations/transitions coupées, `.reveal` visible.

---

## 7. JavaScript (inline, dupliqué)

Chaque page embarque un script quasi identique. Il gère :

1. **Menu burger** : `toggle` clique → `nav.classList.toggle('open')`.
2. **Bouton retour en haut** : devient `.visible` au-delà de 300 px de scroll, remonte en smooth.
3. **Révélation au scroll** : ajoute `.reveal` aux sélecteurs ciblés puis observe via `IntersectionObserver` (threshold 0.1) et ajoute `.active`.
4. **Compteurs animés** (index + apropos uniquement) : `IntersectionObserver` (threshold 0.5), incrémente jusqu'à `data-target` toutes les 20 ms.

Liste des sélecteurs révélés, **différente selon la page** :

- `index.html` : `.section-title, .features-list, .two-col, .cta, .poles-grid, .arguments-grid, .hero, .pole-card, .arg-card, .gallery-item`
- `apropos.html` : `.section-title, .arguments-grid, .two-col, .cta, .hero, .arg-card`
- Les 3 pages pôles : `.section-title, .features-list, .two-col, .cta`

> Le script n'est pas factorisé : toute correction de comportement doit être reportée dans les 5 fichiers (ou déplacée dans un `js/main.js` partagé, amélioration recommandée).

---

## 8. Règles d'or pour une IA / un développeur

1. **Rester en HTML/CSS/JS vanilla.** Ne pas introduire de framework, de build ou de dépendance sans demande explicite.
2. **Tout le contenu visible est en français.** Conserver le ton et les accents.
3. **Duplication assumée :** header, nav, footer, section contact et script sont copiés dans chaque page. Toute modification structurelle doit être répliquée sur les **5 pages**, en adaptant la classe `active` de la nav.
4. **Ne pas casser les chemins relatifs.** Les pages sont à la racine et référencent `css/style.css` et `photo/...`. Les images ont des noms avec espaces/parenthèses : les copier tels quels.
5. **Conserver le design system.** Utiliser les variables CSS (`--primary`, `--accent`, etc.) et les classes existantes plutôt que des styles inline. Les styles inline présents sur les `<img>` sont de la dette technique : on peut les migrer vers `.image-3d` / `.scene-3d`.
6. **Préserver l'accessibilité existante.** Garder les `alt`, `aria-label`, la structure de titres (`h1` unique par page, `h2` pour les sections).
7. **Si un lien de nav ou un texte de contact change, le faire partout** (rechercher `#contact`, `+243 895 499 412`, `shrlongo@gmail.com`, `[Adresse]`).
8. **Tester en responsive** : 360 px (mobile), 768 px (tablette), 1200 px+ (desktop). Vérifier l'absence de scroll horizontal.
9. **Ne pas supprimer une image ou une classe sans vérifier son utilisation** via une recherche globale.
10. **Ne pas commiter de secrets.** Le site n'en contient pas ; garder cette propriété.

### Nouveaux composants ajoutés
- `.title-3d` : animation 3D sur le titre hero de l'accueil.

### Checklist avant de livrer une modification

- [ ] Les 5 pages s'ouvrent sans erreur console.
- [ ] Le menu burger fonctionne en mobile.
- [ ] Les liens de navigation pointent vers les bons fichiers.
- [ ] Les coordonnées sont identiques partout.
- [ ] Les `alt` décrivent toujours l'image.
- [ ] Aucun débordement horizontal (hero, titres `.typewriter`, galerie).
- [ ] Les animations se désactivent avec `prefers-reduced-motion`.
- [ ] Ce fichier `agent.md` est mis à jour si la structure change.

---

## 9. Problèmes connus / dette technique

### Contenu & données
- **Adresse non renseignée** : `[Adresse]` apparaît dans les 5 sections contact.
- **E-mail sur Gmail** (`shrlongo@gmail.com`) plutôt qu'un domaine professionnel — à professionnaliser si possible.
- **Images d'illustration non authentiques** : la galerie « manioc » utilise des photos de frites/pommes de terre, et les visuels proviennent manifestement de banques d'images. Les `alt` parlent de manioc. Risque de crédibilité ; prévoir de vraies photos des produits.
- **Année de fondation absente** dans « Notre histoire » (`apropos.html`).
- **Fautes mineures** : `aria-label="Icone numérique"` / `"Icone transport"` / `"Icone transformation"` dans `index.html` (accents manquants sur « Icône »).

### Performance
- **66 Mo d'images** au total, dont plusieurs fichiers de **12 à 20 Mo** (`close-up-man-working-computer-chips.jpg` ≈ 19,8 Mo, `group-multinational-busy-people-working-office.jpg` ≈ 12,2 Mo). Le chargement initial est très lourd.
- **Aucun `loading="lazy"`** sur les images sous la ligne de flottaison.
- **Aucune image en WebP/AVIF**, aucune version redimensionnée (`srcset` absent).
- Images sans attributs `width`/`height` → risque de layout shift (CLS).
- 2 images inutilisées : `delicious-french-fried-potato-mix-with-chilly-powder-wooden-table.jpg` et sa variante `(1).jpg` (~13,7 Mo à elles deux).

### CSS
- **`h1.typewriter` en `white-space: nowrap`** avec une longueur d'animation fixe (`steps(40)`) : sur mobile, les titres longs peuvent être **coupés/déborder** (le texte dépasse la largeur et `overflow: hidden` le masque). À remplacer par une animation de révélation ou `width: fit-content` + wrapping.
- **`.section-title.draw-line`** est en `display: inline-block` : les titres avec cette classe peuvent ne pas être centrés comme les autres (incohérence d'alignement).
- **Règles `img` dupliquées** (deux blocs identiques).
- **Styles inline répétés** sur les images (border-radius, box-shadow, max-width…) au lieu d'une classe dédiée.
- Classes probablement **inutilisées** : `.card-3d`, `.btn-3d`, `.image-placeholder`, `.section-subtitle`.
- L'animation `.draw-line` se joue au chargement (pas au scroll), ce qui peut passer inaperçue.

### JavaScript / robustesse
- **Script dupliqué 5 fois** (~50 lignes identiques) → maintenance coûteuse.
- **`reveal` présent en dur dans le HTML** (cartes de l'accueil) : si le JS échoue, ces blocs restent invisibles (`opacity: 0`). Le reste est ajouté par JS, donc dégradé acceptable, mais à sécuriser (classe `no-js` ou révélation par défaut).
- Compteurs initialisés à `0` en HTML : sans JS, ils affichent 0.
- Menu mobile : pas de `aria-expanded` / `aria-controls` sur `.menu-toggle`, pas de fermeture au clic sur un lien ni de touche Échap.

### SEO / découverte
- Bons points : `lang="fr"`, `<title>` et `meta description` uniques par page, structure de titres.
- Manquants : **favicon**, **Open Graph / Twitter Card**, **canonical**, **données structurées** (`Organization`/`LocalBusiness`), `sitemap.xml`, `robots.txt`, page `404`.
- Pas de lien `rel="noopener"` (aucun lien externe actuellement).
- Le nom de domaine n'apparaît nulle part (site pas encore déployé ?).

---

## 10. Améliorations recommandées (par priorité)

1. **Performance** — compresser/redimensionner les images (max ~1600 px de large, qualité 75–80, WebP), ajouter `loading="lazy"` + `width`/`height`, supprimer les 2 images inutilisées. Objectif : < 2–3 Mo au premier chargement.
2. **Contenu** — renseigner l'adresse réelle, remplacer les photos de frites par de vraies photos de manioc, ajouter l'année de fondation, corriger « Icone » → « Icône ».
3. **Refactor léger** — extraire le script commun dans `js/main.js` et créer des includes (ou au minimum centraliser les coordonnées) ; déplacer les styles inline des images vers `style.css`.
4. **Corriger le `.typewriter`** pour éviter la troncature des titres sur mobile.
5. **Accessibilité** — `aria-expanded`/`aria-controls` sur le burger, fermeture Échap, lien d'évitement (« Aller au contenu »), focus visibles.
6. **SEO** — favicon, Open Graph, canonical, JSON-LD `Organization`, `robots.txt`, `sitemap.xml`.
7. **Conversion** — remplacer/compléter les `mailto:` par un vrai formulaire (Formspree, Netlify Forms, ou backend) et des liens WhatsApp `https://wa.me/243895499412`.
8. **Versioning** — initialiser un dépôt Git et un `.gitignore`.
9. **Déploiement** — domaine propre + HTTPS, puis mise à jour de l'adresse e-mail professionnelle.

---

## 11. Correspondance images → pages

| Image | Utilisation |
|---|---|
| `moi.jpeg` | Photo du CEO Kibambe Longo Charia, section « Notre CEO » sur `apropos.html` |
| `group-multinational-busy-people-working-office.jpg` | Hero accueil + hero à propos |
| `close-up-man-working-computer-chips.jpg` | Hero Tech + section histoire (à propos) |
| `admin-data-center-using-system-monitoring-software-tablet-device.jpg` | Section « Notre approche » (Tech) |
| `images (1).jpg` | Hero Transport |
| `images (2).jpg` | Section services (Transport) |
| `flat-lay-french-fries-bowl.jpg` | Hero Transformation + galerie « Manioc frit » |
| `close-up-hot-freshly-fried-french-fries-metal-basket.jpg` | Section produits (Transformation) + galerie « Manioc frit croustillant » |
| `arrangement-nutritious-cassava-roots.jpg` | Illustration pôles (accueil) + galerie « Poudre de manioc » |
| `arrangement-nutritious-cassava-roots (1).jpg` | Galerie « Feuilles de manioc (pondu) » |
| `arrangement-nutritious-cassava-roots (2).jpg` | Galerie « Racines de manioc frais » |
| `delicious-french-fried-potato-mix-with-chilly-powder-wooden-table.jpg` | **Non utilisée** |
| `delicious-french-fried-potato-mix-with-chilly-powder-wooden-table (1).jpg` | **Non utilisée** |

---

## 12. Historique de ce fichier

| Date | Changement |
|---|---|
| 2026-12-12 | Création initiale : analyse complète du site (5 pages, CSS, JS, images, dette technique, recommandations). |
