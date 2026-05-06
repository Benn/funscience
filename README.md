# Labo de maths & physique

Site éducatif interactif — du CM2 à la Terminale &nbsp;·&nbsp; 33 widgets interactifs.  
**Zéro dépendance, zéro build tool.** Ouvrez simplement `index.html` dans un navigateur.

## Démarrage rapide

```
Double-cliquez sur index.html
```

Compatible avec tous les navigateurs modernes (Chrome, Firefox, Safari, Edge).  
Fonctionne en local sans serveur. Déployable sur GitHub Pages ou Netlify par glisser-déposer.

## Widgets (33)

| # | Widget | Matière | Niveau | Fichier |
|---|--------|---------|--------|---------|
| 1 | Fonctions affines | Maths | Lycée | `widgets/fonctions-affines.html` |
| 2 | Second degré | Maths | Lycée | `widgets/second-degre.html` |
| 3 | Théorème de Pythagore | Maths | Collège | `widgets/pythagore.html` |
| 4 | Cercle trigonométrique | Maths | Lycée | `widgets/trigo-cercle.html` |
| 5 | Dérivée — tangente mobile | Maths | Lycée | `widgets/derivee.html` |
| 6 | Suites numériques | Maths | Lycée | `widgets/suites.html` |
| 7 | Loi normale | Maths | Lycée | `widgets/loi-normale.html` |
| 8 | Transformations géométriques | Maths | Collège | `widgets/transformations.html` |
| 9 | Fractions | Maths | CM2–6e | `widgets/fractions.html` |
| 10 | Proportionnalité | Maths | CM2–6e | `widgets/proportionnalite.html` |
| 11 | Chute libre | Physique | Lycée | `widgets/chute-libre.html` |
| 12 | Pendule simple | Physique | Lycée | `widgets/pendule.html` |
| 13 | Loi d'Ohm | Physique | Collège | `widgets/loi-ohm.html` |
| 14 | Réfraction | Physique | Lycée | `widgets/refraction.html` |
| 15 | États de la matière | Chimie | Collège | `widgets/etats-matiere.html` |
| 16 | Régression linéaire | Maths | Lycée | `widgets/regression-lineaire.html` |
| 17 | Périmètre et aire des polygones | Maths | Collège | `widgets/polygones.html` |
| 18 | Lumière et ombres | Physique | Collège | `widgets/lumiere-ombres.html` |
| 19 | Phases de la Lune | Physique | Collège | `widgets/phases-lune.html` |
| 20 | Mouvement circulaire | Physique | Lycée | `widgets/mouvement-circulaire.html` |
| 21 | Effet Doppler | Physique | Lycée | `widgets/effet-doppler.html` |
| 22 | Titrage pH-métrique | Chimie | Lycée | `widgets/ph-titrage.html` |
| 23 | Équilibre des réactions | Chimie | Collège | `widgets/equilibre-chimique.html` |
| 24 | Aire d'un triangle | Maths | Collège | `widgets/aire-triangle.html` |
| 25 | Somme des angles d'un triangle | Maths | Collège | `widgets/somme-angles-triangle.html` |
| 26 | Périmètre du cercle | Maths | Collège | `widgets/pi-perimetre-cercle.html` |
| 27 | Théorème de Thalès | Maths | Collège | `widgets/thales.html` |
| 28 | Aire du cercle | Maths | Collège | `widgets/aire-cercle.html` |
| 29 | Lentilles Minces | Physique | Lycée | `widgets/optique-lentilles.html` |
| 30 | Orbites & Gravitation | Physique | Lycée | `widgets/orbite-gravitation.html` |
| 31 | Énergie Mécanique | Physique | Collège/Lycée | `widgets/energie-mecanique.html` |
| 32 | Modèle Atomique de Bohr | Chimie | Collège/Lycée | `widgets/atome-bohr.html` |
| 33 | Décroissance Radioactive | Chimie | Lycée | `widgets/decroissance-radioactive.html` |

## Architecture

```
/
├── index.html          ← Page d'accueil + catalogue filtrable
├── style.css           ← Design system global
├── widgets/            ← 33 widgets autonomes (utilisables en iframe ou standalone)
└── README.md
```

Chaque widget est un fichier HTML autonome avec CSS et JS inline.

## Design system

- **Typographie** : Georgia (labels) + Courier New (formules/valeurs)
- **Couleurs** : vert `#1D9E75`, violet `#7F77DD`, corail `#D85A30`, bleu `#378ADD`, ambre `#BA7517`
- **Mode sombre** automatique via `prefers-color-scheme`
- **Canvas 2D natif** pour tous les repères orthonormaux
- **requestAnimationFrame** pour toutes les animations

## Déploiement

**GitHub Pages** : poussez le dossier sur une branche `gh-pages`.  
**Netlify** : glissez-déposez le dossier dans l'interface Netlify Drop.  
**Local** : ouvrez `index.html` directement dans le navigateur (file://).
