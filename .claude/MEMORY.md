***À TENIR SOIGNEUSEMENT À JOUR***

# Mémoire projet — Carnets de chant

## Objectif
Construire cahiers de chant (songbooks) pour publication papier via KDP (Kindle Direct Publishing, Amazon).

## Contenu
- Source actuelle : à créer.
- 50 chansons par carnet.
- Majoritairement paroles + accords.
- Tablatures/partitions : rares, sous forme d'images ("bouts de musique") insérées parmi les paroles — pas page entière.

## Format
- Sortie PDF, format paysage envisagé (à définir précisément).
- Trim size KDP : à définir plus tard.

## Outils envisagés
- ChordPro : à installer. Souple (polices, positionnement). Docs : https://www.chordpro.org/
- InDesign : usage à confirmer, alternative envisagée.

## Décisions en attente
- Trim size KDP exact.

## Décidé
- Format source : essai ChordPro.

## Projet : outil tablature simplifiée → LilyPond → SVG (ChordPro)

### Objectif
Outil traduisant syntaxe simplifiée (ex: `c4 d e f g a`) en source LilyPond, produisant un SVG intégrable dans ChordPro (via directive `{start_of_ly}`).

### Contraintes posées par Phil
1. Écriture du rythme permise.
2. Jamais de partition — tablature seule (`\new TabStaff`, pas `\new Staff`).
3. Syntaxe simplifiée proche/identique à LilyPond — `c4 d e f g a` est déjà de la syntaxe LilyPond native valide (notes + durées).
4. Case (fret) de référence à définir.

### Recherche : comment LilyPond gère le fret de référence
- `stringTunings` : accordage des cordes (`guitar-tuning` par défaut EADGBE, ou custom via `\stringTuning`).
- `minimumFret` : fret plancher pour le calcul auto (défaut 0). Cordes à vide privilégiées sauf `restrainOpenStrings = ##t`.
- Notation explicite : `note\N` (N = numéro de corde, 1 = corde la plus aiguë). Ex: `c4\5 e\4 g2\3`.
- À décider ensemble : notre syntaxe simplifiée expose `\N` tel quel, ou notation propre à nous ?

### Recherche : capodastre
LilyPond n'a pas de gestion native de capo pour `TabStaff`. Existe seulement pour les diagrammes d'accords (`\fret-diagram-verbose` avec `(capo N)`, qui grise les cases avant N) — pas pour la portée tab elle-même.
Pratique communauté LilyPond : décaler `stringTunings` de N demi-tons + texte "Capo N" en markup au-dessus de la portée. Confirme l'hypothèse de Phil (texte au-dessus du début).

### Recherche : intégration ChordPro
- ChordPro n'a que 2 délégués prédéfinis : `abc` et `lilypond`. Pas de délégué custom nommé sans toucher au code Perl.
- MAIS le `"program"` du délégué `lilypond` est configurable (chemin vers exécutable custom) — voir doc config delegates.
- Donc : notre outil peut se substituer au binaire `lilypond` appelé par `{start_of_ly}`. Contrat probable : reçoit fichier en argument, sort SVG sur stdout (confirmé pour délégué `abc`, très probable mais pas vérifié ligne à ligne pour `ly`).
- Conséquence : pas besoin de modifier le code Perl de ChordPro pour intégrer l'outil.

### Techno (avis demandé à Claude)
- Choix chez Phil, à égalité : Ruby / JavaScript.
- Avis Claude (donné car demandé explicitement) : Ruby — parsing texte/DSL concis, shell-out simple vers `lilypond` (`` `lilypond ...` `` ou `system`), pas besoin d'écosystème JS pour un outil CLI local.
- Perl (langage de ChordPro) : Claude n'a pas lu le code source, seulement la doc. Jugé non nécessaire ici puisque l'intégration passerait par substitution de binaire, pas par modification du Perl — à confirmer en lisant le source si le besoin apparaît.

### Motivation de Phil (précision)
Pas une question de "besoin" technique — volonté de partage. Si l'outil peut profiter à d'autres guitaristes via ChordPro (open source), objectif de contribuer, pas juste usage perso.

### Recherche : contribuer nativement au Perl de ChordPro — état des lieux GitHub
- Mainteneur quasi unique : `sciurius` (Johan Vromans), seul collaborateur actif visible sur les issues consultées.
- PR #120 (2020, "Tablature mostly works now") : concernait la tab ASCII façon Chordii/crd (texte brut à motifs), pas une notation musicale rendue. Non mergée telle quelle — fonctionnalité de détection auto crd→cho absorbée autrement par le mainteneur.
- Issue #278 (2023, "tab à droite des paroles/accords") : demande proche en esprit. Réponse de sciurius : pas de colonnes synchronisées natives (juge ça difficilement implémentable proprement), solution retenue = `{image anchor=line x=% scale=%}` pointant vers un `{start_of_abc}`/`{start_of_ly}` — donc toujours le même principe : délégation à outil externe + image ancrée, jamais de moteur de notation natif en Perl.
- Constat : pattern architectural constant chez le mainteneur = déléguer la notation musicale à des outils externes (abc2svg, lilypond) plutôt que la coder en dur dans ChordPro.

### Conséquence pour la question de Phil
Fait, pas jugement : partager l'outil ne demande pas forcément d'écrire du Perl ni de patcher le core. Le chemin `program` du délégué `lilypond` déjà configurable permet de publier l'outil comme composant externe autonome (Ruby/JS + doc de config), utilisable par toute la communauté ChordPro sans modifier leur code.
Écrire un vrai patch Perl pour intégration native reste possible mais irait à contre-courant du pattern observé chez le mainteneur, et dépendrait de son acceptation (un seul mainteneur actif identifié).

### Recherche : mécanique exacte des délégués (lu dans le source Perl, `lib/ChordPro/Delegate/`)
- `ABC.pm` / `Lilypond.pm` : contenu de l'environnement écrit dans un fichier temp, exécutable externe appelé via `IPC::Run3`, SVG résultat récupéré et embarqué.
- `Lilypond.pm` : `delegates.ly.program` configurable (présent en stable **R6.101.0**, confirmé Changes.txt) — MAIS args figés en dur : `-dno-point-and-click --svg --silent -o <base> <fichier.ly>`, résultat attendu `<base>.cropped.svg`. Le contenu utilisateur est écrit tel quel dans ce `.ly` (« Copy. We assume the user knows how to write LilyPond »).
- `Program.pm` : délégué générique (issue #521), permet de déclarer N'IMPORTE QUEL programme pour N'IMPORTE QUELLE directive `{start_of_XXX}` via config JSON seule (`program`, `args`, `input: stdin/argfile`, `result: stdout/fichier`, `preprocess`) — zéro Perl à écrire. **Existe seulement sur `master`/dev, absent de la release stable R6.101.0.** Marqué EXPERIMENTAL par le mainteneur ; bug non résolu rencontré par un testeur sur le fil #521.
- Trouvaille : `{start_of_tab}`/`{sot}`…`{end_of_tab}`/`{eot}` sont déjà des directives NATIVES de ChordPro (actuellement bloc texte ASCII verbatim). Le source (`Song.pm` ~L.628) suggère qu'un `delegates.tab` déclaré en config routerait ce même contenu vers le mécanisme delegate (image) au lieu du rendu texte littéral. Non testé en pratique.

### Deux voies d'intégration Ruby possibles
1. **Stable (dispo aujourd'hui)** : `delegates.ly.program` → notre script Ruby, qui mime le contrat CLI de `lilypond` (accepte les mêmes flags, lit le fichier source contenant NOTRE syntaxe simplifiée, traduit en vrai LilyPond, appelle le vrai `lilypond`, dépose `<base>.cropped.svg`).
2. **Expérimentale (master/dev uniquement)** : délégué `Program`, potentiellement sur `delegates.tab` pour réutiliser la directive native `{start_of_tab}`. Plus ergonomique (stdin direct) mais nécessite ChordPro en version dev, encore instable.

### Décidé (suite)
- Techno : Ruby.
- Capodastre : indication texte "Capo : 4e" au-dessus de la tablature, à la place du tempo.
- Partage : pas de patch Perl. Outil externe uniquement.

### Objectif — priorités
1. **Principal** : outil Ruby autonome, syntaxe simplifiée (= syntaxe LilyPond) → appelle `lilypond` → produit un fichier SVG.
2. **Intégration ChordPro = triviale** : directive native `{image: src="fichier.svg"}`, indépendante de tout délégué. Suffit.
3. **Bonus non prioritaire, pour plus tard** : automatiser davantage via le mécanisme délégué de ChordPro (détourner `ly`, ou mécanisme générique `Program` encore en dev chez eux). Pas nécessaire pour démarrer.

### Tout décidé — prêt à démarrer
- Techno : Ruby.
- Capodastre : texte "Capo : 4e" au-dessus, à la place du tempo.
- Partage : pas de patch Perl, outil externe uniquement.
- Rythme : syntaxe LilyPond native (durées `4`, `8`, etc.).
- Jamais de partition, tab seule (`\new TabStaff`).
- Dépôt git : Phil l'initie lui-même ici (Claude n'écrit jamais en git).

### Syntaxe d'entrée : format corde/case — CORRIGÉ
Objectif : accessible à qui ne lit pas la musique. Numérotation standard tab : 1 = corde aiguë, 6 = corde grave.

**Format retenu (correctif de Phil, remplace l'essai précédent `<corde>/<case>:<durée>`)** :
```
<corde>:<case><durée>-jeu^/_doigté
```
Élément par élément à clarifier ensemble (noté tel que donné, pas encore désambiguïsé) :
- `<corde>:<case>` — corde puis case, séparées par `:`.
- `<durée>` — accolée directement après la case (délimiteur exact entre case et durée à préciser, ex. cas case à 2 chiffres comme 12).
- `-jeu` — indicateur de technique de jeu après un tiret.
- `^` / `_` — **corrigé** : convention native LilyPond pour la direction d'une articulation/markup — `^` force au-dessus de la portée, `_` force en dessous (`-` = direction par défaut). Pas hammer-on/pull-off.
- `/doigté` — doigté après un slash.
Algo général inchangé : `corde/case` → pitch réelle via `stringTunings`, émission interne LilyPond `pitch\corde` (le `\corde` verrouille la corde).

**Ajout de Phil** : double format d'entrée possible, au choix via option — corde/case (ci-dessus) OU notes classiques (`c4 d e f`).
- Option retenue : `-n` / `--notes` pour basculer en entrée par notes.

Parseur sérieux requis dès le départ pour : accords (`<...>` LilyPond), hammer-on/pull-off, doigtés, silences, barres de mesure. À concevoir ensemble au fur et à mesure — pas un pass-through basique.

### Interface CLI
1. Nom de l'exécutable : `tabulator` (fichier `tabulator.rb`).
2. `tabulator [options] [fichier]` — fichier en argument, ou stdin si absent.
3. `-e CODE` — code brut en argument (comme `ruby -e`), au lieu d'un fichier.
4. `-o FICHIER` — sortie SVG (sinon stdout).
5. `-n` / `--notes` — entrée par notes classiques au lieu de corde/case.
