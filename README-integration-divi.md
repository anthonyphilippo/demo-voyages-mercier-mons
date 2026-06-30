# Les Voyages Mercier — Maquette web (V2)

Démo statique HTML/CSS/JS de refonte du site **lesvoyagesmercier.be**, pensée pour être réintégrée facilement dans **WordPress + Divi**.

## Arborescence

```
demo-voyages-mercier/
├── index.html                  Accueil
├── voyages-accompagnes.html    Voyages accompagnés (offres 2025-2026)
├── voyages-groupes.html        Voyages de groupes (amis / associations & sociétés)
├── voyages-ski.html            Voyages ski
├── qui-sommes-nous.html        Histoire de l'agence + partenaires
├── contact.html                Coordonnées, horaires, formulaire, carte
├── assets/
│   ├── css/style.css           Design system (variables :root)
│   ├── js/main.js              Header sticky, menu mobile, reveal, FAB
│   └── img/                    Images destinations (Wikimedia Commons) + décors
├── .nojekyll                   Sert le dossier assets/ sur GitHub Pages
└── README-integration-divi.md
```

## Charte / design system

Toutes les couleurs et typos sont centralisées dans `assets/css/style.css` (`:root`) :

| Variable | Valeur | Usage |
|----------|--------|-------|
| `--navy` | `#0d3b4f` | Couleur principale, titres |
| `--teal` | `#1c7d92` | Accents secondaires, icônes |
| `--accent` | `#e08a2c` | Boutons, CTA (soleil / voyage) |
| `--sand` | `#faf6ef` | Fond de page |

Typos : **Playfair Display** (titres) + **Inter** (texte), via Google Fonts.
> ⚠️ La charte définitive (logo, couleurs exactes, photos réelles de l'agence) reste **à valider avec la cliente** avant mise en production.

## Intégration Divi

1. **Theme Builder** → en-tête et pied de page globaux (header/footer identiques sur toutes les pages).
2. Chaque `<section>` est autonome → coller dans un **module Code** Divi, ou recréer en modules natifs.
3. Reporter les variables `:root` dans **Divi → Options du thème → CSS personnalisé**.
4. Brancher le **formulaire** de `contact.html` sur un module *Formulaire de contact* Divi (le formulaire actuel est une démo JS, `data-demo`).
5. Remplacer la carte Google Maps embed par le module *Carte* Divi si souhaité.

## À remplacer avant production

- **Photos** : les visuels de destinations proviennent de Wikimedia Commons (libres) — à remplacer par les photos réelles des voyages / de l'agence.
- **Prix et dates** : repris du programme 2025-2026 publié ; à confirmer / actualiser.
- **Logo** : le monogramme « M » est un placeholder.

## Responsive

Mobile-first. Breakpoints : 1024 px (passage au menu hamburger + bouton d'appel flottant), 980 px, 560 px.
