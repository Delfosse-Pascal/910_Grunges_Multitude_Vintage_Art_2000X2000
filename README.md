# 910 Grunges · Multitude · Vintage · Art — Galerie hors-ligne

<!-- bloc-github:debut -->
> 📦 **Dépôt GitHub de la collection « 910_Grunges_Multitude_Vintage_Art_2000X2000 »** — fichiers texte uniquement ; les médias restent sur le site.

- 🌐 **Site en ligne** : <https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/910_Grunges_Multitude_Vintage_Art_2000X2000/index.html>
- 💾 **En local** : copiez le dossier complet (avec les médias) et double-cliquez sur `index.html`.

## 📁 Contenu du dossier

| Dossier | Contenu (premier niveau) |
|---|---|
| racine | HTML : 1 · sous-dossiers (non versionnés) : 2 |
| `image/` | HTML : 1 · sous-dossiers (non versionnés) : 6 |
| `musique/` | HTML : 1 · audio : 7 |

## 🚫 Ce que ce dépôt GitHub contient (et ne contient pas)

- Seuls les **fichiers texte** (HTML, CSS, JS, JSON, Markdown, TXT, scripts) de la racine et des sous-dossiers directs sont versionnés, 10 Mo maximum par fichier.
- **Ne sont pas versionnés** : images, audio, vidéos, polices, curseurs, PDF et ebooks, archives, exécutables, ainsi que tous les sous-dossiers de 2e niveau et plus.
- Un clone du dépôt ne contient donc pas les médias : la consultation complète se fait en ligne ou avec une copie locale du dossier.
<!-- bloc-github:fin -->


Site statique navigable depuis le système de fichiers local (`file://`).
Aucun serveur, aucun framework, aucun accès Internet nécessaire pour consulter les médias.

---

## Structure du site

```
/index.html                                     ← accueil racine
/musique/index.html                             ← lecteur audio (7 pistes)
/image/index.html                               ← hub des galeries d'images
/image/100_Grunges_2000X2000_Maxi/              ← 100 fichiers, 2 pages
    index.html
    page-2.html
/image/100_Grunges_2000X2000_Mini/              ← 100 fichiers, 2 pages
    index.html
    page-2.html
/image/111_Multitude_Maxi/                      ← 111 fichiers, 3 pages
    index.html
    page-2.html
    page-3.html
/image/111_Multitude_Mini/                      ← 111 fichiers, 3 pages
/image/146_Art_Or_Pierre/index.html             ← hub (Maxi + Mini)
/image/146_Art_Or_Pierre/73 Art Or Pierre Maxi/ ← 73 fichiers, 2 pages
/image/146_Art_Or_Pierre/73 Art Or Pierre Mini/ ← 73 fichiers, 2 pages
/image/184_Vintage_Grunge/index.html            ← hub (Maxi + Mini)
/image/184_Vintage_Grunge/Vintage_Grunge_Maxi/  ← 171 fichiers, 4 pages
/image/184_Vintage_Grunge/Vintage_Grunge_Mini/  ← 171 fichiers, 4 pages
/README.md
```

Pagination automatique au-delà de 50 médias par dossier. Chaque page de galerie
est reliée à la précédente, à la suivante et à un index numéroté.

---

## Ouverture locale

1. Double-cliquer sur `index.html` à la racine du dossier.
2. Le navigateur (Chrome, Firefox, Edge récents) ouvre la page d'accueil.
3. Naviguer librement via les vignettes ou la barre d'outils.

Aucun serveur web requis. Toute la navigation est en liens relatifs.

---

## Fonctionnalités disponibles

### Trois menus centrés en haut de chaque page

1. **Menu principal** (vert clair) — 11 entrées vers les sections du site Pascal Delfosse hébergé sur `filedn.eu` : Accueil, Menu Rapide, Aleatoire, Mes Bannieres, Musique Pascal, Menu Sociaux, Mon Arts, Video en ligne, Clips Video, Folie De Pascal, Illution Optique.
2. **Menu réseaux sociaux** (vert olive) — Pinterest, Flickr, Tumblr, X, YouTube.
3. **Barre d'outils** (camouflage) — Musique, Police, Accueil, Mode sombre/clair.

Les trois menus sont intégrés en HTML inline (autonomie hors-ligne) et centrés via CSS `!important` + attributs `style=""` + verrouillage JS runtime avec `MutationObserver`.

### Barre d'outils (présente sur toutes les pages, centrée horizontalement)
| Bouton            | Action                                                             |
|-------------------|--------------------------------------------------------------------|
| **Musique**       | Ouvre le lecteur audio dans une fenêtre indépendante (lecture persistante entre pages). |
| **Police**        | Cycle entre 5 polices (Special Elite calligraphique → Courier → Georgia → Trebuchet → Verdana). Choix sauvegardé. |
| **Accueil**       | Retour à l'index racine.                                           |
| **Mode sombre/clair** | Bascule du thème. Préférence persistée dans `localStorage`.    |

### Galeries média
- Grille adaptative (CSS Grid).
- Nom, taille en Ko/Mo affichés sous chaque vignette.
- Clic sur image → **visionneuse plein écran (lightbox)**.
- **Échap** ferme la visionneuse.
- **Flèches ← →** naviguent entre images.
- Clic en dehors de l'image ferme aussi.

### Lecteur audio
- Lecteurs HTML5 natifs (pas de lecture automatique).
- Lecture continue garantie via fenêtre indépendante (déclenchée par le bouton **Musique**).

### Navigation
- Menu des réseaux sociaux centré en haut (Pinterest, Flickr, Tumblr, X, YouTube).
- Fil d'Ariane sur chaque page interne.
- Pagination explicite (Précédent / numéros / Suivant) sur les galeries volumineuses.

---

## Charte visuelle

- Couleurs : **vert olive**, **kaki**, **noir**, **sable**.
- Motifs : camouflage, grilles tactiques, plaques métalliques en arrière-plan.
- Chaque page possède une mise en page distincte (pas de clone visuel).
- Animations légères (fade-in sur les tuiles et cartes).

---

## Ressources externes

Les pages injectent en `<head>` plusieurs ressources hébergées sur `filedn.eu`
(feuilles de style, scripts, favicons). Toutes utilisent `onerror="this.remove()"` :
**si la ressource échoue (mode hors-ligne, panne, suppression distante),
la page reste pleinement fonctionnelle**, car les styles et scripts essentiels
sont inlinés dans chaque fichier HTML.

URL de référence : <https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/Site_Web/>

---

## Notes techniques

- Encodage : UTF-8 sur tous les fichiers.
- Langue : interface intégralement en français (`<html lang="fr">`).
- Liens : tous relatifs entre pages locales.
- Aucune page orpheline — chaque page est atteignable depuis au moins une autre.
- Aucun lien 404 sur les liens internes.
- Compatible Chrome, Firefox, Edge versions récentes.

---

## Curseurs Windows

Aucun fichier `.cur` ou `.ani` n'est présent dans ce dossier. Si une future
collection de curseurs est ajoutée, une page dédiée sera générée avec :

- Liste des fichiers téléchargeables (clic droit → **Enregistrer sous**).
- Instructions d'installation : **Paramètres Windows → Périphériques → Souris → Options de souris supplémentaires → onglet Pointeurs → Parcourir**.
- Instructions d'utilisation post-installation.

---

## Récapitulatif des pages produites

| Page                                                                 | Fichiers | Pages HTML |
|----------------------------------------------------------------------|----------|------------|
| Accueil racine                                                       | —        | 1          |
| Hub galeries `/image/`                                               | —        | 1          |
| Lecteur musique `/musique/`                                          | 7 mp3    | 1          |
| 100 Grunges Maxi                                                     | 100      | 2          |
| 100 Grunges Mini                                                     | 100      | 2          |
| 111 Multitude Maxi                                                   | 111      | 3          |
| 111 Multitude Mini                                                   | 111      | 3          |
| 146 Art Or & Pierre (hub)                                            | —        | 1          |
| └ 73 Art Or Pierre Maxi                                              | 73       | 2          |
| └ 73 Art Or Pierre Mini                                              | 73       | 2          |
| 184 Vintage Grunge (hub)                                             | —        | 1          |
| └ Vintage Grunge Maxi                                                | 171      | 4          |
| └ Vintage Grunge Mini                                                | 171      | 4          |
| **Total**                                                            | **917**  | **27**     |

---

Auteur : Pascal Delfosse · 2026
