# Reprise de la séance 1

Point d'étape au 23/12/2026, pour continuer à la maison.

## 1. Récupérer le travail

Premier poste (dépôt pas encore cloné) :

```bash
git clone https://github.com/Hery0019/M1-pret-materiel.git
cd M1-pret-materiel
git switch seance-01
```

Dépôt déjà cloné :

```bash
cd M1-pret-materiel
git switch seance-01
git pull
```

Tout le travail de la séance 1 est sur la branche **`seance-01`** (pas sur `main`).

## 2. Où en est-on

| Partie | Sujet | État |
|---|---|---|
| 1 | Page liste (`liste.html`) | ✅ Faite, validée (0 erreur) |
| 2 | Formulaire (`formulaire.html`) | ✅ Fait, testé, validé (0 erreur) |
| 3 | Habillage Bootstrap | ✅ Les trois pages partagent la même `navbar` et le même pied de page |
| 4 | Tests responsive | ✅ 9 captures (3 pages × 360, 768, 1280 px) ; question du journal répondue |
| 5 | Page détail (`detail.html`) | ✅ Faite, corrigée, validée (0 erreur) |
| 6 | Défi de niveau 3 (A, B, C ou D) | ❌ À faire |
| — | Auto-évaluation finale, bilan, tag `seance-01` | ❌ À faire |

Journal : sections 1, 2 (parties 1 à 5) et 3 (journal IA, échanges 1 à 12) remplies.

## 3. Ce qui reste à faire

### Code

- [ ] **Partie 6** : choisir et réaliser un défi.
- [ ] `index.html` est encore vide alors que le lien « Accueil » y mène : à décider (page d'accueil simple, ou lien retiré).
- [ ] Petites remarques non appliquées : `<caption>` du tableau remplacée par un `<p>` dans `liste.html` ; `text-muted` à remplacer par `text-body-secondary` ; `placeholder` « Entrez votre nom » dans `formulaire.html`.

### Journal (`journal/seance-01/journal-seance-01.md`)

- [ ] **Section 2** : ligne « Partie 6 » ; durée de la partie 5 si connue.
- [ ] **Section 4** : erreurs et corrections (pistes : attribut `border` obsolète, validateur en ligne en panne, commande lancée depuis le mauvais dossier, ancienne version de `detail.html` copiée).
- [ ] **Sections 5 à 8** : défi, auto-évaluation finale (sans IA), bilan, liste de contrôle.
- [ ] **En-tête** : « Durée réelle » et « Dernier commit » (juste avant le rendu).

### Rendu

- [ ] Commits poussés sur GitHub.
- [ ] Tag annoté `seance-01` créé et poussé :

```bash
git tag -a seance-01 -m "Rendu séance 1"
git push origin seance-01
```

- [ ] Avant la séance 2 : installer PHP (`preparation-seance-02-installer-php.md`) et déposer `journal/seance-01/preparation-php.md`.

## 4. Valider les pages HTML

Le TP demande 0 erreur au validateur. La validation se fait en local avec le Nu Html Checker (`vnu.jar`, même moteur que validator.w3.org), rangé **hors du dépôt** dans `m1/outils/vnu.jar`. Depuis `M1-pret-materiel` :

```bash
java -jar ../outils/vnu.jar seance-01/liste.html seance-01/formulaire.html seance-01/detail.html
```

Aucun message affiché = 0 erreur. Ne pas valider `index.html` tant qu'il est vide.

Sur un autre poste : https://validator.w3.org/ (onglet « Validate by file upload »), ou télécharger `vnu.jar` depuis https://github.com/validator/validator/releases et vérifier son empreinte SHA-1 avec `vnu.jar.sha1`.

## 5. Rappels

- **IA** : 10 minutes d'essai seul avant le premier prompt ; chaque échange noté dans le journal IA (le suivant est l'échange n° 13).
- **Commits** : au moins un par partie, en français.
- **Classes Bootstrap** : chacune doit pouvoir être expliquée.
