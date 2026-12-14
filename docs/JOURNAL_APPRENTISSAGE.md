# Journal d'apprentissage

Ce fichier regroupe tout ce que j'ai appris au fil du projet. Il est mis à jour après chaque leçon et
chaque contrôle de compréhension, et il sert de support de révision avant les entretiens.

*Ces notes sont rédigées en français, alors que les autres documents du projet sont en anglais.*

---

## Phase 0 : cadrage du projet

### La question de recherche

> L'entropie aide-t-elle un investisseur multi-actifs, dont la devise de référence est le CHF, à comprendre et à gérer le risque **au-delà de ce que disent déjà la volatilité et les corrélations** ?

Les trois piliers du projet :
1. **Le désordre du marché** : l'entropie de permutation des rendements et l'entropie spectrale de la matrice de corrélation.
2. **La diversification** : l'Effective Number of Bets (Meucci, 2009), c'est-à-dire le nombre de paris réellement indépendants dans un portefeuille.
3. **L'application** : un overlay de réduction du risque déclenché par l'entropie, testé avec des règles fixées à l'avance.

### Les hypothèses, formulées correctement

Une hypothèse doit avoir une **direction** et un **test**. Décrire l'outil ne suffit pas.

| | Hypothèse | Le point clé à dire en entretien |
|---|---|---|
| **H1** | L'entropie de permutation est **plus basse** en période de stress (baisse de plus de 15 % depuis le plus haut). | En crise, le marché devient plus « ordonné » : les investisseurs suivent le mouvement et des tendances apparaissent. |
| **H2** | L'entropie apporte une information sur le **risque futur** que la volatilité actuelle ne contient pas déjà. | La volatilité actuelle prédit déjà bien la volatilité future, car la volatilité forme des grappes. Le test consiste à vérifier si l'ajout de l'entropie améliore cette prévision. Si ce n'est pas le cas, elle n'apporte rien. |
| **H3** | L'entropie spectrale de la matrice de corrélation **baisse** en crise. | Le risque se concentre alors sur un seul facteur : tout baisse ensemble, et la diversification disparaît au moment où on en a besoin. |
| **H4** | Un portefeuille qui paraît diversifié par ses poids détient en réalité **peu de paris indépendants**. | L'ENB mesure la concentration du **risque**, pas celle du rendement. Dans un 60/40, environ 90 % du risque vient des actions : l'ENB est proche de 1. |
| **H5** | Un overlay fixé à l'avance améliore le **rendement ajusté du risque**, après coûts, sur une période jamais vue. | Réduire l'exposition réduit *toujours* le risque. La vraie question est de savoir si cela améliore le ratio de Sharpe et le drawdown maximal une fois les coûts payés. |

### Les périodes in-sample et out-of-sample

- Les paramètres de la **stratégie** (fenêtre de calcul, seuil de déclenchement) sont réglés **uniquement** sur 2006–2015.
- Le test est fait **une seule fois** sur 2016–2026, une période que le modèle n'a jamais vue.
- **Le but est d'éviter le surapprentissage** (*overfitting*). En réglant les paramètres sur toutes les données, on finit toujours par trouver une combinaison qui « marche » sur le papier.
- L'analogie : réviser le CFA sur des examens blancs. Si on a déjà vu les questions du vrai examen, le score ne prouve rien.
- Chaque période contient au moins une crise (2008, puis 2020 et 2022), ce qui rend le test exigeant.

### Markowitz : ce qu'il suppose vraiment

- Les données d'entrée sont les **rendements espérés (μ)** et la **matrice de covariance** (volatilités et corrélations). On parle donc d'optimisation **moyenne-variance**.
- La loi normale n'est **pas** une hypothèse nécessaire. Markowitz donne le vrai optimum dans deux cas :
  1. les rendements sont **normaux** (ou elliptiques), et la moyenne et la variance décrivent alors toute la distribution ;
  2. l'utilité de l'investisseur est **quadratique**. C'est l'idée de U = E(r) − ½·A·σ² au CFA niveau 1.
- En dehors de ces cas, c'est une approximation qui ignore l'asymétrie et les queues épaisses.
- **À dire en entretien** : *« L'entropie complète l'analyse moyenne-variance. »* Éviter de dire que Markowitz est « faux ».
- **Attention** : seule l'entropie de permutation est robuste aux queues épaisses. L'entropie spectrale et l'ENB reposent encore sur la covariance.

---

## Phase 1 : la théorie de l'entropie

### Leçon 1 : l'entropie de Shannon (27/11/2026)

#### L'intuition : la surprise

Plus un événement est improbable, plus il apporte d'information quand il se produit.

$$\text{surprise}(p) = -\log_2(p)$$

| p | Surprise | Interprétation |
|---|---|---|
| 1 | 0 bit | Événement certain : on n'apprend rien |
| 0,5 | 1 bit | Pile ou face |
| 0,25 | 2 bits | Une chance sur quatre |
| 0,01 | 6,6 bits | Événement rare, donc très informatif |

#### La formule : la surprise moyenne

$$H = -\sum_i p_i \log_2(p_i)$$

- C'est une **espérance**, comme le rendement espéré E(r) = Σ pᵢ·rᵢ, sauf qu'on fait la moyenne des surprises au lieu des rendements.
- **Chaque surprise est pondérée par sa probabilité** : un événement rare est très surprenant, mais il arrive peu souvent.
- **Toutes les issues entrent dans la somme Σ**, y compris les plus rares.
- L'unité est le **bit** (avec log₂).

#### Les bornes et la normalisation

- **H = 0** quand une issue est certaine.
- **H = log₂(n)**, son maximum, quand les *n* issues sont équiprobables. Avec 2 issues, le maximum vaut 1 bit ; avec 3 issues, 1,585 bit ; avec 6 issues, 2,585 bits.
- L'**entropie normalisée** vaut H / log₂(n) et se situe entre 0 et 1. Proche de 0, il y a de l'ordre ; proche de 1, du désordre.
- **Contrôle de cohérence** : H ne peut jamais dépasser log₂(n). Un résultat supérieur révèle une erreur de méthode.

#### Calculer log₂

- log₂(x) répond à la question : « à quelle puissance faut-il élever 2 pour obtenir x ? ». Par exemple, log₂(8) = 3 et log₂(0,5) = −1.
- Pour une probabilité, comprise entre 0 et 1, log₂ est **négatif**, d'où le signe moins devant la formule.
- **À la calculatrice** : log₂(x) = ln(x) / ln(2). **Dans Excel** : `=LOG(x;2)`. **En Python** : `np.log2(x)`.

#### Les résultats de référence

| Cas | H | Entropie normalisée |
|---|---|---|
| Pièce équilibrée (0,5 / 0,5) | 1 bit | 1 |
| Pièce truquée (0,9 / 0,1) | 0,469 bit | 0,469 |
| 20 jours : 4 baisses, 6 jours stables, 10 hausses | 1,485 bit | 0,937 |
| Certitude (1 / 0) | 0 | 0 |

Dans le cas de la pièce truquée, c'est face, l'issue rare, qui contribue le plus à H : 0,332, contre 0,137 pour pile.

#### Les leçons clés pour le projet

1. **L'intuition trompe.** Un marché avec 50 % de jours en hausse paraît orienté, mais son entropie normalisée vaut 0,937 : il est proche du désordre maximal. Sur de vrais marchés, les entropies sont presque toujours **proches de 1**. Les signaux seront donc de **petits écarts**, par exemple de 0,98 à 0,93, d'où la nécessité de tests statistiques rigoureux.
2. **L'entropie ignore l'amplitude.** Un marché qui bouge de ±0,1 % et un autre qui bouge de ±5 % peuvent avoir la même entropie. Elle mesure donc **autre chose que la volatilité**, et c'est le cœur de H2.
3. **Shannon et la volatilité ignorent l'ordre des jours.** C'est l'image du sac de billes : l'entropie de Shannon compte les couleurs dans le sac, et mélanger les billes ne la change pas. Mais le mélange peut détruire une régularité.

| | Série A : +1, −1, +1, −1… | Série B : même nombre de hausses et de baisses, dans le désordre |
|---|---|---|
| Volatilité | 1 % | 1 % |
| Entropie de Shannon | 1 bit | 1 bit |
| Prévisibilité du jour suivant | **100 %** | **50 %** |

→ C'est ce défaut que corrige l'**entropie de permutation** (leçon 2).

**À dire en entretien** : *« L'entropie de Shannon et la volatilité ignorent toutes les deux l'ordre des observations. Or, sur les marchés, l'information se trouve souvent dans la séquence : tendances, retours à la moyenne, comportements moutonniers. C'est pour ça que j'utilise l'entropie de permutation. »*

#### Python : ce que j'ai appris

```python
def shannon_entropy(probabilities):
    p = np.asarray(probabilities, dtype=float)   # liste → tableau numpy
    p = p[p > 0]                                 # masque booléen : retire les zéros
    return -np.sum(p * np.log2(p))               # -Σ p × log₂(p)

def normalized_shannon_entropy(probabilities):
    n = len(probabilities)                       # n compté AVANT le retrait des zéros
    h = shannon_entropy(probabilities)
    return h / np.log2(n)
```

- **Le masque booléen** : `p > 0` pose la question à chaque élément et renvoie des `True` ou `False`. `p[p > 0]` ne garde que les `True`. Je m'en servirai sans arrêt en pandas, par exemple pour ne garder que les jours de crise.
- **Pourquoi retirer les zéros** : `np.log2(0)` vaut `-inf`. Un événement impossible n'ajoute aucune surprise moyenne, car p × log₂(p) tend vers 0.
- **Un paramètre, pas des valeurs en dur.** `probabilities` est la « case » qui reçoit la liste passée à chaque appel, comme une cellule A1 dans une formule Excel. Écrire les chiffres en dur dans la fonction revient à taper `=0,05/100` au lieu de `=A1/B1`.
- **Tester sur plusieurs cas dont on connaît la réponse.** Une fonction écrite en dur passe un test unique : c'est le deuxième test qui révèle l'erreur.
- **Les cas limites** : avec une seule issue (n = 1), on calcule 0/0, ce qui donne `nan`. La question *« que fait votre code si… ? »* est fréquente en entretien.
- `-0.0` vaut bien zéro : c'est un artefact des nombres décimaux, et `-0.0 == 0` renvoie `True`.

#### L'environnement de travail

- J'écris le code dans **VS Code avec des notebooks Jupyter**, et j'exécute une cellule avec **Maj + Entrée**.
- J'ouvre toujours le **dossier du projet**, pas un fichier isolé, et je choisis le noyau **`.venv`** (étiquette « Virtual Env »), jamais le Python général du PC.
- Le **mode restreint** (*Restricted Mode*) désactive les extensions Python et Jupyter. Il faut faire confiance au dossier de son propre projet, mais rester prudent avec un dossier téléchargé.
- La routine sur deux PC : `git pull` en commençant, puis commit et `git push` en terminant.

Notebook : `notebooks/01_shannon_entropy.ipynb`

---

### Leçon 2 : l'entropie de permutation (du 28/11 au 08/12/2026)

*Leçon terminée le 08/12/2026 : théorie, exercice à la main, code, 4 vérifications et mini-défi.*

#### L'idée

Au lieu de compter des billes dans un sac, comme le fait Shannon, on regarde **la forme de petits morceaux de la série**. L'entropie de permutation (Bandt & Pompe, 2002) voit donc l'**ordre** des observations.

#### Les 6 motifs de 3 jours

Il y a 3! = 6 façons de ranger 3 nombres. On reconnaît un motif en se posant **deux questions** :
1. **Quelle allure ?** Montée, descente, pic ou creux.
2. **Pour un pic ou un creux : où finit le 3ᵉ jour par rapport au 1er ?** Plus haut ou plus bas.

| N° | Motif | Allure | Exemple |
|---|---|---|---|
| ① | Montée | ↗↗ | 1, 2, 3 |
| ② | Descente | ↘↘ | 3, 2, 1 |
| ③ | Pic, finit plus haut | ↗↘ | 1, 3, 2 |
| ④ | Pic, finit plus bas | ↗↘ | 2, 3, 1 |
| ⑤ | Creux, finit plus haut | ↘↗ | 2, 1, 3 |
| ⑥ | Creux, finit plus bas | ↘↗ | 3, 1, 2 |

#### La méthode en 3 étapes

1. **Faire glisser une fenêtre de 3 jours** le long de la série, en avançant d'un jour à chaque fois. N valeurs donnent **N − 2 fenêtres**.
2. **Classer** chaque fenêtre dans l'un des 6 motifs, puis **compter** les fréquences.
3. **Appliquer la formule de Shannon** aux fréquences des motifs. Le maximum vaut log₂(6) = **2,585 bits**, et on normalise en divisant par ce nombre.

C'est la même formule que Shannon, mais appliquée aux **motifs** au lieu des états.

#### Les résultats de référence

| Série | Motifs | H | Entropie normalisée |
|---|---|---|---|
| 1, 2, 3, …, 8 | un seul (①), p = 1 | 0 | **0** : ordre parfait |
| 4, 7, 9, 10, 6, 11 (exemple corrigé) | ① ×2, ④ ×1, ⑤ ×1 | 1,5 bit | 0,580 |
| 3, 5, 2, 8, 9, 4, 6, 7 (mon exercice) | ① ×2, ④ ×2, ⑤ ×1, ⑥ ×1 | 1,918 bit | **0,742** |
| Une longue série aléatoire | les 6 motifs à fréquences égales | ≈ 2,585 bits | ≈ 1 : désordre maximal |

- L'entropie normalisée **n'a pas d'unité** : on divise des bits par des bits.
- Valeurs utiles : log₂(1/3) = −1,585 et log₂(1/6) = −2,585.

#### Les leçons clés pour le projet

1. **Elle est insensible à l'amplitude.** Multiplier toute la série par 10 ne change aucun motif, donc aucune entropie. Un krach de −10 % compte comme un jour de baisse ordinaire. Elle est donc **robuste aux queues épaisses et aux valeurs extrêmes**, alors qu'une seule valeur extrême peut faire exploser une volatilité. C'est ce qui la rend **complémentaire de la volatilité**.
2. **Une séquence parfaitement régulière a une entropie nulle.** C'est l'intuition de **H1** : en période de stress, les séquences de rendements deviendraient plus régulières, et l'entropie de permutation baisserait.
3. **Elle distingue les séries A et B**, là où Shannon et la volatilité échouent. C'est à vérifier dans le code.
4. **Les égalités** (plusieurs fois la même valeur dans une fenêtre) demandent une règle pour départager les valeurs. Elles sont rares sur de vrais rendements, mais présentes dans les séries A et B.

**À dire en entretien** : *« L'entropie de permutation ne regarde que l'ordre relatif des rendements, jamais leur taille. Elle est donc robuste aux valeurs extrêmes, et elle capte des régularités de séquence que la volatilité ne voit pas. »*

#### Python : le code refait mes 3 étapes manuelles (30/11/2026)

| Étape à la main | Outil Python | Image pour s'en souvenir |
|---|---|---|
| 1. Découper en fenêtres de 3 jours | `x[i : i + 3]` (découpage) | Sélectionner 3 cellules consécutives dans Excel |
| 2. Reconnaître le motif | `np.argsort(fenêtre)` donne le code ; `PATTERN_NAMES[code]` donne le nom | Ranger des coureurs du plus petit au plus grand et lire leurs dossards ; puis une RECHERCHEV |
| 3. Compter, puis appliquer Shannon | `Counter(...)`, puis `shannon_entropy(...)` | NB.SI dans Excel |

- **`np.argsort`** renvoie les **positions** des valeurs, de la plus petite à la plus grande. `[3, 5, 2]` donne `[2, 0, 1]` : la plus petite valeur est en position 2, puis en position 0, puis en position 1. Ce code ne dépend que de la **forme** : `[30, 50, 20]` donne le même. Chacun des 6 motifs a son code. Par exemple, `[2, 1, 3]` (motif ⑤) donne `(1, 0, 2)`.
- **Python numérote les positions à partir de 0.** La position 0 correspond au jour 1.
- **Un dictionnaire** est une table de correspondance, `{clé: valeur}`, qu'on interroge avec `table[clé]`. Par exemple, `PATTERN_NAMES[(2, 0, 1)]` renvoie `"④ peak, ends lower"`.
- **Le découpage** `x[début:fin]` **exclut la position de fin**. Avec `x = [3, 5, 2, 8, 9, 4, 6, 7]`, `x[2:5]` donne `[2, 8, 9]`, ma fenêtre 3.
- **Une boucle `for`** répète la même opération sur chaque fenêtre, comme on tire une formule vers le bas dans Excel.
- **`Counter`** compte les occurrences de chaque élément d'une liste et n'affiche pas les éléments absents. Ce n'est pas gênant : un motif absent a p = 0, et la fonction de Shannon retire les zéros.
- **`permutation_entropy(series)`** assemble le tout : codes des fenêtres → comptage → probabilités → Shannon → division par log₂(3!) = 2,585.
- **Vérifié dans le notebook** : le code retrouve mes motifs (④, ⑤, ①, ④, ⑥, ①), ainsi que H = 1,918 et 0,742. Il retrouve aussi 0,580 pour l'exemple corrigé, et 0 pour une série toujours croissante.
- **`series.std()`** calcule l'écart-type, c'est-à-dire la volatilité. C'est l'équivalent d'ECARTYPE.P dans Excel.
- **`np.mean(series > 0)`** donne la part de jours en hausse. `True` compte pour 1 et `False` pour 0, donc la moyenne est une proportion.
- **`rng = np.random.default_rng(42)`** fixe le hasard, pour que le résultat soit **reproductible** : quelqu'un qui relance le code obtient les mêmes chiffres. Le nombre choisi n'a pas d'importance. **`rng.permutation(x)`** mélange une série au hasard : c'est le « secouer le sac ».
- **Après une pause**, Python a tout oublié. Il faut cliquer sur **« Run All »** avant de continuer, sinon on obtient `NameError: name '...' is not defined`.
- **Les f-strings** permettent d'afficher un résultat arrondi : `print(f"résultat : {valeur:.3f}")` affiche 3 décimales.

#### Les 4 vérifications et ce qu'elles prouvent

| Vérification | Résultat | Ce que ça prouve |
|---|---|---|
| 1. Mon exercice à la main | 0,742 et 0,580 retrouvés | Le code fait exactement ce que je fais à la main |
| 2. Série × 10 | Volatilité : 2,29 → 22,9 ; entropie de permutation : 0,742 → 0,742 | Elle est insensible à l'amplitude, donc complémentaire de la volatilité (H2) |
| 3. Séries A et B | Volatilité : 1 et 1 ; Shannon : 1 et 1 ; **entropie de permutation : A = 0,387, B = 0,834** | C'est la seule des trois mesures qui voit l'ordre des jours |
| 4. A mélangée | Shannon : 1 → 1 ; entropie de permutation : 0,387 → 0,580 | Le mélange casse la structure : Shannon ne voit rien, l'entropie de permutation le détecte |

| | Volatilité | Shannon | Entropie de permutation |
|---|---|---|---|
| Voit l'amplitude des mouvements | ✅ | ❌ | ❌ |
| Voit l'ordre des jours | ❌ | ❌ | ✅ |

- **Le 0,387 de la série A, à la main** : 8 fenêtres, 2 motifs (③ et ⑤) qui apparaissent 4 fois chacun, donc p = 0,5 chacun. On a p × log₂(p) = 0,5 × (−1) = −0,5 pour chaque motif ; la somme vaut −1, donc **H = 1 bit**, et 1 / 2,585 = **0,387**. La série se comporte comme une pièce équilibrée entre seulement 2 motifs sur les 6 possibles.
- **Le « possiblement »** : un mélange au hasard pourrait reproduire l'alternance parfaite, mais il n'y a que 2 façons sur 252 de ranger 5 hausses et 5 baisses en alternance, soit moins de 1 % de chances.
- **Les égalités** : quand deux valeurs d'une fenêtre sont égales, le code considère que la première est la plus petite (`kind="stable"`). **Limite** : une fenêtre plate, comme −1, −1, −1, est classée en « ① montée ». C'est sans conséquence sur de vrais rendements, où les égalités exactes sont rares, mais c'est une bonne réponse à la question des limites de la méthode en entretien.

#### Le mini-défi : le bruit et la vague

| Série | Ma prédiction | Résultat | Explication |
|---|---|---|---|
| 10 000 rendements aléatoires (bruit pur) | proche de 1 | **1,000** ✅ | Les 6 motifs apparaissent à fréquences égales : c'est le désordre maximal, comme un marché parfaitement efficient |
| Une vague régulière (sinusoïde) | proche de 0 | **0,389** | Presque toutes les fenêtres sont des montées (①) ou des descentes (②), à parts à peu près égales. C'est une pièce équilibrée entre 2 motifs, comme la série A : 1 / 2,585 ≈ 0,387. Les rares pics et creux, aux points de retournement, ajoutent le 0,002 restant. |

**Leçon clé** : une entropie de permutation basse ne veut pas forcément dire 0. Avec des fenêtres de 3 jours, une série très régulière qui alterne entre deux motifs plafonne autour de 0,39. L'entropie dépend aussi de la **taille de fenêtre** (*m*), qui est un réglage à choisir et à justifier dans le projet (Phase 3, à noter dans `DECISIONS.md`).

Notebook : `notebooks/02_permutation_entropy.ipynb`

---

### Leçon 3 : l'entropie spectrale (14/12/2026)

#### La définition, en une phrase

> **L'entropie spectrale mesure si le risque d'un portefeuille vient de plusieurs sources indépendantes, ou d'une seule.**

Une entropie haute signifie que le risque est réparti et que le portefeuille est vraiment diversifié. Une entropie basse signifie que le risque est concentré : tout dépend d'une seule source.

#### Les images pour comprendre

- **Le prisme** : une lumière blanche paraît d'une seule couleur, mais un prisme la décompose en **spectre**. Le calcul fait de même avec le risque du portefeuille : il le décompose en **sources indépendantes** et mesure leur taille. « Spectrale » veut dire « l'entropie du spectre du risque ».
- **Le gâteau du risque** : avec *n* actifs, le risque total vaut *n* parts. Le prisme le redécoupe en parts indépendantes, les **valeurs propres** (*eigenvalues*), dont la somme reste égale à *n*.
- **Les parts du gâteau jouent le rôle des probabilités** : ce sont des nombres entre 0 et 1 dont la somme vaut 1. On leur applique la formule de Shannon, puis on divise par log₂(*n*).

| Leçon | Ce qui joue le rôle de p dans la formule de Shannon |
|---|---|
| 1. Shannon | la fréquence de chaque état |
| 2. Permutation | la fréquence de chaque motif |
| 3. Spectrale | la part de chaque source de risque indépendante |

#### Les trois mesures du projet

| Mesure | Elle regarde… | Elle répond à la question… |
|---|---|---|
| Volatilité | un actif, la taille de ses mouvements | « De combien ça bouge ? » |
| Entropie de permutation | un actif, l'ordre de ses mouvements | « Ses mouvements suivent-ils des motifs réguliers ? » |
| Entropie spectrale | un portefeuille, ses sources de risque | « Le risque vient-il de plusieurs sources indépendantes ou d'une seule ? » |

#### Les cas extrêmes et la règle à 2 actifs

- Si tous les actifs bougent exactement ensemble (corrélation = 1), il y a une seule part (3, 0, 0 avec 3 actifs) et l'entropie vaut **0** : c'est **un seul pari**.
- Si les actifs sont indépendants (corrélation = 0), les parts sont égales (1, 1, 1) et l'entropie vaut **1** : il y a autant de paris que d'actifs.
- **Avec 2 actifs de corrélation ρ**, les sources ont une taille de 1 + ρ (**le mouvement commun**, « le marché ») et de 1 − ρ (**la différence** entre les deux actifs, qui est la partie diversifiante). Les parts valent donc (1 + ρ)/2 et (1 − ρ)/2.

| Corrélation ρ | Parts | Entropie spectrale |
|---|---|---|
| 0 | 50 % / 50 % | 1,00 |
| 0,3 | 65 % / 35 % | 0,93 |
| 0,6 | 80 % / 20 % | **0,72** (mon calcul à la main) |
| 0,9 | 95 % / 5 % | 0,29 |
| 1 | 100 % / 0 % | 0 |

**Leçon clé** : une corrélation modérée coûte peu en diversification, mais quand les corrélations deviennent élevées, comme en crise, la diversification **s'effondre**. De 0 à 0,3, on perd 7 % ; de 0,6 à 0,9, on perd 60 %. C'est le cœur de **H3**.

#### Les vraies données (in-sample 2006–2015 uniquement, prix en USD)

| | SPY–EFA | SPY–EWL | EFA–EWL | SPY–TLT | SPY–GLD | TLT–GLD |
|---|---|---|---|---|---|---|
| Corrélation | 0,92 | 0,81 | 0,90 | **−0,44** | 0,06 | 0,08 |

| Portefeuille | Parts du risque | Entropie spectrale | Nombre effectif de paris |
|---|---|---|---|
| Actions uniquement (SPY, EFA, EWL) | 92 %, 6 %, 2 % | **0,30** | ≈ 1,4 |
| Mon portefeuille (SPY, EWL, GLD) | 62 %, 32 %, 6 % | **0,75** | ≈ 2,3 |
| Multi-actifs (SPY, TLT, GLD) | 48 %, 34 %, 18 % | **0,94** | ≈ 2,8 |

- **Les marchés d'actions de régions différentes bougent presque ensemble.** Diversifier par région, c'est presque toujours le même pari, « les actions mondiales ».
- **La corrélation actions–obligations d'État est négative (−0,44)** : c'est la **fuite vers la qualité**. En crise, les investisseurs vendent les actions et achètent des obligations d'État, et les baisses de taux renforcent le mouvement. **Ce n'est pas une loi** : en 2022, avec l'inflation, actions et obligations ont baissé ensemble. Cette année-là est dans la période out-of-sample.
- **L'or est presque indépendant** des deux autres (corrélation ≈ 0) : c'est une source de risque à part.
- **Dans mon portefeuille**, SPY et EWL forment un seul gros pari « actions » (62 %), l'or forme un second pari (32 %), et la différence entre SPY et EWL ne pèse que 6 %.
- **Le nombre effectif de paris** vaut 2 puissance H (H en bits, avant normalisation). C'est le nombre de sources de risque équivalentes de même taille, et c'est l'idée de **H4** (l'Effective Number of Bets de Meucci, en Phase 4).
- **Méthode** : mon illustration de départ donnait 0,47 pour le portefeuille d'actions, et les données donnent 0,30. **Une intuition se vérifie toujours avec les données.**
- **Discipline** : même pour une simple exploration, on n'utilise que la période 2006–2015. La période 2016–2026 reste intacte.

**À dire en entretien** : *« Trois ETF d'actions de régions différentes n'équivalent qu'à 1,4 pari indépendant ; actions, obligations et or en valent 2,8. L'entropie spectrale le montre avec un seul chiffre, et elle permet de suivre dans le temps si la diversification tient ou s'effondre en période de crise. »*

#### Python : ce que j'ai appris

| Outil | Ce qu'il fait | Équivalent ou image |
|---|---|---|
| `np.array([[1, 0.6], [0.6, 1]])` | Écrit une matrice de corrélation à la main (diagonale = 1, tableau symétrique) | Un tableau Excel |
| `np.linalg.eigvalsh(C)` | **Le prisme** : renvoie la taille des sources de risque, de la plus petite à la plus grande | Comme `np.argsort`, on n'a pas besoin de savoir comment il calcule |
| `np.clip(x, 0, None)` | Plancher : remplace les valeurs négatives par 0 | `=MAX(x;0)` |
| `np.ones((3, 3))` / `np.eye(3)` | Un tableau rempli de 1 (tout bouge ensemble) ; la matrice identité (actifs indépendants) | |
| `yf.download(...)["Close"]` | Télécharge les prix quotidiens dans un tableau pandas | Une feuille Excel : une ligne par jour, une colonne par ETF |
| `prices.pct_change().dropna()` | Rendements quotidiens, puis suppression de la première ligne vide | `=B3/B2-1` tiré vers le bas |
| `returns[["SPY", "TLT"]]` | Sélectionne des colonnes | |
| `returns[...].corr()` | Calcule la matrice de corrélation | COEFFICIENT.CORRELATION pour toutes les paires |

- **La notation scientifique** : `8.99e-17` vaut 8,99 × 10⁻¹⁷, soit 0,000 000 000 000 000 09. Un résultat en `e-15`, `e-16` ou `e-17` vaut **0** en pratique : c'est une erreur d'arrondi, comme `-0.0`.
- **Les guillemets** servent à écrire un **texte** (`"SPY"`), et on n'en met **pas** autour d'un **nom de variable** (`myptf`). Avec guillemets, `returns["myptf"]` cherche une colonne qui s'appellerait littéralement « myptf » et provoque une `KeyError`. Sans guillemets, `returns[myptf]` utilise le **contenu** de la variable. C'est la différence entre `="A1"` et `=A1` dans Excel.
- **Ne pas confondre** le nom de ma variable (`corre`) et le nom d'une fonction (`.corr()`). Si un résultat est déjà rangé dans une variable, on peut le réutiliser directement : `spectral_entropy(corre)`.
- **Dans un f-string**, seul ce qui est **entre `{` et `}`** est calculé ; le reste est affiché comme du texte. Chaque `{` doit avoir sa `}`.
- **Une faute de grammaire bloque toute la cellule** : Python relit tout avant d'exécuter. Si une ligne est fautive, aucune ligne n'est exécutée, même les lignes justes, et les variables ne sont pas créées (d'où des `NameError` dans les cellules suivantes). Les soulignements rouges de VS Code signalent ces fautes.
- **Lire une erreur** : deux lignes suffisent. `Cell In[21], line 3` dit **où**, et la dernière ligne, `KeyError: 'myptf'`, dit **quoi**. Le reste concerne le fonctionnement interne des bibliothèques.
- **`DNSError` puis « possibly delisted »** : c'est un problème de connexion internet, pas des ETF disparus. Il suffit de relancer la cellule. En Phase 2, les prix seront enregistrés dans `data/` pour ne plus dépendre d'internet.
- **Ouvrir le projet dans VS Code** : *Fichier → Ouvrir récent*, ou *Fichier → Ouvrir le dossier…* puis `C:\Users\maxma\Projects\entropy-allocation-lab`. Si le `.venv` n'apparaît pas, vérifier le mode restreint (*Trust*), passer par *Select Kernel → Python Environments*, ou utiliser *Python: Select Interpreter → Enter interpreter path*.

Notebook : `notebooks/03_spectral_entropy.ipynb`
