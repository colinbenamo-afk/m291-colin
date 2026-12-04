# M291 — Colin
je suis en 2éme année de médiamaticien
## Ce que je veux apprendre
- faire des sites internet animé 
- faire des prompts correct
## Mon projet (idée en une phrase)
**BoardMatch** : un catalogue de matériel de snowboard pour trouver la planche (et les fixations) adaptées à son niveau, au **meilleur rapport qualité/prix**, sans se limiter à une marque.
## Comment me trouver
- GitHub : Colin 

_Repo cloné et ouvert dans VS Code._ 

## Dossier design
- [design/](design/)

## App en vrai (e3-1, semaine 9)
Depuis la semaine 9, `index.html` / `style.css` / `script.js` à la racine sont le **vrai code** de BoardMatch (plus une maquette) : HTML sémantique, variables CSS dans `:root`, responsive mobile-first (grille 1 → 2 → 3 colonnes), filtres par niveau et style fonctionnels en JS.

## Page Profile
Ma page de présentation perso (exercice e1-3) est maintenant dans [profil.html](profil.html) — la racine du repo et la page GitHub Pages affichent désormais l'app BoardMatch.
- https://colinbenamo-afk.github.io/m291-colin/

## Micro-interactions (semaine 13)

Trois mouvements choisis dans `style.css`, documentés comme demandé en semaine 13 (tous désactivés automatiquement si l'utilisateur a activé la réduction d'animation dans son système, via `prefers-reduced-motion: reduce`) :

### 1. Survol d'une carte produit (`.row:hover`, `.row:focus-visible`)
- **Mouvement** : la carte se soulève légèrement (`translateY(-0.25rem)`) et sa bordure change de couleur, en 200ms.
- **Il dit** : « C'est bien cette carte que tu regardes, elle te répond. »

### 2. Clic sur le bouton du formulaire de contact (`.contact button`)
- **Mouvement** : au survol l'opacité baisse à 0,85 ; au clic (`:active`) le bouton descend d'un tout petit cran (`translateY(0.0625rem)`), en 150ms.
- **Il dit** : « Ton clic est bien pris en compte, le bouton réagit physiquement. »

### 3. Focus sur un champ de filtre ou de recherche (`.filter-field`, `.search-field input`)
- **Mouvement** : la bordure passe en couleur pleine dès que le champ reçoit le focus ou le survol, en 150ms.
- **Il dit** : « C'est ce champ-là qui est actif, tu peux taper dedans. »

## Écarts avec la maquette (semaine 14)

| Maquette | Code réel | Pourquoi |
|---|---|---|
| Image statique (PNG), aucune interaction visible | Survol de carte, focus de champ et clic de bouton animés (voir [Micro-interactions](#micro-interactions-semaine-13)) | Une maquette ne peut pas montrer du mouvement ; les micro-interactions n'existent que dans le vrai code. |
| Texte niveau/style en `#8A8A8A` (contraste 3,45:1, sous le seuil AA) | Texte niveau/style en `#595959` (contraste 7:1) | Point faible repéré lors de l'analyse des 3 maquettes ([design/choix.md](design/choix.md)) et corrigé directement dans le code, après la maquette initiale. |

## Journal IA (semaine 14)

### Entrée 1 — Génération de `data.json`
- **Outil et date :** _à compléter_
- **Ce que j'ai demandé (le prompt, copié) :** _à compléter — le prompt exact utilisé pour générer les 30 fiches du catalogue (planches + fixations)_
- **Ce que l'IA a rendu de faux ou d'inutile :** _à compléter_
- **Ce que j'ai corrigé à la main (fichier et commit) :** _à compléter_

### Entrée 2 — _à compléter_
- **Outil et date :**
- **Ce que j'ai demandé (le prompt, copié) :**
- **Ce que l'IA a rendu de faux ou d'inutile :**
- **Ce que j'ai corrigé à la main (fichier et commit) :**

### Entrée 3 — _à compléter_
- **Outil et date :**
- **Ce que j'ai demandé (le prompt, copié) :**
- **Ce que l'IA a rendu de faux ou d'inutile :**
- **Ce que j'ai corrigé à la main (fichier et commit) :**

## État du projet (semaine 14)

### Recevabilité (vérifiée en ligne, GitHub Pages)

| Condition | Résultat |
|---|---|
| Le site s'ouvre (navigation privée) | ✅ Vérifié — chargement propre, les 20 planches s'affichent |
| `data.json` chargé par `fetch`, HTTP 200 | ✅ Vérifié dans l'onglet réseau — `data.json` → `200` |
| Aucune librairie interdite (Bootstrap, React, Sass) | ✅ Vérifié — aucune trace dans tout le dépôt |

**Recevable : oui**, les 3 conditions sont tenues.

### Avancement, ligne par ligne

| Ligne du cahier des charges | État | Ce qui manque | Semaine prévue |
|---|---|---|---|
| Conforme à la maquette, écarts expliqués dans le README | Fait | — | — |
| `data.json` personnel, ≥ 30 fiches, chargé par `fetch` | Fait | — | — |
| Une recherche ou un filtre | Fait | — | — |
| Formulaire validé, erreurs dans `#erreurs`, pas d'`alert` | À moitié | Le formulaire fonctionne mais utilise la validation native du navigateur (`required`), pas une zone `#erreurs` dédiée | 15 |
| Au moins 3 micro-interactions | Fait | — | — |
| Responsive | Fait | — | — |
| Des icônes SVG | À faire | Pas encore d'icône `.svg` dans le projet | 14 |
| Un site GitHub Pages qui s'ouvre | Fait | — | — |
| Des commits réguliers et parlants | À faire | Les changements de cette semaine (état des lieux, README, icônes) ne sont pas encore commités | 14 |
| Un README avec un journal IA | À moitié | Structure ajoutée, 3 entrées à compléter avec de vrais prompts | 14 |

## Sources des icônes (semaine 14)

Deux icônes `.svg`, dessinées par moi-même (traits simples, pas de bibliothèque externe, donc pas de licence à citer) :

| Icône | Fichier | Emplacement | `alt` |
|---|---|---|---|
| Loupe | `icones/loupe.svg` | À côté du champ de recherche | `alt=""` — décorative, le label "Rechercher une planche" dit déjà ce que fait le champ |
| Flèche d'envoi | `icones/envoyer.svg` | Dans le bouton "Envoyer" du formulaire de contact | `alt=""` — décorative, le mot "Envoyer" dit déjà l'action |
