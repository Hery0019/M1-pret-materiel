# Reprise de la séance 1

Point d'étape au 23/12/2026 : **séance 1 rendue** (tag `seance-01` poussé sur GitHub).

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
| 3 | Habillage Bootstrap | ✅ Les quatre pages partagent la même `navbar` et le même pied de page |
| 4 | Tests responsive | ✅ 9 captures aux couleurs ITU (3 pages × 360, 768, 1280 px) ; question du journal répondue |
| 5 | Page détail (`detail.html`) | ✅ Faite, corrigée, validée (0 erreur) |
| 6 | Défi de niveau 3 | ✅ Défi B, charte ITU (`css/style.css`) |
| — | Page d'accueil (`index.html`) | ✅ Faite, validée (0 erreur) |
| — | Journal (sections 1 à 8, en-tête) | ✅ Complet ; journal IA : échanges 1 à 14 |
| — | Rendu | ✅ Commits poussés, tag annoté `seance-01` poussé (commit `9721e6f`) |

## 3. Ce qui reste à faire

- [ ] **Avant la séance 2** : installer PHP (`preparation-seance-02-installer-php.md`) et déposer `journal/seance-01/preparation-php.md`.
- [ ] Facultatif, après le rendu : dans la section 6 du journal (réponse 1), entourer `<header>`, `<nav>`, `<main>` et `<footer>` d'accents graves, sinon GitHub les affiche comme de vraies balises, donc invisibles.
- [ ] Facultatif : petites remarques non appliquées dans `liste.html` (`<caption>` remplacée par un `<p>`, `text-muted` à remplacer par `text-body-secondary`) et `formulaire.html` (`placeholder` « Entrez votre nom »).

### Attention : pousser un tag qui porte le même nom qu'une branche

La branche et le tag s'appellent tous deux `seance-01` : `git push origin seance-01` échoue (`matches more than one`). Il faut préciser le nom complet :

```bash
git push origin refs/heads/seance-01   # la branche
git push origin refs/tags/seance-01    # le tag
```

Même chose pour `seance-02` si la branche porte le même nom que le tag.

## 4. Valider les pages HTML

Le TP demande 0 erreur au validateur. La validation se fait en local avec le Nu Html Checker (`vnu.jar`, même moteur que validator.w3.org), rangé **hors du dépôt** dans `m1/outils/vnu.jar`. Depuis `M1-pret-materiel` :

```bash
java -jar ../outils/vnu.jar seance-01/*.html
```

Aucun message affiché = 0 erreur.

Sur un autre poste : https://validator.w3.org/ (onglet « Validate by file upload »), ou télécharger `vnu.jar` depuis https://github.com/validator/validator/releases et vérifier son empreinte SHA-1 avec `vnu.jar.sha1`.

## 5. Rappels

- **IA** : 10 minutes d'essai seul avant le premier prompt ; chaque échange noté dans le journal IA (le suivant est l'échange n° 15).
- **Commits** : au moins un par partie, en français.
- **Classes Bootstrap** : chacune doit pouvoir être expliquée.
