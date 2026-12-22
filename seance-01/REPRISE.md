# Reprise de la séance 1

Point d'étape au 22/12/2026, pour continuer à la maison.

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
| 3 | Habillage Bootstrap | ✅ `liste.html` et `formulaire.html` conformes au cahier des charges |
| 4 | Tests responsive | ⚠️ 6 captures faites ; question du journal et ligne d'étape à remplir |
| 5 | Page détail (`detail.html`) | ❌ À faire (fichier vide) |
| 6 | Défi de niveau 3 (A, B, C ou D) | ❌ À faire |
| — | Auto-évaluation finale, bilan, tag `seance-01` | ❌ À faire |

## 3. Ce qui reste à faire

### Code

- [ ] **Partie 5** : construire `detail.html` d'après la maquette du TP (même `navbar` et même pied de page que les deux autres pages ; lien « Retour à la liste » ; carte de l'équipement avec pastille d'état ; bouton « Emprunter » vers `formulaire.html` ; historique des prêts).
- [ ] **Partie 4 (suite)** : après la partie 5, faire les captures de `detail.html` à 360, 768 et 1280 px dans `journal/seance-01/captures/`.
- [ ] **Partie 6** : choisir et réaliser un défi.
- [ ] `index.html` est encore vide alors que le lien « Accueil » y mène : à décider (page d'accueil simple, ou lien retiré).
- [ ] Petites remarques non appliquées : `<caption>` du tableau remplacée par un `<p>` dans `liste.html` ; `text-muted` à remplacer par `text-body-secondary` ; `placeholder` « Entrez votre nom » dans `formulaire.html`.

### Journal (`journal/seance-01/journal-seance-01.md`)

- [ ] **Section 1** : auto-évaluation de départ (aucune case cochée).
- [ ] **Section 2** : lignes « Partie 3 » à « Partie 6 » du journal des étapes ; réponse à la question de la partie 4.
- [ ] **Section 3, journal IA** :
  - « Apprentissage » des échanges 4, 5, 7, 8 et 9 ;
  - « Réponse rejetée ou modifiée » des échanges 6 et 9 (« aucune » si rien n'a été changé).
- [ ] **Sections 4 à 8** : erreurs et corrections, défi, auto-évaluation finale (sans IA), bilan, liste de contrôle.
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

Le TP demande 0 erreur au validateur. En séance, le site W3C était en panne (erreur 503) ; la validation a été faite en local avec le Nu Html Checker (`vnu.jar`, même moteur que validator.w3.org).

À la maison, au choix :

- **En ligne** : https://validator.w3.org/, onglet « Validate by file upload ».
- **En local** (Java nécessaire) : télécharger `vnu.jar` depuis https://github.com/validator/validator/releases (fichier `vnu.jar` de la dernière version), le ranger **hors du dépôt**, puis depuis `M1-pret-materiel` :

```bash
java -jar /chemin/vers/vnu.jar seance-01/liste.html seance-01/formulaire.html
```

Aucun message affiché = 0 erreur. Ne pas valider les pages encore vides (`index.html`, `detail.html`) : elles donnent des erreurs tant qu'elles sont vides.

## 5. Rappels

- **IA** : 10 minutes d'essai seul avant le premier prompt ; chaque échange noté dans le journal IA (le suivant est l'échange n° 10).
- **Commits** : au moins un par partie, en français.
- **Classes Bootstrap** : chacune doit pouvoir être expliquée.
