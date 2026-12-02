# VocabIngé — Application de révision d'anglais ingénieur

Application web légère (PWA) en mode **flux continu** conçue pour enrichir le vocabulaire anglais professionnel et oral d'un ingénieur. Accessible sur iPhone (via Safari → *Sur l'écran d'accueil*) et sur ordinateur, hébergée sur GitHub Pages.

---

## 🎯 Objectif du projet

L'utilisateur maîtrise déjà la structure de base des phrases en anglais et souhaite désormais :
1. **Élargir son vocabulaire technique et sa culture ingénieur** (mécanique, systèmes, conception, production, etc.).
2. **Fluidifier son expression orale** grâce aux mots de liaison (*albeit, whereas, hence...*).
3. **Apprendre des équivalents naturels aux tics et expressions orales françaises** (*"du coup" → so / as a result*, *"en gros" → basically / long story short*, *"tant qu'à faire" → might as well*).
4. **Pouvoir ajouter facilement des lots de mots** via un simple copier-coller JSON sans perdre sa progression.

---

## 🧠 Moteur d'apprentissage

### 1. Statuts et progression
Chaque fiche possède un statut (`new` | `learning` | `learned`) et un compteur de validations (`streak`) :
- **Nouveau (`new`)** : dès la première rencontre, la fiche passe en `learning` (`streak = 1` si juste, `0` si faux).
- **En cours (`learning`)** : chaque bonne réponse incrémente `streak`. Lorsque `streak >= threshold` (4 par défaut, réglable entre 3 et 5), la fiche passe en `learned`. Une erreur décrémente `streak` (minimum `0`).
- **Appris (`learned`)** : maintenu pour la révision long terme. En cas d'erreur, la fiche redescend en `learning` (`streak = Math.max(1, threshold - 2)`).

### 2. Flux continu & tirage probabiliste
Il n'y a pas de fin de session imposée (l'utilisateur peut réviser 3 mots ou 150 mots d'affilée). À chaque nouvelle carte :
- Un **cooldown** évite de retomber sur les 2 à 3 dernières cartes vues.
- Le statut de la prochaine carte est tiré au sort selon des poids configurables (par défaut : **30 % Nouveaux / 50 % En cours / 20 % Appris**), normalisés automatiquement si une catégorie est vide.

---

## 🗂️ Structure du dépôt

```text
vocab-inge/
├── index.html       # Application complète (HTML + Tailwind CDN + JS vanilla)
├── manifest.json    # Configuration PWA (nom, couleurs, icônes)
├── icon.svg         # Icône vectorielle de l'application
└── README.md        # Contexte et documentation technique
```

---

## 📦 Modèle de données (`localStorage`)

Les données sont stockées localement dans le navigateur sous trois clés :
- `vocabinge_words_v1` : tableau d'objets `Word`
- `vocabinge_settings_v1` : préférences utilisateur (`threshold`, `weights`, `direction`, `activeCategory`)
- `vocabinge_session_v1` : compteur de mots révisés dans la session en cours

### Format d'un mot (`Word`)
```json
{
  "id": "w_m4k9x2_ab12c",
  "fr": "compromis (technique)",
  "en": "trade-off",
  "category": "tech",
  "example": "There is always a trade-off between battery life and processing power.",
  "note": "Indispensable en revue de design.",
  "status": "new",
  "streak": 0
}
```
Catégories valides : `"tech"`, `"linking"`, `"expressions"`.

### Format d'import en lot (JSON)
Pour ajouter des mots depuis l'onglet **Importer**, fournir un tableau JSON avec les champs suivants (`example` et `note` sont optionnels ; les doublons sont ignorés automatiquement) :
```json
[
  {
    "fr": "jeu mécanique",
    "en": "backlash",
    "category": "tech",
    "example": "We need to reduce backlash in the gearbox.",
    "note": "Très courant en mécanique et robotique."
  }
]
```

---

## 🛠️ Conventions pour le développement (VS Code / AntiGravity)

- **Stack** : HTML5, Tailwind CSS (CDN), JavaScript Vanilla (ES6+), Web Speech API (`en-US` pour la prononciation). Zéro étape de build nécessaire pour déployer sur GitHub Pages.
- **Design** : Mobile-first, thème sombre (`zinc-950` / `indigo-500`), optimisé pour une utilisation à une main sur iPhone (barre de navigation en bas sur mobile, raccourcis clavier `Espace`, `←`/`1`, `→`/`2` sur desktop).
- **Rétrocompatibilité** : Toujours préserver les clés `localStorage` existantes lors des évolutions afin de ne pas effacer la progression de l'utilisateur.

---

## 🚀 Pistes d'évolution (Roadmap)

- [ ] Ajouter un **Service Worker (`sw.js`)** pour un fonctionnement 100 % hors-ligne (mode avion / transports).
- [ ] Ajouter un mode **saisie clavier** optionnel en complément de l'auto-évaluation rapide.
- [ ] Ajouter des **statistiques d'historique** (mots révisés par jour, série de jours consécutifs).
- [ ] Synchronisation multi-appareils (ex. Firebase / Supabase) si besoin entre iPhone et ordinateur.