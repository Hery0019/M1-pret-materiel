# Journal de la séance 1 : HTML, CSS et Bootstrap

| | |
|---|---|
| **Numéro ETU** | ETU2512 |
| **Nom et prénom** | RAKOTONARIVO Herinirina Olivier |
| **Date** | 22/12/2026 |
| **Durée réelle** | |
| **Dépôt public** | https://github.com/Hery0019/M1-pret-materiel |
| **Chemin de ce journal** | `journal/seance-01/journal-seance-01.md` |
| **Dernier commit** | |

---

## 1. Avant de commencer (3 min)

Auto-évaluation de départ : cochez le niveau perçu, de 1 (jamais fait) à 4 (je pourrais l'enseigner).

| Compétence | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| Structure d'une page HTML | ☐ | ☐ | ☑ | ☐ |
| Formulaire HTML | ☐ | ☐ | ☐ | ☑ |
| CSS (sélecteurs, boîte, priorité) | ☐ | ☑ | ☐ | ☐ |
| Grille Bootstrap | ☐ | ☑ | ☐ | ☐ |
| Tests responsive | ☐ | ☐ | ☑ | ☐ |

---

## 2. Journal des étapes

Une ligne par étape, remplie pendant le travail.

| Heure | Partie | Actions réalisées | Difficulté rencontrée | Solution trouvée |
|---|---|---|---|---|
| 01:40 | 1 | `liste.html` écrite à la main : squelette complété, 4 équipements (dont un « Prêté » et un « En panne »), ajout d'une légende (`caption`), de `scope="col"` et d'un `tfoot` | Attribut `border="1"` obsolète en HTML5 ; validateur W3C en ligne indisponible (503) | `border` retiré ; page validée avec le Nu Html Checker (vnu.jar) en local : 0 erreur |
| 13:24 | 2 | `formulaire.html` construite en 4 étapes avec l'IA, chaque étape relue et validée (voir journal IA, échange 6) : même squelette que `liste.html`, champs nom, e-mail, équipement, dates, remarques et bouton d'envoi ; tests de la validation native dans le navigateur | Aucune | Tests réussis ; validation vnu.jar : 0 erreur |
| 14:56 | 3 | `liste.html` puis `formulaire.html` habillées avec Bootstrap (30 min) : `navbar`, carte (`card`), tableau rayé, pastilles d'état, champs `form-control` et `form-select` ; relecture par l'IA puis corrections (voir journal IA, échanges 7 et 8) | Je ne me souvenais plus des classes Bootstrap à écrire | Recherche dans la documentation Bootstrap sur internet ; validation vnu.jar : 0 erreur |
| 15:50 | 4 | Captures de `liste.html` et `formulaire.html` à 360, 768 et 1280 px (10 min), puis le 23/12 captures de `detail.html` ; observation du repli du menu et du défilement du tableau | Aucune | 9 captures rangées dans `journal/seance-01/captures/` |
| 08:47 (23/12) | 5 | `detail.html` construite d'après la maquette, relue puis corrigée par l'IA à ma demande (voir journal IA, échange 10) : même `navbar` et même pied de page, lien « Retour à la liste », carte avec pastille, bouton « Emprunter », historique des prêts | J'avais copié une ancienne version de la page : ancien en-tête et pied de page, historique absent | Corrections appliquées ; validation vnu.jar des trois pages : 0 erreur |
| | 6 | | | |

### Questions posées par le TP

**Partie 1 : à quoi sert `meta viewport` ? Pourquoi séparer `thead` et `tbody` ?**

> Réponse : La balise `<meta name="viewport">` sert à adapter l'affichage d'une page web à la taille de l'écran (ordinateur, tablette, smartphone). On sépare `<thead>` et `<tbody>` pour distinguer l'en-tête du tableau de son contenu.

**Partie 2 : quelle différence entre `id` et `name` ? Laquelle servira à PHP ?**

> Réponse :
> - `id` : identifie un élément de manière unique dans une page HTML. Utilisé notamment par CSS et JavaScript.
> - `name` : définit le nom du champ envoyé au serveur lors de la soumission d'un formulaire, utilisé dans PHP.

**Partie 4 : à quelle largeur la navigation se replie-t-elle ? Quelle classe commande ce seuil ?**

> Réponse : La navigation se replie selon la valeur indiquée dans l'attribut `class` : `navbar-expand-lg`, qui signifie « expand large ». Ce seuil correspond au point de rupture `lg` de Bootstrap : 992 px. En dessous, les liens sont repliés derrière le bouton « ☰ ».

---

## 3. Journal IA

Un bloc par échange. Si aucune IA n'est utilisée, écrivez « aucun usage » et passez à la section suivante.

### Échange n° 1

- **Partie / niveau** : partie 1, niveau 1
- **Essai seul avant le prompt** (durée, résultat) : aucun, explication demandée avant de commencer
- **Prompt envoyé** : « Explique-moi la partie 1 » (Claude)
- **Réponse retenue** (résumé) : rôle de `lang`, `charset` et `meta viewport` ; les 4 balises sémantiques (en-tête, navigation, contenu principal, pied de page) ; différence entre `thead` (titres, `th`) et `tbody` (données, `td`). L'IA a donné des pistes, pas les réponses des trous.
- **Réponse rejetée ou modifiée**, avec la raison : aucune
- **Vérification effectuée** (documentation, test dans le navigateur, validateur) : relecture du TP
- **Apprentissage** (une phrase, avec vos mots) : Les balises sémantiques (`header`, `nav`, `main`, `footer`) donnent un sens à chaque zone de la page, contrairement à `div`. *(Formulation proposée par l'IA, choisie par moi.)*

### Échange n° 2

- **Partie / niveau** : partie 1, niveau 1
- **Essai seul avant le prompt** : aucun
- **Prompt envoyé** : « Vas-y pour la partie 1 » (Claude)
- **Réponse retenue** : aucune
- **Réponse rejetée ou modifiée** : rejetée en entier. L'IA avait écrit `liste.html` complète, ce que le niveau 1 interdit. J'ai fait annuler le commit, vider le fichier, puis j'ai écrit la page moi-même.
- **Vérification effectuée** : fichier vide et journal revenu au modèle après l'annulation
- **Apprentissage** : Écrire la page à la main m'a obligé à réfléchir au rôle de chaque balise, ce qu'une copie ne fait pas. *(Formulation proposée par l'IA, choisie par moi.)*

### Échange n° 3

- **Partie / niveau** : partie 1, niveau 1
- **Essai seul avant le prompt** : 20 min. Page `liste.html` écrite à la main, avec en plus une légende (`caption`), `scope="col"` sur les en-têtes et un `tfoot` pour le total.
- **Prompt envoyé** : « J'ai fini liste.html, vérifie mon code » (Claude)
- **Réponse retenue** : structure correcte, balises bien fermées, encodage UTF-8, affichage correct dans le navigateur. Point à corriger : l'attribut `border="1"` sur `<table>` est obsolète en HTML5 et devrait être signalé par le validateur W3C ; la bordure se fait en CSS (ou avec Bootstrap en partie 3).
- **Réponse rejetée ou modifiée** : Aucune : j'ai retiré `border="1"` comme conseillé. *(Formulation proposée par l'IA, choisie par moi.)*
- **Vérification effectuée** : affichage dans le navigateur ; site du validateur W3C indisponible (erreur 503), page validée ensuite avec le Nu Html Checker (vnu.jar) en local : 0 erreur
- **Apprentissage** : Une page peut s'afficher correctement et être quand même non conforme : le validateur le révèle, pas le navigateur. *(Formulation proposée par l'IA, choisie par moi.)*

### Échange n° 4

- **Partie / niveau** : partie 1, niveau 1
- **Essai seul avant le prompt** : site validator.w3.org essayé, indisponible (erreur 503)
- **Prompt envoyé** : « Puisque validator.w3.org ne marche pas, que proposes-tu ? » (Claude)
- **Réponse retenue** : utiliser le Nu Html Checker (`vnu.jar`), le même moteur que validator.w3.org, en local avec Java. Fichier téléchargé depuis la page officielle du projet sur GitHub, empreinte SHA-1 vérifiée, rangé hors du dépôt.
- **Réponse rejetée ou modifiée** : première commande lancée depuis le mauvais dossier (`no matches found`) ; relancée depuis `M1-pret-materiel` sur `seance-01/liste.html` seulement, les autres pages étant encore vides.
- **Vérification effectuée** : `java -jar vnu.jar seance-01/liste.html` lancé moi-même dans le terminal : aucun message, donc 0 erreur.
- **Apprentissage** : Le validateur en ligne n'est pas le seul moyen : le même moteur peut tourner sur mon ordinateur. *(Formulation proposée par l'IA, choisie par moi.)*

### Échange n° 5

- **Partie / niveau** : partie 1, remplissage du journal
- **Essai seul avant le prompt** : réponses aux deux questions du TP écrites moi-même
- **Prompt envoyé** : « Pose-moi les questions », puis « Propose-moi » pour les champs « Apprentissage » (Claude)
- **Réponse retenue** : deux formulations proposées par champ ; choisies : 1a, 2b, 3a, 3a. Durée de l'essai seul (20 min) et heure de début (01:40) données par moi.
- **Réponse rejetée ou modifiée** : précisions proposées par l'IA sur mes réponses aux questions (`meta viewport`, `thead`/`tbody`) non retenues : j'ai gardé mes réponses telles quelles.
- **Vérification effectuée** : relecture des phrases choisies, conformes à ce que j'ai fait
- **Apprentissage** : Noter chaque échange avec l'IA m'oblige à distinguer ce que j'ai fait de ce qu'elle a fait. *(Formulation proposée par l'IA, choisie par moi.)*

### Échange n° 6

- **Partie / niveau** : partie 2, niveau 1
- **Essai seul avant le prompt** : aucun
- **Prompt envoyé** : « Tu vas me faire la suite mais petit à petit » (Claude), puis « Oui, étape 2 », « Oui, étape 3 »…
- **Réponse retenue** : `formulaire.html` écrite par l'IA en 4 étapes expliquées (squelette ; champs nom et e-mail ; liste des équipements et dates ; remarques et bouton). Chaque étape a été relue et validée par moi avant de passer à la suivante.
- **Réponse rejetée ou modifiée** : aucune
- **Vérification effectuée** : relecture du code à chaque étape ; tests faits par moi dans le navigateur (envoi avec champs vides, e-mail sans `@`, clic sur les `label`, envoi complet) : tout fonctionne ; validation vnu.jar : 0 erreur
- **Apprentissage** : J'ai pu me ressouvenir des formes de base des formulaires, que j'avais un peu oubliées, parce que ça fait longtemps que je n'ai pas fait moi-même de formulaire.

### Échange n° 7

- **Partie / niveau** : partie 3, niveau 2
- **Essai seul avant le prompt** : `liste.html` habillée moi-même avec Bootstrap à partir de la documentation : en-tête bleu, tableau dans une carte (`card`), lignes rayées et survol, pastilles de couleur pour l'état, `table-responsive`, pied de page sombre.
- **Prompt envoyé** : « J'ai fini liste.html, vérifie mon code », puis « Applique-les » (Claude)
- **Réponse retenue** : relecture point par point du cahier des charges, puis 4 corrections appliquées par l'IA à ma demande : vraie barre `navbar` responsive (marque, bouton de repli, lien actif avec `aria-current="page"`) ; bouton « Voir » en `btn-outline-primary` ; ajout du lien vers `css/style.css` après Bootstrap ; pied de page discret (`text-body-secondary`, `border-top`).
- **Réponse rejetée ou modifiée** : petites remarques non appliquées pour l'instant (`caption` remplacée par un `<p>`, `text-muted` à remplacer par `text-body-secondary`).
- **Vérification effectuée** : validation vnu.jar : 0 erreur ; test dans le navigateur : menu replié sous 992 px, ouverture par le bouton « ☰ », lien « Équipements » mis en évidence.
- **Apprentissage** : Une vraie `navbar` Bootstrap se replie toute seule sur petit écran, contrairement à une simple liste de liens. *(Formulation proposée par l'IA, choisie par moi.)*

### Échange n° 8

- **Partie / niveau** : partie 3, niveau 2
- **Essai seul avant le prompt** : `formulaire.html` habillée moi-même avec Bootstrap : carte centrée (`row justify-content-center`, `col-md-8 col-lg-7`), `form-label`, `form-control` et `form-select` sur tous les champs, dates côte à côte avec `col-md-6`, bouton plein `btn-primary` dans `d-grid`.
- **Prompt envoyé** : « J'ai fini formulaire.html, vérifie mon code », puis « Applique-les » (Claude)
- **Réponse retenue** : formulaire conforme au cahier des charges (points 5 et 6) ; corrections appliquées par l'IA à ma demande : même barre `navbar` que `liste.html` avec « Nouveau prêt » en lien actif, ajout du lien vers `css/style.css`, pied de page discret identique à `liste.html`, ligne vide avant `<!DOCTYPE html>` retirée.
- **Réponse rejetée ou modifiée** : remarque sur le `placeholder` « Entrez votre nom » non appliquée pour l'instant.
- **Vérification effectuée** : validation vnu.jar des deux pages : 0 erreur ; navigation identique sur `liste.html` et `formulaire.html` (seul le lien actif change). Rendu Bootstrap à vérifier dans mon navigateur (bloqué dans l'aperçu de l'IA).
- **Apprentissage** : Les pages d'un même site doivent partager la même navigation : seul le lien actif change. *(Formulation proposée par l'IA, choisie par moi.)*

### Échange n° 9

- **Partie / niveau** : partie 4, niveau 2
- **Essai seul avant le prompt** : aucun
- **Prompt envoyé** : « Fais les captures pour moi » (Claude)
- **Réponse retenue** : 6 captures faites par l'IA avec Chrome en mode sans fenêtre (`liste` et `formulaire` à 360, 768 et 1280 px), rangées dans `journal/seance-01/captures/`. Observations : à 360 px, menu replié et tableau qui défile horizontalement dans sa carte grâce à `table-responsive` (pas de débordement de la page) ; à 768 px, menu encore replié mais dates déjà côte à côte ; à 1280 px, liens visibles et lien actif mis en évidence.
- **Réponse rejetée ou modifiée** : aucune
- **Vérification effectuée** : captures relues par l'IA ; champs de date affichés `mm/dd/yyyy` car le Chrome des captures est en anglais (en français : `jj/mm/aaaa`).
- **Apprentissage** : `table-responsive` fait défiler le tableau dans sa carte au lieu de faire déborder toute la page. *(Formulation proposée par l'IA, choisie par moi.)*

### Échange n° 10

- **Partie / niveau** : partie 5, niveau 2
- **Essai seul avant le prompt** : 30 min. Première version de `detail.html` écrite seul : carte centrée, titre et pastille alignés avec `d-flex`, tableau des caractéristiques, boutons « Retour à la liste » et « Effectuer un prêt ».
- **Prompt envoyé** : « Explique-moi la partie 5 », puis « J'ai fini detail.html, vérifie mon code », puis « Corrige STP » (Claude)
- **Réponse retenue** : relecture en 10 points classés par importance, puis corrections appliquées par l'IA à ma demande : même `navbar` et même pied de page que les deux autres pages, lien vers `css/style.css`, lien « ← Retour à la liste » au-dessus de la carte, titre « VP-001 · Vidéoprojecteur » avec la salle en ligne discrète, doublons retirés du tableau et `scope="row"` ajouté, largeur des intitulés déplacée dans `style.css`, bouton « Emprunter », section « Historique des prêts » (`list-group`, balises `time`), ligne vide avant `<!DOCTYPE html>` retirée.
- **Réponse rejetée ou modifiée** : date d'acquisition gardée (15/03/2025) au lieu de « 2023 » de la maquette.
- **Vérification effectuée** : validation vnu.jar des trois pages : 0 erreur ; rendu contrôlé à 360 et 1280 px.
- **Apprentissage** : Copier une ancienne page fait reprendre aussi ses anciens défauts : il faut repartir de la version à jour. *(Formulation proposée par l'IA, choisie par moi.)*

### Échange n° 11

- **Partie / niveau** : parties 4 et 5, niveau 2
- **Essai seul avant le prompt** : aucun
- **Prompt envoyé** : « Vas-y, essaie avec le validator local », puis « Oui, télécharge », puis « Oui, fais-les » (Claude)
- **Réponse retenue** : `vnu.jar` absent de mon ordinateur, retéléchargé depuis la page officielle du projet sur GitHub, empreinte SHA-1 vérifiée, rangé hors du dépôt (`m1/outils/`) ; validation des trois pages : 0 erreur. Captures de `detail.html` à 360, 768 et 1280 px faites par l'IA avec Chrome sans fenêtre.
- **Réponse rejetée ou modifiée** : aucune
- **Vérification effectuée** : empreinte SHA-1 identique à celle publiée ; captures relues : menu replié à 360 et 768 px, carte plus étroite à 1280 px.
- **Apprentissage** : Vérifier l'empreinte SHA-1 d'un fichier téléchargé garantit qu'il n'a pas été modifié. *(Formulation proposée par l'IA, choisie par moi.)*

### Échange n° 12

- **Partie / niveau** : remplissage du journal
- **Essai seul avant le prompt** : réponses données par moi (niveaux de départ, durées, difficultés, réponse à la question de la partie 4)
- **Prompt envoyé** : « Pose-moi les questions pour le journal », puis « Propose-moi » pour les champs « Apprentissage » (Claude)
- **Réponse retenue** : mes réponses mises en forme par l'IA. Réponse de la partie 4 complétée par moi (992 px) après que l'IA a signalé qu'il manquait la largeur.
- **Réponse rejetée ou modifiée** : aucune
- **Vérification effectuée** : relecture du journal
- **Apprentissage** : Répondre seul aux questions avant de demander de l'aide m'a montré ce qui me manquait encore, comme les 992 px. *(Formulation proposée par l'IA, choisie par moi.)*

*(Dupliquez le bloc autant de fois que nécessaire.)*

---

## 4. Erreurs et corrections

| Symptôme ou message | Cause trouvée | Correction | Comment l'éviter |
|---|---|---|---|
| | | | |

---

## 5. Défi de niveau 3 (si réalisé)

- **Défi choisi** (A, B, C ou D) :
- **Démarche suivie** :
- **Résultat** (captures dans `journal/seance-01/captures/`) :
- **Limites constatées** :

Pour le défi C (Tailwind), complétez la comparaison :

| Critère | Bootstrap | Tailwind |
|---|---|---|
| Nombre de classes sur la page liste | | |
| Lisibilité du HTML | | |
| Rapidité pour obtenir un premier résultat | | |
| Liberté de personnalisation | | |

---

## 6. Auto-évaluation finale (sans IA, de mémoire)

**1. Quatre balises sémantiques de structure et leur rôle**

> 

**2. Pourquoi associer `label` et champ avec `for` et `id` ?**

> 

**3. Effet de `col-md-6` à 500 px, puis à 900 px**

> 

**4. Différence entre `container` et `container-fluid`**

> 

**5. Priorité entre `style.css` et Bootstrap pour une même propriété**

> 

**6. Intérêt et coût d'un framework CSS**

> 

---

## 7. Bilan

- **Une notion maintenant claire** :
- **Une notion encore floue** :
- **Une ligne de code que je ne saurais pas expliquer** (fichier, ligne) :
- **Part du travail assistée par l'IA** (estimation en %) :
- **Question à poser en début de séance 2** :

### Niveau perçu après la séance

| Compétence | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| Structure d'une page HTML | ☐ | ☐ | ☐ | ☐ |
| Formulaire HTML | ☐ | ☐ | ☐ | ☐ |
| CSS (sélecteurs, boîte, priorité) | ☐ | ☐ | ☐ | ☐ |
| Grille Bootstrap | ☐ | ☐ | ☐ | ☐ |
| Tests responsive | ☐ | ☐ | ☐ | ☐ |

---

## 8. Liste de contrôle avant rendu

- [ ] Pages validées sans erreur
- [ ] Numéro ETU renseigné en tête de journal
- [ ] Journal placé dans `journal/seance-01/` du dépôt public
- [ ] Captures à 360, 768 et 1280 px dans `journal/seance-01/captures/`
- [ ] Sources placées dans `seance-01/`, commits poussés
- [ ] Tag `seance-01` créé et poussé
