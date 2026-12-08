---
description: "Spécification complète du projet snk_engine : idée, architecture, données, méthode, état et feuille de route."
---

# Spécification du projet

Ce document décrit le projet **snk_engine** en entier : l'idée, les principes, le
dépôt, les données, le moteur, la méthode de travail, l'état chiffré et ce qui reste
à faire. Il est écrit pour qu'une personne — ou un assistant — qui ne connaît pas le
projet puisse reprendre le travail sans rien deviner.

*État au 8 décembre 2026.*

---

## 1. En une page

Le **soninké** (code ISO 639-3 `snk`) est parlé par plus de deux millions de personnes
au Mali, en Mauritanie, au Sénégal et en Gambie. Il est presque absent des ressources
numériques : au début de ce projet, **aucun corpus parallèle soninké-français public
n'existait**.

Le projet fait trois choses à la fois :

1. **décrire** la structure de la langue, telle qu'elle est parlée par un locuteur de
   référence, dans une documentation lisible ;
2. **la rendre exécutable** : un moteur Python applique ces règles, piloté par des
   fichiers de données, et chaque règle est couverte par un test ;
3. **produire un corpus parallèle** soninké-français, destiné à la recherche et à
   l'entraînement de modèles de traduction.

La règle qui gouverne tout : **rien n'est inventé**. Une forme n'entre dans le moteur
que si le locuteur l'a confirmée ; sinon le moteur refuse de la produire, et la
traduction affiche `[unknown]` plutôt qu'un mot plausible.

| | |
|---|---|
| Dépôt | <https://github.com/oscarmedra/snk_engine> |
| Site | <https://oscarmedra.github.io/snk_engine/> |
| Auteur, locuteur de référence | noah-medra — [ORCID 0009-0003-6018-9802](https://orcid.org/0009-0003-6018-9802) |
| Licences | code MIT · données, corpus et documentation CC BY 4.0 |
| Langue de travail | français (code, données, documentation, commits) |

---

## 2. L'idée et la question de recherche

### Le problème

Les langues peu dotées sont absentes des modèles de traduction parce qu'il manque
deux choses : des **données parallèles** et une **description exploitable** de la
grammaire. Les descriptions existantes (articles de linguistique) sont riches mais
ni calculables ni vérifiables automatiquement ; les corpus existants sont rares,
dispersés, et souvent dans une variété différente de celle du locuteur.

### La proposition

Construire les deux ensemble, et les faire se vérifier l'un l'autre :

- la **description** devient du code et des données, donc testable ;
- le **corpus** sert à éprouver la description : chaque phrase du locuteur qui
  contredit une règle fait échouer les tests ;
- le **moteur** sert à produire des phrases que le locuteur valide en bloc, ce qui
  accélère la collecte sans rien inventer.

### Les contributions défendables

1. **Un corpus parallèle soninké-français**, validé phrase par phrase par un locuteur
   natif, avec la provenance de chaque entrée.
2. **Une grammaire exécutable et testée** d'une variété précise de soninké : 24
   constructions, 12 pronoms, 319 verbes, chaque forme traçable à une confirmation.
3. **Une méthode reproductible** d'élicitation assistée : le moteur propose, le
   locuteur corrige, les tests encadrent, la documentation se régénère.
4. **Un système de traduction honnête** : il marque ce qu'il ne comprend pas plutôt
   que de produire une phrase vraisemblable — propriété rare et mesurable.

### Le positionnement

La littérature existante (Creissels, Diagana, Grégoire, Diagne, SIL) décrit d'autres
variétés, avec une autre orthographe. Elle sert à **comprendre la structure** et à
**poser de meilleures questions**, jamais à compléter les données. Cette séparation
est explicite dans le dépôt : les hypothèses de la littérature vivent dans
`docs/projet/recherche.md` et `data/references/`, pas dans les données du moteur.

---

## 3. Les deux principes

Ils gouvernent chaque décision, et doivent gouverner toute contribution future.

**1. Rien n'est inventé.** Une forme n'entre dans `data/grammaire/` que si le
locuteur l'a confirmée. Le moteur lève une erreur explicite pour tout le reste :

```python
conjugate("sefeer", "nke", "progressive")
# ConjugationNotDefinedError: Form not confirmed for verb 'sefeer', subject 'nke'…
```

En traduction, un mot absent des données devient le mot littéral `[unknown]`, avec
une note qui dit lequel et pourquoi. Aucun chemin du code ne produit un mot français
ou soninké sans provenance.

**2. Tout est vérifié.** Chaque forme confirmée a son test. Une règle nouvelle qui en
contredit une ancienne fait échouer la suite de tests : la contradiction est alors
soumise au locuteur au lieu d'être tranchée par le code. C'est ainsi qu'ont été
détectées, puis corrigées, plusieurs erreurs de fond (le présent, la demande,
l'imminence, l'impératif de « venir »).

---

## 4. Le dépôt

Monorepo, espace de travail `uv`.

```
docs/                     la documentation (site MkDocs Material)
  langue/                 la grammaire, page par page
  projet/                 recherche, sources, spécification
  comprendre.md           traducteur en direct (Pyodide)
  conjuguer.md            conjugueur interactif
packages/snk-engine/      le moteur Python et ses tests
data/grammaire/           les règles CONFIRMÉES, lues par le moteur
data/references/          le connu mais NON confirmé (glossaire, littérature)
data/sources/             les textes d'origine, soninké et français en regard
data/questionnaires/      les séries de questions posées au locuteur
corpus/valide/            les phrases validées, une par ligne JSON
scripts/                  régénération, imports, mesures
.github/workflows/ci.yml  tests + publication du site
```

**Commandes** (depuis la racine) :

```bash
uv sync                                        # installer
uv run pytest -q                               # 209 tests
uv run mkdocs serve                            # le site en local
uv run snk-engine conjuguer dagaer             # conjugaison complète d'un verbe
uv run snk-engine comprendre "ake n'daga saxa" # soninké → français
uv run snk-engine traduire "il a mangé le riz" # français → soninké
uv run snk-engine generer -f jsonl -o output/  # produire le corpus
```

**Intégration continue** : à chaque push sur `main`, la CI lance les tests, vérifie
que les pages générées sont à jour (`scripts/build_*.py`), construit le site et le
publie sur GitHub Pages.

---

## 5. Le modèle de données

Le code ne contient **aucune forme soninké en dur**. Tout vient de fichiers YAML.

### `data/grammaire/soninke.yaml` — la seule source du moteur

| Section | Contenu |
|---|---|
| `pronoms` | 12 pronoms, deux séries (longue / diminutive), avec personne et série |
| `particules` | qui prend la particule, et sa forme selon l'initiale du mot suivant |
| `temps` | 24 constructions : marqueur, suffixe, objet attendu, particule, sujet affiché |
| `classes` | les règles partagées par tous les verbes (classe `regulier`) |
| `verbes` | 319 verbes : radical, gérondif, forme à objet, nom d'action, transitivité, et les formes françaises |

Un verbe, au complet :

```yaml
  yigeyer:
    fr: manger
    forme: yige              # radical
    gerondif: yigene         # forme en -ni
    nom_action: yigaye       # pour la construction « do … me » et les noms dérivés
    transitif: true
    forme_objet: yiga        # forme employée quand le verbe a un objet
    gerondif_objet: yigane
    classe: regulier
    francais:                # pour produire la traduction, jamais devinée
      auxiliaire: avoir
      infinitif: manger
      participe: mangé
      present: [mange, manges, mange, mangeons, mangez, mangent]
      imparfait: [mangeais, …]
      futur_radical: manger
      subjonctif: [mange, …]
      imperatif: [mange, mangeons, mangez]
```

Dans les formes, `{forme}`, `{gerondif}`, `{gerondif_objet}` et `{nom_action}` sont
remplacés par les formes du verbe.

### `data/grammaire/objets.yaml`

995 objets et 26 compléments confirmés, chacun avec sa traduction française, les
verbes qui l'acceptent (`verbes:`) et, pour les compléments, les temps compatibles
(`temps:`). C'est ce qui évite les phrases absurdes : on ne « part » pas un objet, on
ne « mange » pas du lait, « hier » ne va pas au futur.

### `data/references/` — ce qui n'est pas (encore) confirmé

| Fichier | Contenu | Statut |
|---|---|---|
| `glossaire.yaml` | 966 entrées du glossaire du locuteur | en cours de promotion vers le moteur |
| `verbes.yaml` | verbes : section `locuteur` (du locuteur, incomplets) et `sources` (littérature) | la section `sources` **ne doit jamais** servir à traduire |
| `mots.yaml` | mots non-verbes relevés dans les textes, par thème | hypothèses à confirmer |
| `derivations.yaml` | suffixes qui fabriquent des noms à partir des verbes | confirmé, pas encore dans le moteur |
| `hagg_2016.yaml` | lexique SIL Mali (Marianne Hagg) | source externe, autre variété |
| `guide_ecriture_2020.yaml` | norme d'écriture SIL / DNENF-LN Mali | norme d'écriture, pas de parole |

La frontière entre `data/grammaire/` et `data/references/` est le cœur du projet :
**la première est confirmée, la seconde ne l'est pas**, et rien ne franchit cette
frontière sans arbitrage du locuteur.

### `corpus/valide/*.jsonl`

Une ligne JSON par phrase : `id`, `snk`, `fr`, `source`, `niveau`, `orthographe`, et
`origine` (`moteur` pour les phrases produites puis relues, absent pour les phrases
spontanées du locuteur). La provenance de chaque phrase est donc lisible.

---

## 6. Le moteur

`packages/snk-engine/src/snk_engine/` — environ 2 500 lignes.

| Module | Rôle |
|---|---|
| `conjugation.py` | le cœur : charge les données, résout une forme (pronom + marqueur + objet + verbe), applique la particule, refuse ce qui n'est pas confirmé |
| `french.py` | le côté français : conjugaison minimale pilotée par les données de chaque verbe |
| `sentences.py` | énumère toutes les phrases produisibles, avec leur traduction |
| `understand.py` | soninké → français : segmentation, tagage, assemblage |
| `translate_fr.py` | français → soninké : index inverse du générateur français, puis production par le moteur |
| `generator.py`, `templates.py`, `lexicon.py` | générateur par gabarits (première version du projet) |
| `writer.py`, `hub.py` | écriture en fragments Parquet/JSONL, carte de dataset, publication Hugging Face |
| `questionnaire.py`, `verbs_excel.py` | outils de collecte : questionnaires Excel, export des conjugaisons |
| `orthography.py` | normalisation, conversion de l'ancienne notation du projet |
| `cli.py` | les commandes `snk-engine` |

### Comment fonctionne la compréhension (`understand.py`)

Trois étapes, comme un compilateur :

1. **Segmentation** — phrases, puis propositions (sur `,` `;` `:`), puis mots ; la
   particule collée (`n'`, `m'`, `l'`, `ŋ'`, `q'`) est détachée du mot qu'elle
   accentue ; les mots composés à trait d'union restent entiers.
2. **Tagage** — chaque mot reçoit **toutes** ses catégories possibles, lues depuis les
   données : pronom, déterminant, marqueur, verbe confirmé, verbe de référence, mot
   interrogatif, mot du lexique. Un mot ambigu comme `xa` (vous / où) garde ses deux
   étiquettes.
3. **Assemblage** — les catégories sont replacées dans l'ordre de la grammaire :
   sujet, marqueur, objet, verbe, compléments. La position tranche les ambiguïtés.
   Quand un marqueur ouvre plusieurs temps, le moteur **reconjugue** chaque candidat
   et garde celui qui redonne la phrase observée.

Deux vérifications croisées renforcent l'analyse : la **particule** doit correspondre
à l'initiale du mot qu'elle précède, et le **temps retenu** doit régénérer la phrase.

### Comment fonctionne la traduction inverse (`translate_fr.py`)

Le moteur sait produire le français de chaque verbe confirmé, à chaque personne et à
chaque temps. On en construit **l'index inverse** (« il a mangé » → `yigeyer`, 3sg,
`past`), on reconnaît l'objet et les compléments dans le glossaire inversé, puis on
**produit le soninké avec le moteur de conjugaison lui-même**. Un aller-retour est
testé : soninké → français → soninké redonne la phrase de départ.

---

## 7. La grammaire, telle qu'elle est décrite à ce jour

Résumé de référence. Le détail est dans `docs/langue/`, page par page.

### Orthographe

`x` (et non kh), `u` (et non ou), `e` (et non é), `g` (et non gu devant e/i) ;
voyelles écrites comme prononcées (`daga`, `gaaga`, `taaxu`) ; **tons non notés** ;
la forme en -ni s'écrit en un seul mot (`dagana`, `rini`) ; la particule s'écrit avec
une apostrophe (`n'daga`) ; le trait d'union sert aux noms composés (`xara-kompe`).

### Pronoms

| | je | tu | il / elle | nous | vous | ils / elles |
|---|---|---|---|---|---|---|
| **longue** | nke | anke | ake | oku | xaku | iku |
| **diminutive** | n | an | a | o | xa | i |

La série diminutive est la plus employée. Les possessifs sont les pronoms diminutifs,
placés avant le nom : `n ka ke` (ma maison).

### La particule — la règle centrale

**A.** Seuls `anke`, `ake`, `xaku`, `iku` la prennent ; jamais `nke`, `oku`, ni les
diminutifs.
**B.** Elle se colle au **premier mot qui suit le pronom** : le verbe, le marqueur de
temps, ou le marqueur d'objet.
**C.** Sa forme dépend de l'initiale de ce mot : `b, f, m → m'` · `r → l'` ·
`w → ŋ'` · `x → q'` · sinon `n'`. (`n`, `p`, `l` : non confirmés.)

### Ordre des mots

**sujet – marqueur – objet – verbe – compléments.** Les compléments de lieu et de
temps se placent après le verbe.

### Les 24 constructions

Le verbe ne change pas selon la personne : ce qui change, c'est le mot inséré entre
le pronom et le verbe, et la forme du verbe (radical ou forme en -ni).

| Construction | Exemple |
|---|---|
| passé | `ake n'daga` — il est parti |
| passé avec objet (`di`, ou `da`) | `ake n'di maro n'yiga` |
| action en cours (`yi`, `fayi`, `wa`, ou `do … ni ya me`) | `nke yi yigene` — je mange |
| en train de, avec insistance (`fayi … watia`) | `ake m'fayi yigene watia` |
| sur le point de (`fayi rini`) | `nke fayi rini daga` |
| futur (`yi rini`) | `anke n'yi rini daga` |
| futur lointain (`rini`) | `nke rini daga` |
| demande (`na`) | `a na yige` — qu'il mange |
| impératif (sans sujet) | `daga`, `maro ke yiga`, `maxa daga`, `xa guiri` |
| négation du passé (`maxa`, ou `mi`) | `a maxa daga` |
| négation du futur (`n'ti rini`, ou `n'taxa rini`) | `anke n'ti rini daga` |

**Le mécanisme commun** : `yi` veut dire « est », `ti` « n'est pas ». Ce que le moteur
appelle marqueurs se décompose ainsi — `yi rini daga` = « est à venir partir ».
`rini` est la forme en -ni de `ri` (venir) ; `fayi` vient de `faye` (regarder).

### Le nom

Déterminant `ke` au singulier, `ku` au pluriel, après le nom. Le nom change aussi :
finale en `-u` (`lemine → leminu`) ou ajout de `-ni` (`mburu → mburuni`). « Il y a »
n'existe pas comme tournure : on dit que la chose **est** quelque part, avec `yi` ;
la négation emploie `su` + `n'ti` (`sere su n'ti ka ke noxo` — il n'y a personne).

### Fabriquer des noms à partir d'un verbe

`-moxo` la façon · `-lexe` / `-la` l'endroit · `-kompe` le bâtiment · `-na` celui qui
le fait beaucoup. Exemple : `xara-kompe` (école), `yiga-moxo` (façon de manger). Le
pluriel se forme en `-ni`.

---

## 8. La méthode de travail

C'est la partie la plus importante à transmettre : elle explique **comment la
connaissance entre dans le projet**.

### La boucle d'élicitation

1. **Claude propose un texte français** sur un thème qui fait apparaître des
   constructions manquantes (une journée, le marché, un voyage, la saison des pluies,
   un repas, le travail).
2. **Le locuteur le traduit** en soninké, librement : il adapte les phrases qui ne se
   disent pas comme en français, et ajoute ses explications.
3. **Claude analyse la traduction** : il compare chaque phrase à ce que le moteur sait
   produire, et classe — conforme, à vérifier, nouveau.
4. **Claude pose des questions précises** sur les écarts, en citant les deux versions.
   Jamais plus de huit ou dix à la fois.
5. **Ce qui est confirmé devient une règle**, avec son test ; ce qui reste douteux
   redevient une question ; le texte entre dans le corpus avec sa provenance.

Règle d'or de l'étape 4 : **signaler, ne pas corriger**. Le locuteur fait beaucoup de
fautes de frappe ; quand une phrase ne suit pas les règles établies, c'est soit une
faute, soit une règle inconnue — les deux se traitent par une question, jamais par une
supposition.

### La validation en bloc

Quand une règle est générale, le moteur produit des centaines de phrases. Pour les
valider sans les relire une à une :

```bash
uv run python scripts/build_validation.py 200 validation_04
```

Cela produit un fichier Excel d'un échantillon **réparti sur tous les temps et tous
les verbes**, que le locuteur relit (colonne « Correct ? », « Correction »,
« Remarque »). L'import réinjecte les phrases validées dans `corpus/valide/` et
signale les corrections à traiter. 600 phrases ont déjà été validées ainsi.

### L'import du glossaire

`data/references/glossaire.yaml` (966 entrées) est promu progressivement vers le
moteur : `scripts/promouvoir_verbes_glossaire.py`, `promouvoir_noms_glossaire.py`,
`decliner_objets.py`. Chaque promotion est mesurée et testée, jamais massive et
aveugle.

### Les documents générés

Plusieurs pages du site sont **générées depuis les données** et ne doivent pas être
éditées à la main : `docs/langue/lexique.md`, `vocabulaire.md`, `prononciation.md`,
`docs/conjuguer/data.json`, `docs/comprendre/bundle.json` et `exemples.json`. La CI
échoue si elles ne sont pas à jour.

---

## 9. L'état chiffré

*8 décembre 2026.*

| | |
|---|---|
| verbes conjugables | **319** (318 avec gérondif, 182 avec nom d'action, 5 marqués transitifs) |
| pronoms | 12 |
| constructions (temps) | **24** |
| objets confirmés | 995 · compléments : 26 |
| corpus validé | **786 phrases** (186 traduites par le locuteur, 600 produites puis relues) |
| glossaire en attente de promotion | 966 entrées |
| tests | **209**, tous verts |
| compréhension du corpus | **91 %** (721 / 786) |

Détail de la compréhension, par structure de phrase :

| Structure | Phrases | Comprises |
|---|---|---|
| sujet pronom | 647 | 93 % |
| sujet nominal | 78 | 79 % |
| marqueur ou impératif | 28 | 100 % |
| plusieurs phrases | 17 | 64 % |
| particule en tête | 13 | 92 % |
| question en tête | 3 | 66 % |

Mesure reproductible : `uv run python scripts/mesurer_comprehension.py`.

---

## 10. Ce qui n'est pas résolu

**Dans la grammaire :**

- la particule devant les initiales `n`, `p`, `l` ;
- le suffixe de citation des verbes (`-ye`, `-ni`, `-no`, `-na`, `-ŋe`, `-nde`) :
  règle ou lexical ?
- les subordonnées et la parole rapportée (`ga`, `nanti`, `n'gana`) : documentées,
  pas dans le moteur ;
- la comparaison (`dinan-ti`), les possessifs et le pluriel : documentés, pas dans le
  moteur ;
- la distinction « personnes / choses » (`gobo` / `gebe`) : touche-t-elle d'autres
  mots ?

**Dans le système :**

- une phrase simple à la fois : les subordonnées ne sont pas analysées ;
- le vocabulaire limite la compréhension bien plus que la grammaire ;
- `xa` reste ambigu (vous / où), tranché par la position et signalé ;
- côté français → soninké, seuls les verbes confirmés sont reconnus, et le pronom
  produit est celui de la série longue.

---

## 11. La feuille de route

**Court terme** — continuer à faire entrer le glossaire dans le moteur, étendre la
couverture des noms et des compléments, traiter les constructions documentées mais
non implémentées (possessifs, pluriel, « il y a », questions).

**Moyen terme** — atteindre **2 000 à 5 000 paires naturelles** dans le corpus. C'est
le seuil décidé avant d'envisager un modèle.

**Long terme — le modèle de traduction.** Décision prise le 22 septembre 2026 :
ne pas entraîner tant que les données naturelles manquent. Ensuite, **affiner un
modèle multilingue pré-entraîné** (famille NLLB, qui couvre le français et des langues
mandées — la couverture du soninké reste à vérifier) plutôt que d'entraîner depuis
zéro. Le corpus synthétique servira de complément minoritaire et étiqueté ; un jeu de
test de phrases naturelles sera mis de côté ; **le moteur à règles servira à vérifier
ce que le modèle produit**.

**Publication** — le corpus est destiné à Hugging Face (`uv run snk-engine push`).
La carte de dataset est générée automatiquement et marque explicitement les phrases
synthétiques.

---

## 12. Conventions de travail

À respecter par toute personne — ou tout assistant — qui travaille sur le projet.

**Langue** : tout est en français, y compris le code, les commentaires, les noms de
commandes et les messages de commit.

**Données contre code** : aucune forme soninké en dur dans le code. Une règle
nouvelle est une modification de `data/grammaire/`, accompagnée d'un test.

**Orthographe** : celle du projet (x, u, e, g, pas de tons). Les textes du locuteur
sont conservés dans leur orthographe d'origine dans `data/sources/` et
`corpus/valide/` ; la conversion se fait à la lecture, par
`snk_engine.orthography.modernize()`.

**Tests** : `uv run pytest -q` doit passer avant tout commit. Un test par forme
confirmée ; les données fictives des tests de mécanique ne doivent pas ressembler à du
soninké, pour qu'on ne les confonde pas avec des formes réelles.

**Pages générées** : après toute modification des données, relancer
`scripts/build_lexique.py`, `build_vocabulaire.py`, `build_prononciation.py`,
`build_conjugueur.py`, `build_comprehension.py`.

**Sources externes** : Creissels, Diagana, Grégoire, Diagne, SIL (Hagg 2016, Guide
d'écriture 2020). Elles décrivent d'autres variétés et une autre orthographe. Elles
servent à comprendre et à questionner, **jamais à compléter les données**. La section
`sources` de `data/references/verbes.yaml` est explicitement exclue de la traduction.

**Crédit** : le travail linguistique est celui du locuteur de référence. Toute
publication le cite (voir `CITATION.cff` et `LICENSE-DATA`).

---

## 13. À coller dans les instructions d'un projet Claude

Le bloc ci-dessous est prêt à être copié dans le champ d'instructions d'un projet
Claude. Le présent document peut, lui, être ajouté comme document de connaissance.

> **Projet snk_engine — soninké**
>
> Dépôt : https://github.com/oscarmedra/snk_engine · Site :
> https://oscarmedra.github.io/snk_engine/ · Travail en français.
>
> Le projet décrit la langue soninké (`snk`) telle qu'elle est parlée par l'auteur,
> locuteur de référence, et la rend exécutable : un moteur Python piloté par des
> données YAML (`data/grammaire/soninke.yaml`), couvert par des tests pytest, qui
> produit un corpus parallèle soninké-français.
>
> **Deux principes absolus.**
> 1. *Rien n'est inventé.* Une forme n'entre dans les données que si je l'ai
>    confirmée. Pour tout le reste, le moteur lève une erreur ou écrit `[unknown]`.
>    N'extrapole jamais une forme, un sens ou une règle à partir de la littérature
>    (Creissels, Diagana, Grégoire, SIL) : elle décrit d'autres variétés. Elle sert à
>    comprendre la structure et à poser de meilleures questions, pas à compléter.
> 2. *Tout est vérifié.* Chaque forme confirmée a son test. Une règle nouvelle qui en
>    contredit une ancienne doit me revenir sous forme de question, pas être tranchée.
>
> **Comment travailler avec moi.**
> - Je fais beaucoup de fautes de frappe. Quand une phrase ne suit pas les règles
>   établies, signale-le et demande — ne corrige pas en silence, et n'enregistre pas.
> - Propose-moi des textes français à traduire, sur des thèmes variés ; analyse mes
>   traductions, liste ce que tu n'as pas compris, pose des questions précises en
>   citant les deux versions. Pas plus de huit ou dix questions à la fois.
> - Quand une règle devient générale, applique-la à tous les verbes, ajoute les tests,
>   régénère les pages, et dis-moi ce qui a changé en chiffres.
> - Distingue toujours ce qui est confirmé de ce qui est supposé, et dis-le.
>
> **Repères grammaticaux.** Ordre : sujet – marqueur – objet – verbe – compléments.
> Deux séries de pronoms (nke/anke/ake/oku/xaku/iku et n/an/a/o/xa/i). La particule
> (`n'`, `m'`, `l'`, `ŋ'`, `q'`) se colle au premier mot qui suit le pronom, pour
> anke/ake/xaku/iku seulement, et prend sa forme de l'initiale de ce mot. `yi` = est,
> `ti` = n'est pas : toute la conjugaison en découle. Orthographe : x, u, e, g, sans
> tons.
>
> **État** (décembre 2026) : 319 verbes, 24 constructions, 786 phrases validées,
> 209 tests, 91 % du corpus compris par le moteur.

---

## 14. Références

**Littérature consultée** (sources externes, autres variétés) :

- Denis Creissels & Anna Marie Diagne, *Transitivity in Bakel Soninke*, Mandenkan 50, 2013.
- Denis Creissels, *La catégorie des verbes statifs dans le système morphosyntaxique du soninké*, Mandenkan 59, 2018.
- Claire Grégoire, *Morphologie de l'opposition accompli/inaccompli dans le verbe soninké*, Mandenkan 1.
- Anna Marie Diagne, *Le marquage de la focalisation en soninké*, Mandenkan 44.
- Ousmane Moussa Diagana, *Dictionnaire soninké-français (Mauritanie)*, Karthala, 2011.
- Marianne Hagg, *O nan sefe sooninken do faransen ŋa*, SIL Mali, 2016.
- B. S. Dramé & M. Hagg, *Guide d'écriture de la langue soninké*, SIL Mali / DNENF-LN, 2020.

**Citation du projet** :

> noah-medra (ORCID 0009-0003-6018-9802), « snk_engine — soninké : structure de la
> langue, moteur de conjugaison et corpus parallèle », 2026.
> https://github.com/oscarmedra/snk_engine — CC BY 4.0
