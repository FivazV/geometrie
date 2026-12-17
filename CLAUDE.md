# L'application « Maths » — le laboratoire de classe

Petite application installable (un grand F sur l'écran du téléphone), ouverte par QR code, sans compte. L'enseignant y
dépose des animations pour ses élèves et regarde comment ils s'en servent. C'est un **laboratoire** : on essaie vite,
on garde ce qui marche.

- En ligne : https://fivazv.github.io/geometrie/ (GitHub Pages, dépôt public `FivazV/geometrie`, dossier `docs/`).
- Ce projet est **à part de Déclic** : autre dépôt, autre fenêtre. Ce qu'on y apprend d'utile pour Déclic (l'accès par
  QR code, les réflexes des élèves) se note dans le projet Déclic, à la demande — pas l'inverse.

## Règles

- Tout en **français**, y compris les phrases entre deux actions. L'enseignant n'est pas développeur : expliquer simplement.
- Le dépôt est **public** : aucun nom d'élève, aucune production d'élève, aucune donnée de classe, aucun secret.
- Les animations sont les fichiers de l'enseignant : **jamais modifiées à la source**. Le script en fait une copie adaptée.
- Le nom d'un fichier publié (`fichier`) ne change plus une fois en ligne : des téléphones l'ont en mémoire.
- Aucun appel vers l'extérieur depuis le téléphone des élèves (les polices sont copiées dans le site).

## Ajouter une animation

1. Une ligne dans la liste `animations` de sa rubrique, dans `construire.mjs` (une rubrique peut avoir son propre
   `dossier` si ses fichiers ne sont pas dans celui de la tuile). Changer `VERSION`.
2. Construire : `npm run construire` (la toute première fois sur un ordinateur : `npm install`, qui installe les deux
   outils, l'un pour les images, l'autre pour la vérification — depuis le 12.12, ils ne viennent plus du projet Déclic).
3. Vérifier dans Chrome, à la largeur d'un téléphone, avec et sans connexion : `npm run verifier` (il utilise le Chrome
   installé sur l'ordinateur), puis regarder une ou deux images dans `captures/`.
4. `git add` des chemins précis, commit, `git pull --rebase`, push. Une à deux minutes plus tard, vérifier que la page
   répond en ligne. Les élèves n'ont rien à mettre à jour : la nouvelle version arrive à l'ouverture suivante.

Les sources lues sont recopiées dans `sources/` : la construction marche même quand le disque externe est débranché.

## Travailler à deux (depuis le 12.12.2026)

Un collègue de l'enseignant a accès au dépôt (invité comme collaborateur sur GitHub), avec sa propre fenêtre VS Code et
son propre Claude. Il n'a PAS le disque E: : chez lui, la construction prend les copies de `sources/`.
- Avant de commencer : `git pull` (récupérer le travail de l'autre). Pour publier : `git pull --rebase` puis push.
- Une animation créée ou retouchée par le collègue doit aussi arriver dans `E:/Ecole/Maths_F/` chez l'enseignant,
  AVANT sa prochaine construction : sinon la version de E: écrase celle du collègue. (Question ouverte au 12.12 : passer
  les animations dans un dossier partagé entre eux deux, par exemple OneDrive, à la place de E:.)
- Les règles ci-dessus valent pour les deux : rien sur les élèves dans le dépôt public, noms de fichiers publiés fixes,
  nouvelles animations validées par l'enseignant avant publication.

## État au 30.11.2026

Deux tuiles. ESPACE (bleue), treize animations : quatre constructions au compas, deux explications sur les angles
(triangles, quadrilatères), sept corrections de remédiation. Laissés de côté : « Calculs d'angles ES94 » et l'évaluation
(trop lourde). Chaque tuile a sa `couleur` (liste `COULEURS` dans `construire.mjs`).

GRANDEURS ET MESURES (verte, `grandeurs.html`) : pas de liste, mais trois SOUS-TUILES (`sousTuiles` dans
`construire.mjs`, demande de l'enseignant du 30.11), chacune avec sa page d'animations. Toutes écrites par Claude,
validées par l'enseignant, enregistrées dans `E:/Ecole/Maths_F/` (`GM_*.html`) : c'est là qu'on les retouche.
- « Notions initiales » (`grandeurs-notions.html`) : « Périmètre et aire : les notions initiales » (27.11), d'après
  le document de l'enseignant `GM_Notions_Initiales.docx`. Ces notions peuvent encore changer.
  Et « Questions à se poser lors d’un calcul de périmètre ou d’aire » (`GM_Questions_A_Se_Poser.html`, 17.12) : les six
  questions de l’enseignant (« converti », pas « transformé ») ; à GAUCHE l’exercice (triangle, b = 60 cm, h = 3 dm), à
  DROITE les questions qui apparaissent et restent, chacune à mi-hauteur de son calcul, aussi sur le téléphone.
- « Aire et périmètre » (`grandeurs-aires.html`, 27–29.11) : carré, rectangle, triangle, parallélogramme, trapèze
  (base moyenne), losange, cerf-volant, fer de lance. Même modèle que le triangle : périmètre ; aire par « distance
  horizontale × distance verticale » (rangées de dh empilées sur dv, morceaux qu'on tourne ou glisse) ; les bons
  noms ; les 5 éléments du calcul ; un récapitulatif visuel. dh en bleu, dv en vert, morceaux déplacés en orange.
  L'enseignant veut les divisions en **vraie fraction** (barre horizontale), jamais « / 2 ».
- « Changement d'unité » (`grandeurs-unites.html`, 30.11) : « Changer d'unité de longueur », la méthode de
  l'enseignant en 5 étapes, toujours dans cet ordre : 1 unité de départ, 2 unité d'arrivée, 3 la valeur, 4 la virgule
  dans l'unité d'arrivée, 5 les zéros (tableau km … mm, pastilles bleu/vert/violet/rouge/orange).
  Et « Changer d'unité d'aire » (`GM_Changer_Unites_Aires.html`, 10.12) : mêmes 5 étapes, DEUX chiffres par unité, la
  virgule saute de 2 rangs par unité, avec « × 100 » vers la droite et « : 100 » vers la gauche (l'enseignant écrit la
  division « : »). Et « Changer d'unité d'aire : à toi ! » (`GM_Changer_Unites_Aires_Essai.html`, 10.12) : l'élève choisit le nombre
  et les unités, peut écrire sa réponse, puis regarde les 5 étapes avec ses valeurs. Recopiée sur E: le 11.12.

- « S’entraîner » (`grandeurs-entrainement.html`, 07.12) : « S’entraîner : aires et périmètres », une feuille écrite par
  Claude d’après GM26, 28, 29, 30, 31 (`GM_Entrainement_Aires.html` + `.pdf` A4 sur E:, générés par un script du
  scratchpad). Toutes les mesures sont DONNÉES (l’enseignant ne veut pas faire mesurer). Ses 5 corrections animées
  (`GM_Entrainement_Correction_1…5.html`, chaque calcul en 5 éléments) sont en ligne depuis le 10.12, sous la feuille :
  la feuille d’abord, les corrections quelques jours plus tard, pour que les élèves cherchent seuls.

CALCUL LITTÉRAL (orange, `calcul-litteral.html`, 12.12) : « Réduire un polynôme » (`CL_Reduire_Polynomes.html`),
écrite par Claude, validée par l'enseignant : 5 étapes (les termes, les semblables, regrouper, calculer, le résultat),
une couleur par famille (x² violet, x bleu, nombres vert). Le terme réduit garde son signe opératoire (« + 6 », « − 4x »).
Écrite sur l'ordinateur du collègue (sans E:), recopiée sur E: le 12.12.

Corrections des exercices du fichier élève 9e (GM3, GM4, GM6, GM7, GM13 : `E:/Ecole/Maths_F/GM_Correction_*.html`,
30.11) : validées, mais **hors de l'application**, à la demande de l'enseignant (il ne veut pas les réponses en ligne).
GM3 et GM13 ne suivent pas encore l'ordre en 5 étapes de la méthode. Le fichier élève et le livre sont dans
`E:/Declic/RAG_9/MAT/` (PDF ; « F6 » de l'enseignant = exercice GM6 du fichier).

Si on retouche une animation pendant que E: est débranché (on modifie alors la copie de `sources/`), il faut recopier
ce fichier vers E: dès son retour et AVANT de construire : sinon la construction reprend l'ancienne version de E:.

L'adresse reste …/geometrie/ (décidé le 29.11) : renommer le dépôt changerait l'adresse et casserait le QR code et
l'application installée sur les téléphones.
Le QR code et la feuille à projeter sont dans `qr/`.
