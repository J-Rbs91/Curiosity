# Journal de la routine nocturne

Une entrée par nuit, la plus récente en tête. Ce fichier existe pour qu'une nuit sache en un
coup d'œil ce que la précédente a fait, sur quelle branche elle l'a laissé, et par quel bout
reprendre. **Les scripts priment sur ce fichier** : il dit ce qui a été tenté et pourquoi, ils
disent ce qui est.

## Passage d'audit — 2026-11-15

`ROUTINE_PASS_WITH_BLOCKED_SOURCES`. Lot de 3 cartes jamais auditées, toutes `REVISE` : 2 publiées, 1 refusée à la revue.

- **Contexte.** La chaîne v2 (knowledge records, `corpus:knowledge`) n'existe que sur `origin/feat/content-pipeline-v2`, sans PR ouverte ; `main` ne porte que le protocole d'audit v4. Cette passe a donc suivi le protocole de `main` et n'a migré aucun concept vers v2. Le serveur MCP documentaire était `CONNECTION_CLOSED` : aucune acquisition n'a été tentée, aucune source nouvelle n'a été ouverte.
- `cause-de-hasard-et-cause-assignable` : gates 44/48, 54/55, **57/57**, revue ACCEPT, publiée. Texte lecteur plus court.
- `classement-par-valeurs-compensatrices` : INVALID puis **63/63**, revue ACCEPT, publiée.
- `classement-multicritere-electre` : gates INVALID (12 échecs réels), 67/69, 66/66 ; **revue REJECT** (les retraits du fact-check ont laissé le lead sans problème posé et deux renvois orphelins). Restaurée par blob 9b8b3cbf. La réécriture candidate n'a pas été sauvegardée avant la restauration : erreur de manipulation de ma part, à ne pas répéter (copier le candidat sous `work/<id>/` avant tout `git cat-file`).
- **Anomalie de protocole.** Sur deux cartes, `uncited_support_signal` (lexical) a fait rendre `MAPPING_INCOMPLETE` sur un appui sans rapport avec le claim (« réflexe psychogalvanique » pour « réflexe » ; numérotation des notes pour « notes »). Les claims étaient réellement sans appui, donc le résultat net est juste, mais le motif de l'INVALID était faux. Pas de remapping : aucun appui pertinent n'était constatable. Un correcteur a aussi fait un `git stash` en plein lot ; rien n'a été perdu (SHA vérifiés contre les packs).
- **Observation.** Le même schéma que le 12 novembre : une réécriture qui grossit (+8 % ici) échoue sur ses ajouts, et la correction par retrait abîme le lead. Les deux cartes publiées sont celles dont le texte a diminué ou peu grossi.
- Contrôles : validate 140 / 136 / 0 erreur · `npm test` 575/575 · lint propre · projection idempotente, ne touchant que deux cartes · `tsc` : 4 erreurs `PageProps`/`LayoutProps` préexistantes (identiques sans ce lot).

## Passage d'audit — 2026-11-12

`ROUTINE_PASS_WITH_BLOCKED_SOURCES`. Lot de 3 cartes jamais auditées, toutes `REVISE`.

- `apprentissage-comme-recherche-heuristique` : réécrite, gates 57/60 puis **64/64**, revue ACCEPT, publiée.
- `approche-axiomatique-arrow-raynaud` : gates 65/71, 61/63, 64/65 ; refusée au plafond de boucles, restaurée par SHA de blob. Le texte publié garde les défauts relevés par l'audit (citation p. 17 recousue en S3.P2) : à reprendre.
- `automatisation-centree-humain` : gates 63/74, 67/69, 68/69 ; refusée au plafond, restaurée.
- contrôles : validate 140 / 136 / 0 erreur · `npm test` 575/575 · projection ne touchant qu'une carte.
- observation : les deux refus tombent à **un seul claim** au dernier tour, sur une phrase d'interprétation ou de portée (C054, C001) ; un troisième tour de correction minimale aurait vraisemblablement abouti, mais le plafond est le protocole.

## Passage d'audit — 2026-09-30

Septième exécution. **Une carte publiée sur trois, deux refusées au plafond de boucles — et le
passage qui apprend le plus sur le dispositif lui-même.** `ROUTINE_PASS_WITH_BLOCKED_SOURCES`.

- branche      : `claude/beautiful-feynman-j6y9pf`, imposée par la session.
- lot          : **3 cartes** jamais auditées — `absorber-les-fluctuations-de-commandes`,
  `activite-empechee`, `amenagement-onereux-du-monde-exterieur`. Aucune `SKIPPED_DIRTY`.
- résultats    : **1 publiée.** `REVISE` sur les trois. `FACTCHECK_PASS` + `ACCEPT` sur
  `amenagement` ; `rewrite_rejected_factcheck` sur les deux autres, restaurées et vérifiées.
- contrôles    : validate 140 / 136 validés / 0 erreur / 114 avertissements · deepen --check 136 ·
  `npm test` **575 sur 575** · lint 0 · `next build` sans erreur · projection ne touchant qu'une carte.
- corpus       : 209 118 → **209 296 mots** (une seule carte modifiée).

La parade du chantier N a été appliquée avant toute sélection : seule PR #125 était ouverte
(dependabot, aucun fichier du corpus), donc aucune carte n'était verrouillée.

### Le fait de la nuit : le signal d'appuis non cités a deux modes de défaillance, et le second est neuf

Le 29 septembre établissait qu'un signal **muet** force le verdict vers `UNSUPPORTED` et fait couper un
texte dont la preuve est au dépôt. Ce passage établit l'exact miroir : un signal **qui parle sur une
coïncidence lexicale** fait rendre `MAPPING_INCOMPLETE`, donc `FACTCHECK_INVALID`, et renvoie à
l'artefact un claim dont le mapping était complet.

Le cas : `amenagement`, C005, phrase se terminant par « on se justifie après coup ». Le signal nommait
`SUP-42969029c34cdb55`, c'est-à-dire `$.notes[10]` — **une note de méthode sur l'étendue réellement
consultée et l'état de la couche OCR**, dont le mot « justifie » porte sur « justifie le full-text
déclaré ». Aucun rapport avec le texte lecteur.

La preuve que le mapping était complet est indépendante : un mapper frais, à qui rien n'avait été dit du
claim ni du signal, a reproduit **le texte identique et les deux mêmes appuis**, et n'a rattaché cet
appui à aucun de ses 72 claims. Le claim est `SUPPORTED` au tour 3, sur ses appuis d'origine.

Un remapping dépensé pour rien. **Parade sans code : lire le contenu de l'appui nommé avant de
remapper.** C'est une lecture, elle est gratuite.

Les deux modes ont une seule cause, et c'est la troisième fois que le dépôt s'y heurte après le balayage
des titres par rareté du 28 septembre et le détecteur de redites de Jaccard écrit puis jeté le 29 :
**la ressemblance lexicale ne mesure pas le port de proposition.**

### Ce qui a fait tomber les deux cartes, et une erreur qui est la mienne

`absorber` : trois gates, 57/61 puis 53/57 puis **60 sur 61**. Le claim fatal, `C049`, « il se reprend à
chaque période », **n'existait pas avant le tour 2** : il y a été écrit par précaution, hors des claims
refusés, sur la phrase d'un claim que le gate avait soutenu, pour retirer une échelle annuelle refusée
ailleurs. Le geste a échangé une précision non portée contre une autre, la périodicité n'ayant pour
appui qu'un libellé de table des matières.

**Le réécrivain avait signalé cet écart à la minimalité honnêtement, et je l'avais approuvé.** C'est moi
qui tenais le compte des tours restants. La leçon est contre-intuitive et elle doit vivre dans un
prompt, pas seulement ici : **dans une boucle de correction, la minimalité n'est pas une politesse
procédurale, c'est une protection.** Toucher une phrase soutenue pour la mettre à l'abri ajoute une
surface que le tour suivant peut refuser.

`activite-empechee` : trois gates, 57/63 puis 59/60 puis **64 sur 65**. Trajectoire d'une réparation qui
marche, et aucun refus du tour 3 sur une phrase corrigée. Le claim fatal, `C011`, ancre une phrase
**présente au mot près dans le texte d'origine**, que la réécriture n'avait pas touchée — vérifié sur le
blob. Son verdict est `CONFLICT` : les appuis ne sont pas muets, ils disent l'inverse.

### Le défaut du plafond de boucles, établi sur pièce

La restauration d'`activite-empechee` **remet en place la phrase jugée `CONFLICT`**, puisqu'elle est
d'origine, et perd les sept corrections des deux tours — dont un autre `CONFLICT`, deux
sur-attributions, une localisation fausse, une alternative exclusive, une fréquence de réception sans
relevé.

> Sur cette carte, le corpus est **strictement moins bon après le passage** qu'il ne l'aurait été si la
> réécriture avait été conservée avec son seul défaut connu.

Le dispositif fail-closed suppose que le texte d'origine est le refuge sûr. Ici l'origine porte la
faute, et le refuge est le lieu du défaut. La règle n'a pas été outrepassée. Elle gagnerait à distinguer
ce cas, et le test ne demande aucun jugement : **chercher le `claim_text` du claim fatal dans le blob de
référence.** S'il y est, la restauration ne répare rien et défait beaucoup.

### 22 cartes déclarent une consultation forte sans aucun dossier, et le balayage ne peut pas les voir

`sweep()` de `deepening-factcheck.mjs` saute `DOSSIER_ABSENT` avant de construire sa liste :

    if (declaration.statut === STATUTS.CORROBORE
     || declaration.statut === STATUTS.DOSSIER_ABSENT) continue;

Le compteur voit 49 déclarations `dossier-absent`, la liste n'en montre aucune. **22 cartes déclarent
`full-text` ou `partial` sans aucun dossier**, ni champ `dossier`, ni répertoire conventionnel — donc
sans qu'aucune lecture ne soit attestée. `absorber` est l'une d'elles, et c'est pourquoi son auditeur a
dû établir l'absence à la main.

Distinct, et celui-là est bien reporté : `systemographie` déclare
`corpus/dossiers/systemographie.json`, qui n'existe pas.

**Association à ne pas surcompter** : sur les 32 cartes déjà auditées, 5 des 11 en échec sont sans
dossier (45 %) contre 4 des 21 sans échec (19 %). Effectifs petits, rien n'est testé, et le mécanisme
que j'avais supposé est **faux** : les trois gates d'`absorber` ont rendu **zéro
`SOURCE_NOT_CONSULTED`**, les appuis de contenu venant des relevés de l'enregistrement à `access: n/a`.
**L'absence de dossier ne prive pas les claims d'appui : elle borne ce que la carte peut affirmer.**
C'est contre cette borne que les trois tours d'`absorber` ont buté, et c'est pourquoi cette carte est à
**instruire** et non à réécrire — le mémorandum est référencé `DTIC_AD0089515` et lu nulle part.

### Le chantier M a produit quatre cas dans ce seul lot

Avant ce passage : deux cas en plusieurs semaines. Ici **quatre**, sur deux cartes — deux titres
d'`absorber`, un titre et une phrase d'annonce du `lead` d'`amenagement`. Chacun portait précisément
l'excédent qu'un claim venait de se faire refuser dans le corps, et l'un contredisait un claim soutenu.

Les quatre ont été trouvés **par la consigne**, donnée à tous les réécrivains, et elle a payé quatre
fois sur quatre. Le défaut n'est donc pas rare, il était invisible.

**Et le mécanisme est maintenant énoncé exactement** : les locators du pack sont `lead[*]` et les
paragraphes, **jamais les titres** ; `countWords()` n'additionne pas les titres non plus. Un titre est
dans un angle mort double — aucun claim ne l'ancre donc le gate ne peut rien lui refuser, aucun compteur
ne le voit.

### Le `limits` compté dans la borne dure devient une vraie menace, à un tour près

`countWords()` additionne `lead` + paragraphes + **`limits`**, et `controlerBloc(limits, …)` pousse
`limits` dans les paragraphes que la **borne dure** mesure (`minWords: 1000`, `maxWords: 2100`). Or le
protocole d'audit écrit que le texte lecteur est `lead` + `sections`, et `readingMinutes()` exclut
`limits`. Trois définitions du même objet, dont deux se contredisent.

Sur les 136 approfondissements : total annoncé **209 296**, texte lecteur réel **≈ 181 000**, écart
**13,5 %**. Moyenne annoncée 1 539, moyenne lecteur ≈ 1 330. **Le chiffre de chaque entrée de ce journal
le porte.** Et 59 cartes sur 136 sont sous la cible de 1 300 en texte lecteur seul, quand la moyenne
annoncée laisse croire le corpus au-dessus.

Aucune carte ne franchit la borne dure — mais `activite-empechee` est à **94 mots** du plafond avec un
texte lecteur de 1 554, parce que son `limits` est passé de 249 à 452 mots en trois tours pendant que
son texte lecteur perdait 8 mots. Le mécanisme est auto-aggravant : **un audit qui fait bien son travail
fait grossir `limits`**, et `limits` compte. La première carte à franchir le plafond ne sera pas la plus
bavarde, ce sera **la mieux instruite**.

Effet déjà observable : le réécrivain d'`amenagement` a cru dépasser la fourchette visée à « 1 785 » et
a écrit avoir refusé de « payer l'écart en retirant une des nuances exigées ». Son texte lecteur faisait
1 590, dans la fourchette. **Le défaut de mesure exerce une pression à la coupe au moment précis où un
audit demande d'ajouter.** Celui-ci a résisté et l'a dit ; rien ne garantit que le prochain résiste.

### Le chantier O s'est reproduit, en pire, et l'intégrité a été vérifiée

Le 29 septembre, un mapper avait **lu** le dump d'une autre carte. Aujourd'hui un script de travail
déposé sous `<scratchpad>/build.py` a été **écrasé** par un agent travaillant sur un autre concept :
écriture croisée, plus grave, le premier agent ayant pu continuer avec un outil qui n'était plus le sien.

L'agent l'a signalé et demandé le contrôle des deux autres cartes. Fait : les 136 fichiers sont du JSON
valide à `conceptId` cohérent, `deepen --check` passe, et le balayage de termes étrangers sur le lot
rend deux occurrences **toutes deux fausses** — « Simon » dans « Simonet, Caroly & Clot 2011 », source
réelle de la carte, et « empêche » comme verbe ordinaire. **La collision n'a touché qu'un script.**

La cause est inchangée : la consigne de préfixer les fichiers de travail vit dans `RESTE-A-FAIRE.md` et
**dans aucun prompt d'agent**. Je l'ai passée à la main à tous les agents du lot, et les scripts sont
désormais nommés correctement — mais c'est un contournement, pas une correction. Une règle d'ignore
couvre leur versionnement (`work/*/*.py|mjs|js|sh`), aucune des 32 cartes déjà traitées n'en versionnant.

### Deux observations mineures, au dossier

**Le normaliseur de citations ne replie pas tous les tirets Unicode.** `unsourcedQuotations()` replie
U+2013 et U+2014, pas U+2011 ni U+2010 ni U+2212 : une citation exacte écrite avec U+2011 ressort comme
non sourcée. Rencontré sur deux citations d'`activite-empechee`. **La direction est la bonne** — le
contrôle sur-signale au lieu de laisser passer, il est fail-closed. C'est du bruit, pas un trou.

**Aucun test n'interdit le rendu de `limits`.** L'invariant tient par construction et par deux
commentaires de `DeepeningDetail.tsx`. Les tests existants entrent au contraire *dans* `limits`, donc
aucun ne verrait une régression qui commencerait à l'afficher.

**Et une contradiction interne d'une fiche, consignée non tranchée** : `review.notes[4]`
d'`amenagement` attribue une recension à Henri Guitton là où `notes[9]` et `sources_ouvertes[2]`
donnent le même compte rendu, même revue, même pagination, même URL, à Pierre Dieterlen. Aucun claim ne
nomme le recenseur, l'antériorité de sept ans n'est pas en cause, et `limits` porte l'état exact des
trois champs pour qu'un passage futur lève le point sur l'image de la page.

### Le mapping décide de ce que le gate peut voir, cinquième et sixième observations

Sur `absorber`, le tour 2 a refusé **quatre phrases que le mapping du tour 1 n'avait pas isolées** :
elles étaient dans le texte, personne ne les avait découpées, elles étaient invisibles. Sur
`activite-empechee`, le tour 2 puis le tour 3 ont chacun refusé une phrase que les découpages
précédents n'avaient pas isolée — dont `C011`, présente depuis l'origine.

> Un `FACTCHECK_PASS` ne se prononce que sur le découpage qui l'a obtenu. **Une phrase qu'un mapping
> n'isole pas n'est pas une phrase épargnée, c'est une phrase que personne ne contrôle.**

C'est pourquoi les mappings de ce lot ont reçu la consigne de découper tout ce que le texte affirme, et
non ce dont ils pensaient qu'il tiendrait.

### Une pratique tenue tout au long, et elle a payé

**Les indices des réécrivains n'ont jamais été transmis aux mappers frais.** Deux comptes rendus
offraient des « points d'attention pour le prochain mapping » nommant les appuis à rattacher ; ils ont
été retenus, parce qu'un mapping qui reproduit les choix qu'on lui dicte ne vérifie plus rien. Seule la
consigne générale a été donnée.

**Le mapper d'`activite-empechee` a retrouvé de lui-même** l'appui en question — `$.quotation.locator`,
seul à porter « dernière phrase de la section ». Et celui d'`amenagement` a **corrigé son réécrivain** :
le texte porte 11 citations et non 6, et la chaîne verbatim passe par cinq appuis que le compte rendu ne
listait pas.

### Par quel bout reprendre

1. **Les 22 cartes sans dossier sont à instruire, pas à réécrire.** Aucune réécriture ne crée un appui,
   et 13 d'entre elles n'ont jamais été auditées : elles buteront sur la même borne. Commencer par
   `absorber` et `regle-lineaire-de-decision`, qui partagent la même source jamais lue.
2. **Faire remonter trois consignes de ce journal vers les prompts d'agents**, où elles s'appliqueraient :
   la minimalité stricte en boucle de correction, le préfixage des fichiers de travail (chantier O), et
   la lecture de l'appui nommé avant tout remapping.
3. **Décider du sort de `limits` dans les compteurs.** Le séparer du texte lecteur corrigerait d'un coup
   le chiffre du journal, la pression à la coupe et la menace de plafond. C'est une modification produit,
   laissée à décision humaine.
4. `activite-empechee` garde ses sept corrections au dossier dans `work/…/factcheck-fixes.md` : le
   prochain passage n'a pas à les retrouver, et il doit d'abord traiter `C011`, qui est un contresens du
   **texte publié**.

## Passage d'audit — 2026-09-29

Sixième exécution. **Trois cartes jamais auditées instruites, trois publiées — et le premier passage
du dépôt qui boucle un lot entier.** `ROUTINE_PASS`.

- branche      : `claude/beautiful-feynman-s3ux27`, imposée par la session.
- lot          : **3 cartes** — `attention-diffusee-et-selection`, `conscience-de-la-situation`,
  `ligne-d-approvisionnement-ignoree`. Aucune `SKIPPED_DIRTY`.
- résultats    : **3 publiées.** `REVISE` sur les trois, `FACTCHECK_PASS` sur les trois, `ACCEPT`
  sur les trois.
- contrôles    : validate 140 / 136 validés / 0 erreur / 114 avertissements · deepen --check 136 ·
  `npm test` **575 sur 575** · lint 0 · `next build` sans erreur · projection rejouée idempotente.
- corpus       : 208 545 → **209 118 mots**, moyenne 1 533 → **1 538**.

**La parade du chantier N a été appliquée et elle a servi** : PR #123 était ouverte et non
fusionnée, et les deux cartes qu'elle porte ont été écartées de la sélection avant tout travail.

### Ce que les trois cartes portaient, et ce qu'il faut ne pas surcompter

Deux défauts de fidélité réels, et un troisième qui n'en était pas un.

| carte | défaut | nature |
|---|---|---|
| `ligne-d-approvisionnement-ignoree` | concluait que l'amplification « n'est pas inscrite dans les délais ni dans la forme de la chaîne » | **la page 26 de sa propre source contredit cette phrase** |
| `attention-diffusee-et-selection` | la mise en garde sur les 16,5 % rendue à la réception syndicale | **elle appartient à l'historien qui rapporte le chiffre** |
| `conscience-de-la-situation` | « Imaginons une équipe absorbée par une panne… » | **pas une faute documentaire** — voir ci-dessous |

**Le troisième cas est une correction à mon propre compte rendu, et elle compte.** Le réécrivain a
parlé d'un « exemple inventé » dans le texte publié, et je l'ai repris tel quel, y compris dans la
notification envoyée en cours de passage. Vérification faite sur le blob antérieur, c'est faux : la
scène s'annonçait comme hypothétique, ne présentait aucun fait comme réel et n'attribuait rien à
personne. Son défaut était pédagogique — elle rejouait le `lead`. Son remplacement par l'approche de
Portland de décembre 1978, vérifiée mot à mot contre la lecture primaire, est le meilleur gain
pédagogique du lot, pas une réparation de fidélité. **Une illustration déclarée hypothétique n'est
pas un fait fabriqué**, et le décompte des défauts documentaires de ce passage ne doit pas l'inclure.

Trois autres corrections de portée sont entrées sur `conscience-de-la-situation`, toutes dans le sens
du retrait : une sur-attribution du `lead` créditant l'autrice d'avoir donné « un nom et une
structure » quand les sources n'autorisent que la définition en trois niveaux, deux affirmations de
fréquence sans appui, et une analyse d'accidents prêtée à un article de théorie.

### Le fait de la nuit : `MAPPING_INCOMPLETE` est structurellement inatteignable quand le signal est muet

Le gate a refusé `C046` de `conscience-de-la-situation`, une citation entre guillemets attribuée à
Bailly, parce qu'aucun appui fourni ne la portait. **C'était exact quant aux appuis fournis et faux
quant au dépôt** : le verbatim est dans l'enregistrement validé, `$.review.notes[2]`, avec sa page,
et le pack le ramasse sous `SUP-1f0ac5f981b34a1a`. Cet appui n'était attaché à **aucun** claim, et le
`uncited_support_signal` de `C046` était **vide**.

Le mécanisme, et il n'est pas propre à ce cas :

> **Le vérificateur ne reçoit que les appuis que le mapper a rattachés, plus le signal.** Il ne peut
> pas savoir qu'un appui existe ailleurs dans le pack. Quand le signal est muet, son verdict est donc
> structurellement forcé vers `UNSUPPORTED`, qui fait couper le texte — `MAPPING_INCOMPLETE` lui est
> inatteignable.

Et le signal est muet précisément quand l'appui omis ne partage aucun terme rare : ici « pilotes »,
« origine », « communauté scientifique » sont présents ailleurs dans le pack. Le protocole l'écrivait
en principe — « un signal vide n'atteste pas qu'un mapping est complet » — sans qu'un cas l'ait
montré. **En voici un, et il porte une citation.** C'est aussi l'explication de la perte du
26 septembre sur `C008` de `critere-de-la-retroaction`.

**Écart de protocole assumé.** La voie du remapping a été prise sur un gate dont le verdict était
`FAIL` et non `INVALID`, parce que le défaut était dans l'artefact et que la boucle de correction
aurait supprimé une matière attestée avec sa pagination. Le verdict du gate reste au dossier. La
justification exigée — « un appui nommé dont l'absence parmi les appuis du claim est constatable » —
était remplie, l'identifiant écrit avant la décision. **Le mapper frais, à qui rien n'avait été dit,
a rattaché l'appui de lui-même** : l'omission est confirmée, et la citation est restée.

Il a généralisé le geste sans qu'on le lui demande, et c'est la parade que ce cas suggère, sans
aucun code : **pour chaque citation entre guillemets, chercher activement dans le pack l'appui qui
porte ce verbatim et le rattacher.** Une citation est le seul énoncé dont on sait d'avance qu'un
appui exact doit exister quelque part. Quatre appuis de cette carte étaient seuls porteurs de leur
citation ; les quatre auraient été refusés de la même manière.

### Le partitionnement a un coût, et il a été payé

`attention-diffusee-et-selection` a rendu un bundle à 288 360 tokens estimés, donc `READY`, à 4 % du
plafond. Je l'ai partitionné quand même, par prudence contre le context rot. **Cette prudence a
acheté une incohérence** : `C005` en partition 1 et `C042` en partition 2 portaient la même
proposition, et deux vérificateurs différents ont rendu `TOO_STRONG` d'un côté, `SUPPORTED` de
l'autre. Aucun n'était en position de voir la redite, et le gate ne compare pas les claims entre eux.
Le réécrivain l'a trouvée en corrigeant autre chose.

Sa propre explication du mécanisme était fausse — il l'imputait au champ `normalized_claim`, que le
bundle ne transporte pas, vérification faite — et l'erreur a été reprise par le reviewer. Elle est
corrigée dans les deux artefacts.

**Conséquence tenue pour la suite du lot** : on ne partitionne que sur dépassement réel, et le moins
possible. Les deux autres cartes ont été vérifiées d'un bloc, et le vérificateur de
`conscience-de-la-situation` a fait ce que cette position permet — il a comparé ses propositions
redoublées et leur a donné le même verdict.

### Un instrument écrit contre ce défaut, mesuré, et jeté

L'idée était de joindre au recollement un contrôle signalant les paires de claims dont les textes se
recouvrent fortement et dont les verdicts divergent. Il a été écrit, puis essayé sur le cas même qui
l'avait motivé :

| | |
|---|---|
| `C005` | « Ce qu'on appelle ordinairement l'attention est un resserrement : on fixe une chose, on oublie le reste. » |
| `C042` | « sa faute est un resserrement sur un seul objet, c'est-à-dire ce qu'on appelle d'ordinaire être attentif. » |
| jetons communs | **3** — « appelle », « est », « resserrement » |
| recouvrement de Jaccard | **0,167**, pour un seuil de 0,60 |

**Il ne détecte pas le cas pour lequel il a été écrit.** Deux phrases peuvent affirmer la même
proposition avec un vocabulaire presque disjoint — c'est justement ce qui rend la redite difficile à
voir. Descendre le seuil à 0,167 signalerait presque toutes les paires du texte : même échec que le
balayage des titres par rareté du 28 septembre, et pour une raison voisine, la ressemblance lexicale
ne mesure pas l'identité propositionnelle. **Le contrôle a été retiré plutôt que livré** : un
instrument qui échoue sur son propre cas fondateur ferait croire le trou bouché.

### Le chantier M confirmé, et cette fois par la consigne

Le point 4 du chantier M prescrit au réécrivain de vérifier le titre quand une correction retire un
terme d'un paragraphe. **La consigne a été donnée aux trois réécrivains et elle a payé du premier
coup** : sur `conscience-de-la-situation`, le titre « Une phrase citée partout, jamais à sa source »
portait **les deux** excédents que la correction retirait du corps — l'universalité de fréquence et
l'antériorité du terme. Les laisser aurait replacé les deux affirmations dans l'angle mort du gate,
en position d'annonce. C'est le deuxième cas établi du chantier, et **le premier trouvé par la
consigne plutôt que par accident**.

### Deux outils entrés au dépôt, et un incident d'exploitation

**Le dépôt détectait `PARTITION_REQUIRED` sans savoir le résoudre.** C'est le premier bundle du dépôt
à franchir le plafond de 300 000 tokens, et la lacune se découvre en le franchissant : le protocole
exige la partition et interdit la troncature, aucun outil ne la faisait. `factcheck-partition.mjs` et
`factcheck-merge-verification.mjs` sont écrits ; le premier ne découpe que la liste des claims et
refuse avant d'écrire, le second prouve la couverture contre le claim map et non contre les
partitions. Les fichiers de partition sont dérivés et rejoignent `.gitignore`.

Le recollement a **refusé une fois, à raison** : un `verification.part3.json` d'un découpage à 62
claims survivait à un repartitionnement en deux, sur un SHA qui n'était plus le bon. Le piège est
fermé un cran plus tôt, le partitionneur refusant désormais de repartitionner tant que des verdicts
d'un découpage plus large traînent. **Ce refus-là a été essayé avant d'être livré**, contrairement à
l'instrument jeté ci-dessus.

**Et le répertoire scratchpad est partagé entre agents monoconcept.** Un mapper a signalé avoir relu
par erreur un dump d'appuis d'une autre carte. Le fait est plus large que son signalement : la racine
portait les dumps de trois cartes à la fois sous des noms génériques — `supports.txt`, `sup.txt`,
`claims.txt`, `lecture.txt`, `validated.txt`, `base.json`, `old.json`, `build.py`, `gen.py`. Aucun
`support_id` étranger n'est entré, ce qu'un contrôle établit ; **aucun contrôle ne peut établir que le
découpage n'a pas été influencé**, et l'isolation est ce que cette étape existe pour garantir. Le
mapping a été écarté et refait dans un répertoire propre à la carte. C'est le chantier O.

La leçon du 29 août — « un lot lancé en parallèle doit préfixer ses fichiers de travail par
l'identifiant de sa carte » — vit dans `RESTE-A-FAIRE.md` et **dans aucun prompt d'agent**, donc elle
ne s'applique pas. Et le cas d'aujourd'hui est plus grave que celui qui l'a produite : en août des
rédacteurs écrasaient leurs scripts, ici un agent monoconcept a lu la preuve d'une autre carte, à la
couche fact-check.

### Ce que les cycles ont coûté, et une mesure sur le mapper

| carte | cycle | claims |
|---|---|---:|
| `ligne-d-approvisionnement-ignoree` | REVISE → FAIL 65/68 → correction → **PASS 57/57** → ACCEPT | 68 → 57 |
| `conscience-de-la-situation` | REVISE → FAIL 79/85 → correction → FAIL 69/70 → remapping → **PASS 81/81** → ACCEPT | 85 → 70 → 81 |
| `attention-diffusee-et-selection` | REVISE → INVALID → remapping → FAIL 61/62 → correction → mapping écarté → remapping → **PASS 72/72** → ACCEPT | 79 → 62 → 71 → 72 |

**Deux mappings indépendants du même texte, au même SHA, ne refusent pas les mêmes phrases.** Sur
`attention-diffusee`, le découpage à 79 claims rendait 3 refus et 1 renvoi au mapping ; celui à 62
claims en rendait 1, et ce n'était aucun des trois — il refusait une phrase que le premier n'avait pas
isolée comme claim. Les trois premiers refus tenaient à des claims mal dotés que le découpage plus
large a pourvus. **Le nombre de claims ne mesure pas le texte, et un `FACTCHECK_PASS` ne se prononce
que sur le découpage qui l'a obtenu.** Cinquième point de la leçon du 26 septembre, et le plus net :
un mapping qui rate une phrase la rend invisible au gate, comme un mapping qui rate un appui la
faisait couper à tort. Le second défaut est documenté depuis le chantier K ; le premier ne l'était
pas.

## Passage d'audit — 2026-09-28

Cinquième exécution. **Aucune carte publiée, le corpus servi au lecteur est inchangé, et le
résultat qui compte est un fait de protocole : ce passage a refait, sans le savoir, le travail du
27 septembre.** `ROUTINE_PASS_WITH_BLOCKED_SOURCES`.

- branche      : `claude/beautiful-feynman-8rprst`, imposée par la session. PR #123.
- lot          : **1 carte** — `critere-de-la-retroaction`. Aucune `SKIPPED_DIRTY`.
- résultats    : **0 publiée.** La carte était **déjà instruite et refusée la veille**, ce que ce
  passage ignorait.
- contrôles    : validate 140 / 136 validés / 0 erreur · deepen --check 136 · lint 0 · `next build`
  sans erreur · projection identique à `main` après restauration.

### Le fait de la nuit : une routine qui lit `main` ne voit pas les branches ouvertes

Ce passage est parti de `origin/main`, qui ne portait pas encore PR #122. Il a donc **réimplémenté
le chantier K, refait la même reprise de `critere-de-la-retroaction` avec les deux mêmes gestes, et
rouvert le chantier des titres** — tout cela en parallèle d'une branche qui les portait déjà.

Le mécanisme est simple et il se reproduira : **le journal d'un passage vit sur la branche de ce
passage.** Rien dans le protocole ne demande de regarder ailleurs que dans les fichiers de `main`.
C'est le chantier N, et son geste de parade tient en une ligne : lister les branches ouvertes et
leurs PR au point 3 de la routine, avant de choisir un lot.

**Le travail dupliqué a été écarté à la fusion, au profit de celui de #122** : implémentation du
chantier K, artefacts de cycle, rapport de carte, protocole et prompts d'agents. C'est la version
fusionnée qui vit, et c'était la conclusion écrite d'avance dans la description de #123.

### Ce que la duplication a rapporté, et qui ne se paie pas deux fois

**Une mesure de la variance du dispositif sur une tâche identique**, que le dépôt réclamait depuis
le 26 septembre sans jamais la financer.

| | passage du 27 | passage du 28 |
|---|---|---|
| gate sur la même reprise | `FACTCHECK_PASS` **53 sur 53** | `FACTCHECK_PASS` **48 sur 48** |
| mots lecteur du candidat | 1 073 | 1 074 |
| verdict de la revue indépendante | **REJECT** | **ACCEPT** |

**Deux revues indépendantes, sur deux textes à un mot près, rendent des verdicts opposés** — sur le
maillon qui décide si un texte est publié. Et le découpage varie de 53 à 48 claims sur un même
texte, ce qui donne un quatrième point à la leçon du 26 septembre : le nombre de claims ne mesure
pas le texte.

### Pourquoi le REJECT l'emporte, et ce que cela a révélé

Pas par ancienneté. Par une règle écrite que l'une des deux revues invoque et que l'autre a
manquée : `PROTOCOLE.md` §5, « en dessous de 1 100, le texte n'a rien ajouté ». Le candidat fait
1 074 mots lecteur.

**Et le contrôle mécanique ne pouvait pas le voir.** Les bornes dures de `deepenings.mjs` sont
`minWords: 1000` et `maxWords: 2100`, et leur commentaire assume l'écart — « le protocole vise
1 300-1 700 ; ces bornes-ci laissent respirer ». **Le plancher du protocole n'est porté par aucun
code**, et sa violation dépend d'un reviewer qui pense à le vérifier. C'est à trancher : soit le
code porte le plancher, soit le protocole s'aligne, mais pas les deux chiffres.

### Le point 1 du chantier I est soldé, et lui n'est pas dupliqué

`predominance-du-conflit-sur-la-negociation` déclare désormais son dossier. Établi sur pièce :
`quotation.text` **identique à l'octet** entre la carte et
`corpus/evidence/taille-des-entreprises-et-issue-des-greves/`, même `locator` p. 43, même auteur,
et les deux `sources_ouvertes` du dossier sont ses deux sources déclarées.

Pack **56 → 96 appuis dont 39 du dossier**, les deux `access_corroboration` de `dossier-absent` à
**`corrobore`**, et les 56 appuis antérieurs survivent tous à l'identique.

Le critère qui en sort ne vaut que confronté au fichier : sur quatorze répertoires orphelins,
**deux sont nommés par une carte**, et les ouvrir les sépare — l'un déclare son appartenance,
l'autre nomme le répertoire pour dire qu'il est **un autre sujet, jamais rédigé**. Un rattachement
sur le seul nom aurait été faux une fois sur deux.

### Et le balayage des titres par rareté ne marche pas — mesuré

Chantier M, point 1. Appliquer l'instrument du chantier K aux 744 titres de section rend **199
signalements sur 744**, presque intégralement du bruit : `loger`, `prévoir`, `choisir`, `famille`.

La raison est structurelle et vaut d'être retenue : **un titre et un dossier ne sont pas écrits
dans la même langue.** Les dossiers sont une prose bibliographique dense, les titres une langue
vive. Une fréquence mesurée sur les dossiers déclare rare ce qui n'est qu'absent d'un registre.

Et le seul cas vrai y est signalé **pour une raison fausse** : `hiérarchisées`, absent du dossier
parce qu'il porte `hiérarchisation` — la forme que la correction a retenue et qui est soutenue.
Sans normalisation morphologique, l'instrument signale un terme correct. La voie la plus évidente
du chantier M est donc fermée, avec son motif.

### Une note d'exploitation, qui corrige une parade écrite

La parade du 26 septembre — « conditionner l'attente au SHA attendu et non à l'immobilité du
fichier » — **est nécessaire et ne suffit pas.** Le claim mapper a écrit son fichier au bon SHA,
puis l'a réécrit deux fois avant de rendre. La règle complète : **attendre le compte rendu de
l'agent**, et se servir du SHA pour vérifier ce qu'on a reçu, jamais pour décider qu'il a fini.

## Passage d'audit — 2026-09-27

Quatrième exécution. **Deux cartes instruites, une publiée, une refusée — et l'instrument du
chantier K est en place, mesuré sur les deux cas qui l'avaient motivé.** `ROUTINE_PASS`.

- branche      : `claude/beautiful-feynman-1yrc32`, imposée par la session. Le prompt recommande `routine/corpus-YYYY-MM-DD` ; la consigne de branche de la session est plus forte et interdit de pousser ailleurs. Poussée par commits successifs.
- lot          : **2 cartes** — `critere-de-la-retroaction` (reprise prescrite par le rapport de la veille) et `catachrese` (jamais auditée). Aucune `SKIPPED_DIRTY`. Le lot s'arrête à deux parce que chacune a demandé un cycle complet, et non pour économiser.
- sélection    : la première était la **reprise la mieux spécifiée du dépôt**, à un claim du `FACTCHECK_PASS` avec trois gestes écrits. La seconde par mesure, parmi les **108 approfondissements jamais audités** : la plus haute part de séquences de cinq mots répétées, 1,48 %, avec un dossier de 14 Ko et deux sources primaires `full-text`.
- résultats    : **1 publiée** (`catachrese`, `FACTCHECK_PASS` 68/68 puis `ACCEPT`) · **1 `rewrite_rejected`** (`critere-de-la-retroaction`, `FACTCHECK_PASS` 53/53 puis `REJECT` pédagogique, restaurée par son SHA de blob).
- contrôles    : validate 140 / 0 erreur · deepen --check 136 · **575 tests / 0 échec** (+23) · lint 0 · `next build` · projection **un seul approfondissement changé sur 136**, `concepts.generated.ts` intact, vérifiée idempotente sur deux passes.

### L'instrument du chantier K, et son calibrage est mesuré

Deux gestes, séparés à dessein, et le protocole de fact-check passe en **version 2**.

**`uncited_support_signal`**, joint par `--bundle` à chaque claim : les appuis que le mapping n'a pas
cités et dont le texte porte un terme que le pack ne présente nulle part ailleurs **et** que le
corpus ne tient pas pour général. Sans leur texte, hors du pack du mapper, hors de tout décompte du
gate. **`MAPPING_INCOMPLETE`**, un verdict qui ne juge pas le texte : le gate le range parmi les
erreurs de structure, donc `FACTCHECK_INVALID` et **aucune boucle de correction consommée**.

**Le calibrage a été réglé sur les deux claims témoins du chantier, et une variante plus stricte a
été écartée sur pièce** — deux termes partagés au lieu d'un rendrait le signal muet sur l'omission la
mieux établie du dépôt, celle de `points-de-levier`, dont le claim ne partage avec `$.hook` que le
mot « appuyer ». Le second filtre, le lexique général du corpus, a été ajouté parce que le premier ne
suffisait pas : sur une carte correctement mappée, le signal se levait 15 fois sur 58 claims, pour
« donne », « devant », « temps ». Résultat final : **1 claim signalé sur 58 là où le mapping est
complet, 5 sur 63 là où il ne l'est pas, et le témoin nommé dans les deux cas.**

**Et l'instrument a servi la nuit même.** Le mapping frais de `critere-de-la-retroaction` cite
`$.reserves[0]`, l'appui que le mapping du tour 1 avait omis et dont l'omission avait fait couper
deux exemples vrais. Sur `catachrese`, le vérificateur a examiné quatre signaux et les a **écartés**
comme coïncidences lexicales : c'est le comportement attendu d'un signal, il pose une question, il ne
prescrit rien.

### Deux consignes données pour appliquées et qui n'étaient dans aucun fichier

Le rapport du 26 septembre disait la consigne du vérificateur « portée au prompt ». **Elle n'y était
pas**, ni celle du mapper sur les charnières de discours. Les deux sont maintenant versionnées, et la
première a immédiatement tenu : les douze motifs de refus de `catachrese` disent tous « les appuis
fournis pour ce claim », jamais « aucun appui résolu ». C'est cette différence qui fait rouvrir un
mapping au lieu de couper un texte.

**Un troisième défaut du même genre, trouvé en le cherchant** : le pack honore le champ `dossier`
depuis le 26 septembre, mais l'auditeur et le réécrivain, qui lisent le dossier par eux-mêmes,
dérivaient encore son chemin de l'identifiant de la carte. Dix enregistrements sur 136 le déclarent
ailleurs. Corrigé dans les deux prompts.

### Le chantier L, et c'est le résultat le plus dérangeant de la nuit

`critere-de-la-retroaction` a obtenu **`FACTCHECK_PASS` 53 sur 53** — la carte était sortie du cycle
de la veille refusée au plafond de boucles, à un claim près. La revue indépendante a rendu `REJECT`,
pour un motif juste et vérifié : le bornage du claim survivant avait retiré l'antécédent d'un écho
resté dans le texte, la section qui portait le deuxième delta perdait 73 mots, et le texte tombait
sous le plancher de 1 100 mots que `PROTOCOLE.md` fixe en prose.

Le protocole dit de restaurer, et le texte a été restauré. **Or la version restaurée est celle que le
gate mesurait à 52 claims soutenus sur 59.** Le dépôt a remis en place sept refus documentaires pour
récupérer deux points sur deux axes pédagogiques, ce qui **inverse sa propre priorité déclarée** —
vérité documentaire avant densité pédagogique. Le protocole ne dit rien de ce cas parce qu'il ne
l'avait jamais rencontré, et il se reproduira chaque fois qu'une correction documentaire coûte de la
matière explicative, c'est-à-dire dans le cas général : `REMOVE` et `NARROW` retirent du texte par
construction.

Chantier L ouvert, avec quatre bouts par lesquels le prendre et un refus écrit : ne pas régler cela
par un troisième cycle, qui serait du magasinage de verdict déplacé d'un cran.

### Ce que `catachrese` a démontré, et qui vaut pour les 107 autres

Le soupçon portait sur la redondance. **Le dossier a fait tomber deux affirmations fausses que la
mesure ne cherchait pas**, dont une qui atteignait le lecteur : un contre-exemple nommait la
« pédale d'accélérateur » là où la lecture primaire porte « pédale de frein », et deux passages
créditaient Rabardel d'un rôle que `attribution_note` contredit explicitement.

**Les `notes` de l'enregistrement validé disaient seulement « la pédale ».** Elles ne contredisaient
rien. Un audit mené sur le seul enregistrement n'aurait pas vu la faute, et c'est la démonstration que
l'asymétrie corrigée par `PROTOCOLE.md` §3 — donner le dossier au rédacteur — coûtait quelque chose de
réel.

Cela ne dit pas que les 107 autres cartes jamais auditées portent des fautes. Cela dit que **la
première examinée en portait deux, et qu'aucun contrôle en place ne les aurait signalées.**

### Ce que ce passage laisse au suivant

1. **`critere-de-la-retroaction` a un mandat étroit et écrit** : repartir du candidat `277c278c…`, qui
   porte le `FACTCHECK_PASS`, et rendre au lecteur ce que le bornage a retiré — réinstancier la
   hiérarchisation des boucles, reconstruire l'antécédent de l'écho, remonter au-dessus de 1 100 mots
   par de la matière du pack. Ce n'est pas une boucle factuelle : le gate ne demande rien.
2. **Le chantier L demande une décision, pas un cycle de plus.** Trois réponses sont défendables et
   `AUDIT_PROTOCOL.md` §7 doit en choisir une.
3. **La variance du découpage du mapper n'est toujours pas mesurée** — point 2 de la liste du
   25 septembre. Le gate reste déterministe à mapping donné et non à texte donné, et le signal ne
   change rien à cela.
4. **107 cartes jamais auditées**, et la mesure de sélection de cette nuit est reproductible :
   `corpus/deepening-audits/` dit qui a un rapport, la part de 5-grammes répétés dit où chercher la
   redondance, et la taille du dossier dit si l'audit pourra conclure autrement que par
   `BLOCKED_SOURCE`. Prochains candidats par ce critère : `loi-de-campbell` (1,25 %, dossier 12 Ko),
   `bruit-comme-principe-d-auto-organisation` (1,16 %, 22 Ko), `valeur-comme-fait-psychologique`
   (0,91 %, 9 Ko).
5. **24 cartes sur 136 n'ont aucun fichier de preuve que le pack puisse charger.** Parmi les 28
   auditées à ce jour, les échecs de fact-check se concentrent là — 5 sur 11, contre 4 sur 17 pour
   celles qui ont un dossier. L'échantillon est trop petit pour conclure, et six cartes sans dossier
   ont pourtant obtenu `FACTCHECK_PASS` : un texte assez étroit peut être entièrement couvert par les
   champs de l'enregistrement. À reprendre quand le nombre d'auditées aura doublé.

### Une mise en garde d'exploitation, la troisième du même genre

Le journal du 26 septembre disait qu'une mesure prise en cours d'écriture est une mesure de la
version précédente. **Le corollaire opérationnel a été appliqué cette nuit et il marche** : aucun
artefact n'a été lu avant que son agent ait rendu son compte rendu, et les six agents du lot ont
tous été attendus. Le coût est du temps d'horloge, et il est moins cher qu'une conclusion fausse.

### Et une incohérence de ce fichier même, corrigée ici

**L'entrée du 26 septembre était écrite à la fin du fichier**, après les quinze passages
d'instruction, quand la première ligne de ce journal dit « la plus récente en tête ». Une entrée
qu'on ne trouve pas est une entrée qui n'existe pas pour la nuit suivante : celle-ci a failli
renuméroter son passage à partir du 25. Elle est remise à sa place chronologique, sans un mot changé.

## Passage d'audit — 2026-09-26

Troisième exécution de la routine d'audit. **Une carte instruite, aucune publiée, et le défaut
d'outillage que les deux passages précédents avaient nommé est corrigé.** Le corpus servi au
lecteur est identique à l'octet près à ce qu'il était au lever.
`ROUTINE_PASS_WITH_BLOCKED_SOURCES`.

- branche      : `claude/beautiful-feynman-nnw61g`, imposée par la session. Le prompt recommande `routine/corpus-YYYY-MM-DD` ; la consigne de branche de la session est plus forte. Poussée par commits successifs.
- lot          : **1 carte** — `critere-de-la-retroaction`. Aucune `SKIPPED_DIRTY`. Le plafond est de trois ; une seule a été prise parce que le chantier d'outillage qui la débloquait devait passer d'abord, et que le prompt autorise à n'en traiter qu'une quand la recherche est substantielle.
- sélection    : **la reprise que le passage du 25 septembre avait désignée comme la moins chère et la mieux motivée du dépôt**, et la seule dont le rejet antérieur était démontré faux.
- résultats    : **0 publiée.** 1 `rewrite_rejected_factcheck`, à **1 claim sur 58** du `FACTCHECK_PASS`.
- contrôles    : validate 140 / 136 validés / 0 erreur · `deepen --check` 136 et **208 418 mots, le chiffre exact du départ** · **552 tests / 0 échec** (9 nouveaux) · lint 0 · projection en phase et vérifiée idempotente sur deux passes.
- état final   : le deepening est revenu à son SHA de blob de départ, vérifié au `sha256sum`, et `git diff` contre l'état du lever est vide sur ce fichier.

### Le chantier J est corrigé, et c'est le résultat qui vaut le plus

Le pack de preuve dérivait le chemin du dossier du seul identifiant de la carte, alors que
`corpus/validated/<id>.json` porte un champ `dossier` que **dix cartes sur cent trente-six
déclarent ailleurs**. Le champ n'était lu nulle part. `prepare()` l'honore désormais, quand le
chemin déclaré est sous `corpus/evidence/`.

**L'option prise est celle que le dépôt s'était écrite à lui-même**, le point 4 du chantier, et non
le point 2 : la couche carte n'est pas touchée, aucun répertoire renommé, aucun champ réécrit. Les
`notes` de la carte documentaient la divergence d'identifiant **comme volontaire** — renommer
aurait effacé une décision documentée pour satisfaire un outil qui avait tort.

Mesures, et non déductions de la forme du correctif :

| | avant | après |
|---|---:|---:|
| fichiers de preuve ramassés sur cette carte | 0 | 1 |
| appuis du pack | 45, tous `validated` | **72, dont 27 du dossier** |
| `access_corroboration` de sa source primaire | `dossier-absent` | **`corrobore`** |
| cartes dont la liste de preuves change, sur 136 | — | **exactement 1** |

La dernière ligne est celle qui autorisait le commit : les 135 autres listes sont identiques, donc
les identifiants `SUP-...` de leurs packs sont stables et leurs claim maps archivés restent
valides.

**Le périmètre s'arrête avant `corpus/dossiers/`, et c'est un refus délibéré.** Les neuf autres
cartes y pointent, et ce schéma mêle à la lecture des champs rédigés par un modèle. Les charger
**ferait réussir à tort**, ce qui est le seul sens de défaut que ce dépôt n'accepte pas. La
décision documentaire n'est pas prise ; elle cesse seulement d'être silencieuse — le pack porte
`dossier_declare` avec son motif, et `--sweep` compte les dossiers non chargés.

### Ce que le rejet de septembre valait, maintenant qu'on peut le mesurer

**Il était faux sur les claims, et c'est établi, pas plausible.** Le gate du 19 septembre comptait
**23 `UNSUPPORTED`** sur un pack de 45 appuis d'où le dossier était absent. Avec les 27 appuis de
la lecture primaire chargés, le premier tour de cette nuit en compte **2**. Quinze des 34 appuis
cités viennent du fichier que le gate de septembre n'avait jamais ouvert.

### Les trois tours, et une leçon de mesure qui vaut pour tout le corpus audité

| tour | claims | soutenus | refusés | mots |
|---|---:|---:|---:|---:|
| 0, texte publié | 59 | 52 | **7** | 1 198 |
| 1 | 56 | 50 | **6** | 1 158 |
| 2 | 58 | 57 | **1** | 1 081 |

**Aucun refus corrigé n'est revenu, et pourtant le nombre de refus n'a pas chuté d'un coup.** Les
six du tour 1 et le seul du tour 2 sont des claims *différents* des précédents : un mapping frais
découpe autrement et découvre ce que le précédent n'avait pas porté. D'où la leçon, qui n'était pas
sue : **un `FACTCHECK_FAIL` ne majore pas le nombre de défauts d'un texte, il le minore.** Un
`FACTCHECK_PASS` obtenu en un tour ne dit pas qu'un texte est sans défaut ; il dit qu'un découpage
n'en a pas trouvé.

Corollaire d'exploitation : **le plafond de deux boucles est compté en tours de correction, pas en
défauts restants.** Un texte qui révèle ses défauts par couches consomme ses deux boucles sur les
deux premières et se fait refuser sur la troisième, quelle que soit sa qualité réelle. C'est le
deuxième cas de suite — `systemographie` refusée à 82 sur 83, celle-ci à 57 sur 58 — et la question
que le passage du 25 septembre avait posée sur ce plafond est maintenant posée deux fois, avec des
chiffres.

### Le défaut d'instrument trouvé cette nuit, et la perte qu'il a causée

`C008` du tour 1 a été refusé `UNSUPPORTED` au motif que « ni un thermostat ni un joueur de quilles
n'apparaissent dans aucun appui résolu ». **Le pack contenait `SUP-421445a4beb428f3`,
`$.reserves[0]` de la lecture primaire, qui porte mot pour mot « l'auteur raisonne sur un
thermostat, un autocuiseur, un réservoir de W.-C., un thermocouple, un joueur de quilles, une
fièvre ».** Aucun claim du mapping ne le citait.

**C'est le chantier K, et ce second cas est pire que le premier.** Sur `points-de-levier`, les
claims omis arrivaient avec `support_ids: []` — un examen du claim map les repérait. Ici le claim
était pourvu de deux appuis, tous deux réels, et le bon n'était pas du nombre. **Aucun compteur du
dépôt ne distingue « deux appuis cités » de « les deux bons appuis cités ».**

Et le dommage n'est pas resté théorique : la correction du tour 2 a retiré du texte deux exemples
que Paquette emploie réellement. **Aucun maillon n'est fautif à son propre niveau** — le mapper n'a
pas menti, le vérificateur a jugé juste sur ce qu'il avait, le gate a compté correctement, le
réécrivain a appliqué la seule correction prudente qui lui restait, et il a même écrit l'appui dans
son compte rendu avant de renoncer à s'en servir. C'est le dispositif entier qui a produit une
perte, par une omission que rien n'était chargé de voir.

**Une consigne en est sortie et elle est déjà appliquée** : un motif de refus doit dire de quoi il
parle. « Aucun appui résolu ne mentionne X » laisse croire à une absence du dossier quand seuls les
appuis de ce claim ont été regardés ; le vérificateur ne voit pas le dossier et ne peut donc pas
établir qu'il ne contient pas X. La formule juste est « les appuis fournis pour ce claim ne
mentionnent pas X », et la différence n'est pas cosmétique : c'est elle qui aurait fait rouvrir le
mapping au lieu de couper le texte.

### Ce que ce passage a décidé de ne pas faire, et pourquoi

**Le candidat conservé en septembre n'a pas été repris.** Il ne correspondait à aucun artefact —
son SHA était `1cc2efda…` là où le pack qui l'avait jugé portait `7d716dc2…` — et il était **22 %
plus long que le texte publié**, 1 467 mots contre 1 198, pour une correction décrite comme une
restriction de portée. Le cycle a porté sur le texte publié, parce que la question à instruire est
d'abord « ce que le lecteur voit est-il couvert ? » et non « ce candidat est-il meilleur ? ». Les
trois tours ont fini **117 mots plus court** que le texte publié, sans un mot ajouté qui ne soit
adossé au pack.

**Les onze répertoires orphelins n'ont pas été rattachés**, bien que la mesure en désigne trois qui
visent une carte sans aucun dossier. Le rapprochement est fort — `carte-de-controle` et
`controle-maximum` lisent Shewhart 1931 en `full-text`, l'édition et le LCCN exacts de
`trois-sigmas-arbitrage-de-cout` et `cause-de-hasard-et-cause-assignable` ;
`taille-des-entreprises-et-issue-des-greves` lit les deux sources déclarées de
`predominance-du-conflit-sur-la-negociation`. Mais **lire la même œuvre au même niveau ne fait pas
d'un répertoire le dossier d'une carte** : les onze portent un `id` interne égal à leur nom, ce qui
les donne pour des sujets lus pour eux-mêmes. La question qui reste est plus étroite que l'œuvre —
la lecture couvre-t-elle le passage que la carte utilise ? — et elle se répond en ouvrant le
fichier. Rattacher sur la concordance d'œuvre serait exactement ce que le résolveur refuse de faire
pour `corpus/dossiers/`.

### Ce que ce passage laisse au suivant

1. **`critere-de-la-retroaction` est à un claim de passer**, et sa reprise tient en trois gestes
   écrits dans son rapport : borner `C038`, restituer le thermostat et le joueur de quilles, puis
   repartir de `PREPARE`. Le candidat à 57 sur 58 est conservé.
2. **`predominance-du-conflit-sur-la-negociation` est la reprise la mieux motivée du dépôt** :
   un seul répertoire candidat, qui porte ses deux sources déclarées aux niveaux qu'elle annonce.
   L'œuvre concorde ; il reste à établir le passage. Et la conclusion du 25 septembre sur
   `trois-sigmas` — « ils demandent une lecture primaire que le dépôt n'a pas » — est à réexaminer :
   le dépôt porte 33 Ko de lecture `full-text` de l'œuvre exacte, sous deux noms qui ne sont pas
   celui de la carte.
3. **Le plafond de boucles, pour la deuxième fois.** Deux cartes de suite refusées à un claim près.
   Le comptage en tours plutôt qu'en défauts restants est maintenant documenté avec des chiffres.
4. **Chantier K, deux pistes écrites avec leur risque** : un signal d'appuis non cités joint au
   bundle du vérificateur — jamais au pack du mapper, jamais compté par le gate —, et un verdict
   `MAPPING_INCOMPLETE` qui ferait échouer le gate en `FACTCHECK_INVALID`, donc **sans consommer de
   boucle de correction**, puisque ce n'est pas le texte qui est en cause.
5. **Le champ `dossier` est une chaîne, pas un tableau.** Une carte ne peut déclarer qu'un seul
   dossier hors convention. Le résolveur charge ce répertoire entier, ce qui suffit aux onze cas
   connus, mais les deux cartes Shewhart demanderaient un arbitrage ou un changement de schéma.

### Une mise en garde d'exploitation, qui confirme celle du 25 septembre

**Les six agents de ce lot ont tous attendu avant d'écrire**, et il a fallu le demander deux fois.
La parade documentée marche. Mais une deuxième s'ajoute : **une attente mesurée sur la seule date
de modification d'un fichier ne distingue pas « l'agent a fini » de « l'agent n'a pas commencé ».**
Un premier guet a rendu « stable » un artefact qui était encore celui du cycle précédent. La parade
est de conditionner l'attente au **SHA attendu** et non à l'immobilité du fichier.

---

## Passage d'audit — 2026-09-25

Deuxième exécution de la routine d'audit. **Trois cartes instruites, aucune publiée, et deux
défauts d'outillage trouvés qui valent plus que le lot.** `ROUTINE_PASS_WITH_BLOCKED_SOURCES`.

- branche      : `claude/beautiful-feynman-0svfjr`, imposée par la session. Le prompt de la routine recommande `routine/corpus-YYYY-MM-DD` ; la consigne de branche de la session est plus forte et interdit de pousser ailleurs. Poussée par commits successifs, 38 au total.
- lot          : **3 cartes** — `points-de-levier`, `systemographie`, `trois-sigmas-arbitrage-de-cout`. Aucune `SKIPPED_DIRTY`.
- sélection    : les trois **plus mauvais cas documentaires du corpus**, choisis sur un critère mesuré et non sur la longueur — les cartes sans aucun fichier de dossier ramassable par le pack. Il y en a **25 sur 136**.
- audit        : **3 `REVISE` sur 3.** Fidélité documentaire 1/4, 3/4, 3/4.
- résultats    : **0 publiée.** 2 `rewrite_rejected_factcheck` (`points-de-levier` 41/45 au plafond, `systemographie` 82/83 au plafond) · 1 `rewrite_rejected` (`trois-sigmas`, **`FACTCHECK_PASS` 59/59 puis `REJECT` de la revue pédagogique**).
- contrôles    : validate 140 / 0 erreur · deepen --check 136 et **208 418 mots, le chiffre exact du départ** · **544 tests / 0 échec** · lint 0 · projection en phase et **vérifiée idempotente sur deux passes**.
- état final   : les trois cartes sont revenues à leur SHA de blob de départ, vérifié au `sha256sum`. **Aucun approfondissement n'est modifié, rien n'est projeté.** Le corpus servi au lecteur est identique à l'octet près à ce qu'il était au lever.

### Les deux défauts d'outillage, et ce sont les vrais résultats de la nuit

**Chantier J — le pack résout le dossier par l'identifiant de la carte.** Douze répertoires de
`corpus/evidence/` ne portent le nom d'aucune carte : **186 Ko de lectures primaires qu'aucun gate
n'a jamais ouvertes**. Un cas est prouvé par la carte elle-même — `critere-de-la-retroaction`
déclare son dossier à `corpus/evidence/retroaction-denaturee/lecture.json`, la carte a été renommée
et son répertoire non — et son rejet en `FACTCHECK_FAIL` **est faux sur des claims nommés** : trois
motifs de refus portent sur une matière que le fichier inatteignable contient mot pour mot.
Deux textes du dépôt en tiraient une conclusion fausse, tous deux corrigés : le point 3 de la
clôture du chantier G, qui fermait une reprise due, et le décompte des surdéclarations de
`FACTCHECK_PROTOCOL.md` §3bis, dont l'exemple Milet 1982 repose sur une prémisse fausse.

**Chantier K — le claim mapper est le seul maillon que rien ne double.** Un mapping a rendu
63 claims dont **20 sans aucun `support_id`**, l'un d'eux soutenu par un appui présent dans le pack.
Remappé sans toucher au texte : **45 claims, zéro sans appui**. `--bundle` vérifie que chaque appui
cité existe, **jamais qu'un appui existant a été cité** : une omission du mapper est donc
indiscernable, au gate, d'une absence de preuve, et fabrique un échec immérité que rien ne signale.

### Les six leçons de méthode, payées sur pièce

1. **Un cycle de correction répare des claims, pas des idées.** Sur `systemographie`, la même
   proposition non soutenue est revenue **trois fois, chaque fois plus discrètement** : comparatif
   explicite, puis caractérisation appariée sans comparatif, puis — sans un seul mot de comparaison
   — une pure asymétrie de traitement, un « donc » qui traite une exigence comme satisfaite par une
   condition légère là où l'autre reçoit un balayage explicite. La deuxième forme avait échappé au
   premier retrait **parce qu'aucun claim ne la portait**.
2. **Le gate ne contrôle ni le titre ni le `hook`.** Relevé par la revue de `trois-sigmas` : le
   texte a cessé de relier `t` à une unité, si bien que « le lecteur ne peut faire l'identification
   que par le titre, seul endroit que le fact-check ne contrôle pas ». Un texte peut donc passer le
   fact-check en retirant ce que son propre titre promet.
3. **`MARK_AS_INTERPRETATION` ne crée pas l'appui qui manque.** `C052` de `systemographie` portait
   déjà son « On peut comprendre le reproche ainsi : » et a été refusé quand même.
4. **Un bornage insuffisant ne se distingue pas d'un bornage suffisant dans un diff.** `C001` de
   `points-de-levier` a été borné au tour 1 et refusé de nouveau au tour 2 pour le même motif. La
   parade est la consigne au vérificateur : ne créditer aucun claim de l'effort qui l'a produit.
5. **Un `TOO_STRONG` dont l'excédent est toute la phrase se retire, il ne se borne pas.** Borné,
   `C030` n'aurait laissé qu'une redite d'un claim soutenu du même paragraphe : la correction
   factuelle aurait satisfait le gate en fabriquant une redondance pédagogique.
6. **Un artefact de réécriture n'est valide que pour le SHA sur lequel il a été écrit.** Le
   `rewrite.md` de `trois-sigmas` décrivait encore, à la revue, des paragraphes disparus depuis deux
   boucles. Le protocole horodate les packs et les gates, pas les comptes rendus.

### Deux mises en garde d'exploitation

**Quinze agents sur quinze ont attendu une quinzaine de minutes avant d'écrire quoi que ce soit**,
et il a fallu le leur demander à chaque fois. Le dépôt connaissait le symptôme sur deux agents d'un
lot ; c'est général. La parade qui marche est de surveiller le répertoire de travail et d'envoyer un
« écris maintenant », pas d'attendre la notification.

**Un artefact ne se mesure pas avant que son agent ait rendu.** Une mesure prise en cours d'écriture
est une mesure de la version précédente, et rien ne l'annonce comme telle : elle a failli faire
retirer le chantier K sur un faux constat de concordance. Le contrôle déterministe, lui, l'attrape —
`--bundle` a refusé un claim map périmé avec « candidate_sha256 ne correspond pas au pack ». **La
parade n'est pas de mesurer mieux, c'est de laisser le script juger.**

### Ce que ce passage laisse au suivant

1. **`critere-de-la-retroaction` est la reprise la moins chère et la mieux motivée du dépôt** : sa
   carte nomme son dossier, le fichier existe, l'article est le même, et son rejet est faux. La
   réparation est un geste de la couche carte.
2. **Les onze autres répertoires orphelins se confrontent un par un.** Trois natures à distinguer —
   dossier d'une carte renommée, lecture d'un sujet jamais carté, lecture d'une source qu'une carte
   déclare sans que ce soit son dossier. **Seule la première autorise un renommage.**
3. **Le plafond de deux boucles mérite d'être rouvert, et `systemographie` est le cas.** Refusée à
   82 claims sur 83, pour un seul « donc ». Un tour de plus aurait très probablement suffi.
4. **Les candidats refusés sont conservés et réutilisables**, sous `work/<id>/candidate-rejected-*.json`.
   Celui de `trois-sigmas` porte un `FACTCHECK_PASS` valide ; la revue recommande un nouveau
   diagnostic conservant les acquis du cycle plutôt qu'un redémarrage de la base.
5. **Ne pas relancer ces trois cartes sans dossier.** Les claims qui restent ne se bornent pas : ils
   demandent une lecture primaire que le dépôt n'a pas. Trois passes l'ont établi sur chacune.

## Passage d'audit — 2026-09-24

Première exécution de la routine d'audit du corpus, distincte des quinze passages d'instruction
qui précèdent. Elle ne crée aucune carte : elle fait migrer les approfondissements hérités vers
la chaîne de preuve v2 (`AUDIT -> CLAIM MAP -> BUNDLE -> VERIFY -> GATE -> REVIEW`).

- branche      : `claude/beautiful-feynman-cgh2iq`, imposée par la session. Poussée par commits successifs tout au long du passage, jamais en un seul à la clôture.
- lot          : **3 cartes** — `nasa-tlx`, `heuristiques-de-jugement`, `impossibilite-de-l-agregation-des-preferences`. Aucune `SKIPPED_DIRTY`.
- audit        : **3 REVISE sur 3.** Aucun `PASS`, aucun `REWRITE`, aucun `BLOCKED_SOURCE`.
- résultats    : **2 `rewritten` + `FACTCHECK_PASS` + `ACCEPT`** (`nasa-tlx` 79/79, `impossibilite-agregation` 69/69) · **1 `rewrite_rejected_factcheck`** (`heuristiques-de-jugement`, refusée au plafond de deux boucles, restaurée par son SHA de blob).
- contrôles    : validate 140 enregistrements / 0 erreur · deepen --check 136 · **527 tests / 0 échec** · lint 0 · projection **vérifiée idempotente**, et son diff remonté hunk par hunk à son `conceptId` ne touche que les deux cartes acceptées.
- reste        : **115 approfondissements stale** sur 136 au compte d'origine, et **122 au compte corrigé** (voir plus bas).

### Ce que la sélection a appris, et qui sert au prochain lot

**La longueur ne dit rien.** Les 118 approfondissements non audités tiennent tous entre 1 081 et
1 540 mots, moyenne 1 304 : ils ont été écrits sur gabarit, et l'écart de longueur ne renseigne
ni sur la densité ni sur la solidité documentaire. Une première tentative de sélection par la
longueur a été abandonnée pour cette raison.

**Le ratio mots / sources, lui, dit quelque chose.** Le lot a été choisi sur le taux de sources
`metadata-only` : trois cartes à 67 % (2 sources sur 3), autour de 1 400 mots. **Les trois sont
revenues `REVISE` du premier coup.** C'est un signal à réutiliser tel quel : 65 cartes stale
portent au moins une source `metadata-only`, et onze sont encore à 67 %.

### Le défaut de sélection trouvé à la clôture, et corrigé

**Une carte refusée devenait invisible à `--stale`.** Le refus au plafond restaure le deepening
dans son état d'origine ; son SHA redevient donc celui qu'enregistre son propre rapport, et les
quatre conditions de stale-ness étaient toutes fausses. La carte passait pour à jour alors que
son rapport disait `rewrite_rejected_factcheck`.

**Le comptage a révélé que ce n'était pas un cas isolé.** Six cartes des passages précédents
étaient déjà dans cet état : `asservissement-des-activites-hors-travail`,
`cinq-dimensions-de-l-emploi`, `critere-de-la-retroaction`, `force-du-besoin-de-developpement`,
`inertie-structurelle-et-selection`, `predominance-du-conflit-sur-la-negociation`. Cinq en
`rewrite_rejected_factcheck`, une en `rewrite_rejected` après `REJECT` du reviewer. Avec
`heuristiques-de-jugement`, **sept des vingt et une cartes réputées auditées étaient en réalité
des refus non réparés, et aucune n'aurait jamais été resélectionnée.**

**Le dispositif perdait ses échecs en silence**, et il les perdait d'autant mieux qu'ils
laissaient une trace d'apparence complète. La condition manquante est ajoutée à
`.claude/commands/corpus-deepening-audit.md` §1 : un rapport portant `rewrite_rejected*` ou un
`factcheck_verdict` en échec rend la carte stale. Le compte passe de 115 à 122.

**Un rapport de refus n'atteste pas qu'une carte est traitée.** Il atteste qu'elle a été
instruite, que la réparation a échoué, et que ce qui reste à réparer est écrit.

### Ce que les gates ont appris sur le corpus hérité

Sur les trois cartes, **221 claims au premier tour, 12 refusés**. Aucun refus n'était formel ;
tous portaient sur la portée d'une affirmation. Trois familles reviennent :

1. **possibilité rendue comme nécessité** — quatre refus sur `nasa-tlx` seule, à quatre endroits, dont deux passés inaperçus au premier tour ;
2. **inférence de rédaction présentée comme constat** — cinq des sept refus de `impossibilite-agregation`, dont un axiome rendu comme un fait empirique sur les personnes ;
3. **négatif global non prouvé** — le refus qui a fait échouer `heuristiques-de-jugement` au plafond : l'absence de mention dans les supports ne vaut pas preuve d'absence.

**Un texte devient plus faux en devenant plus pédagogique lorsque la pédagogie invente son
appui** : les deux premiers refus de `nasa-tlx` portaient sur de la matière que la révision
venait d'ajouter pour combler un manque pédagogique réel.

**Un second tour de gate n'est pas une formalité.** Il a refusé sur `nasa-tlx` deux claims qui
étaient déjà là et que la première lecture aveugle avait laissés passer. Règle 6 du dépôt.

### Infrastructure

**Le serveur MCP `documentary` est réparé, et le diagnostic porté dix nuits était faux.** Rien ne
clochait dans le serveur : `node_modules` n'est jamais installé dans un conteneur recréé à neuf,
et le serveur mourait en important `@modelcontextprotocol/sdk`, ce que le harnais rapporte comme
`CONNECTION_CLOSED`. Après `npm ci`, il répond à `initialize` du premier coup. Parade :
`.claude/hooks/session-start.sh`, hook `SessionStart` **synchrone** — en asynchrone
l'installation courrait contre le lancement du serveur. **Elle ne vaut qu'une fois fusionnée sur
la branche par défaut, et elle n'agit pas sur la session qui l'écrit.** Cause et mesures :
`scripts/mcp/README.md`. La leçon de méthode vaut plus que le correctif : dix nuits ont mesuré le
symptôme sous une règle qui l'interdisait d'aller plus loin, et aucune n'a lancé le serveur à la
main pour lire son erreur.

**`Task` reste non exposé à `corpus-orchestrator`** : la session a orchestré elle-même par
l'outil `Agent`, comme aux passages 10 à 15.

**Collision de scratchpad entre agents parallèles, constatée sur pièce.** Deux mappers lancés
ensemble partagent le répertoire temporaire de session ; le script de l'un, nommé banalement, a
été écrasé par celui de l'autre, et sa relance a écrit vers le claim-map d'un autre concept. Les
artefacts ont été vérifiés intacts, et **ce qui a protégé le lot est la validation mécanique du
bundle**, qui recoupe `claim_text` contre les offsets réels : un artefact croisé n'y survit pas.
La règle consignée jusqu'ici ne couvrait que les fichiers du dépôt, pas les fichiers temporaires
que les agents se nomment eux-mêmes. **Parade tenue ensuite : préfixer le script temporaire par
le `conceptId`**, et ne pas lancer deux agents de même rôle en parallèle.

- le prochain passage prend : **les sept refus non réparés d'abord**, maintenant qu'ils sont de nouveau visibles, puis les cartes à fort taux de `metadata-only`. `heuristiques-de-jugement` garde en clair, dans sa trace, la négation héritée d'un OCR corrompu et le claim adossé à une source `metadata-only` : la réécriture les avait corrigés, la restauration les a ramenés.

## Passage 15/15 — 2026-09-08

- branche      : **`claude/zen-johnson-pazrfr`, imposée par la session, pas `main`.** Elle partait exactement d'`origin/main`, à `1995fbc`, qui porte la fusion de la pull request [#100](https://github.com/J-Rbs91/Curiosity/pull/100) du passage 14 : **le travail des passages 07 à 14 est donc bien dans `main`**, vérifié au lever par `git rev-list --left-right --count origin/main...HEAD`, qui rend `0 0`. La parade du passage 12 a été appliquée : `git fetch origin main`, une seule référence, jamais deux refspecs dans le même appel. Le travail de la nuit est poussé sur cette branche, **par commits successifs tout au long de la nuit plutôt qu'en un seul à la clôture**, ce qui est nouveau et ce qui a servi : voir la section sur le dispositif. **Pull request [#101](https://github.com/J-Rbs91/Curiosity/pull/101) vers `main`, ouverte à la clôture, trente-quatre commits. Tant qu'elle n'est pas fusionnée, le travail du passage 15 n'est pas dans `main`, et une reprise à la main doit partir de cette branche.**
- phase        : **3 (enrichissement d'un domaine), la sixième et dernière de la routine.** Condition A fausse, `corpus:audit` n'affichant aucun domaine « en cours de constitution ». Condition B fausse, `corpus:deepen` projetant 129 approfondissements pour 129 cartes au lever et sa fin de sortie ne listant rien. **La condition C décidait, et elle décidait seule.**
- domaine      : **`decision-science`**, désigné sans arbitrage, comme le passage 14 l'avait annoncé. Cinq domaines avaient un enrichissement au journal et sortaient de la rotation ; aucun des six autres n'en avait, donc le critère de repli s'appliquait et désignait **le seul domaine encore à huit cartes, `decision-science`**, contre neuf pour la théorie de la mesure, dix pour la sociologie des organisations et douze pour la cybernétique. Aucune égalité. En son sein, la priorité 1 était sans objet, les deux thèmes déclarés sans carte étant en sociologie des organisations ; la priorité 2 aussi, `queue.json` ne couvrant que ce même domaine ; **la priorité 3 commandait, les angles morts de `corpus/map/decision-science.scouting.md`**.
- validées     : **7 — `programme-comme-theorie-du-comportement`, `recherche-heuristique-contre-force-brute`, `apprentissage-comme-recherche-heuristique`, `impossibilite-de-l-agregation-des-preferences`, `independance-des-alternatives-non-pertinentes`, `approche-axiomatique-arrow-raynaud`, `mythe-de-l-outil-quantitatif`, les 7 avec citation**, toutes relues sur l'image de la page. **Cinq en `PASS` au premier tour, deux après correction.** **Le domaine passe de 8 à 15 cartes et de 2 à 4 thèmes**, et le corpus de 129 à **136 cartes**. Le plafond de huit n'est pas atteint, et c'est délibéré : une lecture s'est conclue par un refus.
- en review    : 0
- rejetées     : **1 — `incomparabilite-en-aide-multicritere`, `OUT_OF_SCOPE`**, prononcé au stade de la lecture primaire sur le précédent exact de `reciprocite`. Voir la section « La lecture qui refuse ». **Trois concepts entièrement instruits ont par ailleurs été écartés du lot** au plafond, leurs dossiers déposés.
- approfondies : **7 — les sept cartes de la nuit**, la phase 3 se terminant par les approfondissements des cartes qu'elle vient de créer. 1 525 à 1 692 mots, aucun refus de projection, aucun avertissement de citation sur les sept. `corpus:deepen` projette **136 approfondissements pour 136 cartes**, 203 687 mots, 1 498 en moyenne, **et la file est de nouveau vide à la clôture, comme elle l'était au lever**.
- contrôles    : validate 0 erreur (140 enregistrements, 136 validés, **100 avertissements, les 6 nouveaux portant tous sur l'absence de source secondaire**) · build 136 concepts · deepen 136/136 · `git diff --exit-code src/content/generated/` propre après reprojection, **projection vérifiée idempotente sur deux exécutions successives** · test 482/0 · lint 0 · audit : `Science de la décision` passe de **2 thèmes / 8 validés** à **4 thèmes / 15 validés / 0 en cours**, et la liste des thèmes sans fiche validée reste à deux, `autorite-domination` et `apprentissage-organisationnel`. Rien à drainer dans `src/content/fixtures/concepts.fixture.ts` : aucun des sept identifiants n'y a d'homonyme.
- commit       : les commits sont un par étape de la chaîne, poussés au fil de la nuit ; la branche est `claude/zen-johnson-pazrfr`.
- bloqué par   : **le serveur MCP `documentary`, en échec de connexion (`CONNECTION_CLOSED`) pour la dixième nuit consécutive**, constat fait par le harnais au lever et non sur la foi du journal. **Second blocage, de dispositif, identique à celui des passages 10 à 14** : `Task` n'est pas exposé à `corpus-orchestrator`, donc **la session a orchestré elle-même**, lançant les vingt sous-agents `corpus-*` un par un par l'outil `Agent` du harnais, sans produire elle-même aucune connaissance. **Sixième nuit de suite : c'est l'état du dispositif, pas un accident.** **Troisième blocage, d'accès, constaté sur pièce** : `apps.dtic.mil` répond 403, `www.rand.org` 403 derrière CloudFront, `journals.uchicago.edu` 403, `lccn.loc.gov` **500** sur `/marcxml` pour la seconde nuit consécutive, HathiTrust 403 Cloudflare, Harvard LibraryCloud 429, Cairn 403 derrière DataDome, l'API SRU de Gallica 403, l'API plein texte d'Internet Archive refusée par le proxy sortant, OpenAlex « Insufficient budget », Semantic Scholar 429, `mitpress.mit.edu` 403, et le dépôt Dauphine `basepub.dauphine.psl.eu` en `CONNECT tunnel failed 502`. **OpenEdition Books est inatteignable par GET simple**, étant une application JavaScript : c'est une limite d'outillage, pas un vide. Aucun n'a été contourné.
- la nuit suivante prend : **rien. C'est le quinzième et dernier passage.** Le bilan des quinze est écrit en fin de ce fichier, et il dit par quel bout reprendre à la main.

### Le serveur `documentary` a répondu une troisième fois, après la fusion

**Constaté le 8 septembre à 20h24 UTC, après la fusion de la pull request [#101](https://github.com/J-Rbs91/Curiosity/pull/101), et écrit ici parce que c'est la troisième fois et que cela fait désormais figure.** Les sept outils `mcp__documentary__*` ont été exposés à la session dans le même tour que la notification de fusion, exactement comme au passage 14, où le retour avait suivi la fusion de six minutes.

**Ils ont été essayés plutôt que crus**, comme la règle écrite au passage 14 le demande. `verify_reference` a résolu le DOI `10.3406/sciso.1996.1298`, celui de Boulaire, Landry et Martel, et a rendu `resolved: true`, `conclusive: true`, `mismatches: []`, avec **les trois auteurs dans l'ordre exact que le lecteur primaire avait relevé sur l'image du folio 87**, l'année, la revue, l'éditeur et la langue conformes, et `also_in_openalex: true`. **C'est une confirmation indépendante d'une carte publiée cette nuit, obtenue par un outil que la nuit n'a pas eu.**

**Trois clignotements, trois fois après la clôture, et jamais pendant le travail.** Le premier le 1er septembre à 06h10, le deuxième le 7 septembre à 05h33, celui-ci le 8 septembre à 20h24. **Le fait à retenir n'est pas que le serveur soit mort, c'est qu'il ne répond jamais quand un lot en a besoin**, et qu'il répond quand plus personne ne l'attend. Aucune des quinze nuits n'a pu s'appuyer dessus.

**La règle pour une reprise à la main est donc confirmée et non modifiée** : on l'essaie au lever, en un appel, et le lot se dimensionne sur ce que cet appel rend, jamais sur ce qui est écrit ici. Mais **elle gagne une précision** : un retour constaté après une clôture ne prédit rien du lever suivant, et les trois cas connus se sont tous éteints dans le tour où ils sont apparus.

### Ce que cette nuit a établi, en une phrase

La sixième et dernière nuit de phase 3 **solde les deux legs les mieux qualifiés du dépôt et les
solde positivement**, en tirant sept cartes là où la cartographie n'en promettait que deux, **et
elle déclare les deux thèmes qu'un passage antérieur avait refusés en écrivant lui-même la
condition de leur retour.**

### Les deux thèmes refusés le 23 août, et la condition écrite de leur retour

C'est le fait dominant de la nuit, et il est **rare qu'un dépôt s'écrive à lui-même la condition
de son propre déblocage.** `src/content/themes.ts` portait, depuis l'ouverture du domaine, le motif
du refus de deux thèmes : « Agréger des préférences » n'aurait porté qu'une carte, « Chercher une
solution plutôt que la calculer » reposait sur deux textes du même trio d'auteurs dont la
cartographie disait qu'un seul concept devrait sortir. Et il concluait : « les deux courants
existent, leurs textes sont ouverts et lus, et ils attendent le passage suivant plutôt qu'une page
à une carte. »

**Les deux conditions sont levées, et chacune par une pièce et non par un arbitrage.**

- **Arrow 1948 rend deux concepts au lieu d'un** : l'impossibilité, et la condition d'indépendance,
  qu'Arrow numérote « Condition 3 », nomme, et à laquelle il consacre une section entière dont un
  contrôleur a vérifié qu'elle ne porte aucune note de bas de page.
- **La réserve de doublon sur Newell, Shaw et Simon est démentie sur pièce.** Deux lecteurs
  indépendants, chacun sur son texte et sans se parler, ont conclu au même partage : 1958 pose
  l'apprentissage comme une question à laquelle une théorie devra répondre, 1960 y répond et ne
  fait que cela. **La preuve est mécanique** : « means-ends » et « problem space » ont **zéro
  occurrence** dans le texte de 1958, dont la seule formulation moyens-fins est rapportée à Selz et
  de Groot, et **la liste de références de 1960 ne cite pas l'article de 1958**.

Trois cartes pour l'un, deux pour l'autre : aucune page à une carte.

### La lecture qui refuse, et c'est le meilleur travail de la nuit

**Vincke 1991 a été lu en entier, cinq pages sur l'image, pour ne rien rendre.** Il devait pourvoir
l'incomparabilité, que la carte `classement-multicritere-electre` signale elle-même comme sa lacune
depuis le 23 août.

Le fait de structure qui décide est propre à ce genre de texte et vaudra ailleurs : **le corps de
l'article ne porte pas un seul renvoi**, sa bibliographie de vingt-deux entrées n'est jamais
appelée dans le texte, et l'astérisque de la page 147 dit « Le texte qui suit est le résumé de
l'exposé ». **Le silence d'un tel texte sur qui a dit quoi est un trait de son genre, et inférer
une paternité de ce silence aurait été l'erreur exacte que le périmètre annonce.**

Sur le concept commandé, **Vincke se démarque lui-même** : le mot n'apparaît qu'une fois, page 149,
au pluriel, dans une parenthèse et une énumération de cinq termes, et la phrase se termine par
« ont fait et font encore l'objet de nombreuses recherches ». Le repli sur la plus belle phrase du
texte, page 148, a été examiné et refusé aussi : l'absence d'optimum est la prémisse fondatrice de
l'école de Roy, et même une attribution en `ASSOCIATED_WITH` serait fausse.

**Et le refus a rendu un fait que la carte n'aurait pas rendu** : plutôt que de déclarer l'angle
mort, le lecteur est allé tester la vraie porte, et **l'incomparabilité selon Roy n'a aucune source
primaire ouverte connue**. Persée ne porte aucun texte de Roy sur le surclassement, les trois
résultats inconnus ayant été ouverts et écartés ; Roy 1974 n'a pas de DOI déposé ; le document
Lamsade n° 53 est fermé sous ses deux DOI Springer. C'est un obstacle plus dur que l'attribution,
et il n'était pas connu ce matin.

### Deux textes ouverts, et refusés pour un motif de droits

**C'est la décision la plus stricte de la nuit, et elle applique un précédent écrit du dépôt.**

Le balayage du jugement de probabilité a trouvé **ouverts** les deux articles que le périmètre
nomme et qu'aucun passage n'avait cherchés : Kahneman et Tversky 1972 sur la représentativité,
Tversky et Kahneman 1973 sur la disponibilité. `HTTP 200` tous les deux, pagination exacte, contenu
vérifié. L'un est servi par la page personnelle d'un professeur d'université, l'autre par un site
personnel sans affiliation déclarée.

**Ce sont des articles de *Cognitive Psychology*, donc Elsevier, et `RESTE-A-FAIRE.md` portait déjà
le cas tranché** : Thaler 1980, « revue Elsevier, seul miroir une page de cours, **motif de droits
et non d'accès** ». Aucune carte n'en est tirée. **L'accès a été trouvé ; l'autorisation ne l'a pas
été**, et une autorisation d'ayant droit se constate.

Le contraste avec ce que la nuit a retenu est net et vaut règle : le tiré à part de Carnegie Mellon
**porte son autorisation en clair**, `InC-NC`, sur un manifeste IIIF qui répond `200` quand la page
de notice répond `503` depuis deux nuits. **La réserve d'autorisation du 23 août est levée par une
porte que personne n'avait essayée**, et non par une indulgence.

**Le balayage a rendu en échange un fait qui ferme une piste proprement** : ces deux articles n'ont
**pas** de précurseur dans `dticarchive`, et on sait enfin pourquoi. Leurs propres notes citent des
financements NSF, NIMH et NIH, **jamais ONR ni ARPA**. Six requêtes indépendantes avaient échoué
sans explication ; l'explication est acquise, et le budget d'un passage ultérieur ne s'y perdra pas.

### L'exemplaire annoncé par une cartographie ne portait pas le texte

**C'est le défaut le plus grave que la nuit ait attrapé, et il venait du dépôt lui-même.** La
cartographie du 23 août annonçait le tiré à part de 1958 servi par les archives de Carnegie Mellon,
en écrivant que « la pagination imprimée (151 à 166) correspond exactement au contenu ».

**Le fichier fait six feuillets.** Folios 151 à 155, puis directement 166 : les folios 156 à 165
manquent, et la notice de l'item l'intitule « Proposed Anthology ». La cartographie avait lu six
pages et conclu sur seize. **Le folio 156 est celui de l'une des deux citations de la nuit.**

Le lecteur est allé ouvrir le doublon du fonds Simon, que la cartographie avait repéré **sans
jamais le télécharger** : seize folios, 151 à 166, sans lacune. Deux contrôleurs ont recompté les
folios un par un sur l'image, et l'un d'eux a rapporté un piège qui vaut d'être gardé : **`file`
annonce cinq pages pour ce PDF IIIF qui en porte seize**, de sorte qu'un contrôle qui s'y fierait
conclurait que l'exemplaire complet est le tronqué, exactement à l'envers.

### Le libellé qu'il a fallu corriger deux fois, et la réception s'est trompée au premier tour

**C'est le seul renvoi de fond de la nuit, et il faut dire qui s'est trompé.**

Le premier contrôle de `impossibilite-de-l-agregation-des-preferences` a vu juste : le libellé de la
troisième source accolait l'adresse de la deuxième édition au millésime de la première. **La
correction alors portée par la réception, c'est-à-dire par moi, attribuait la deuxième édition de
1963 à Yale University Press, et elle était fausse à son tour.**

**Le second contrôle l'a renversée sur pièces** : la deuxième édition de 1963 paraît chez John
Wiley and Sons, à New York, comme Cowles **Foundation** Monograph 12, et Yale ne reprend qu'au
quatrième tirage, en 1970. Établi sur la notice `olbp56070` de The Online Books Page et sur la
chronologie de tirages rendue par le SRU de K10plus, Wiley 1963, 1964, 1966, puis Yale 1970. **Et
il a nommé la cause générale** : un ISBN ne peut pas attester une édition antérieure à son système,
qui ne date que de 1967.

**La sortie n'a pas été de mieux étiqueter mais d'ouvrir la porte.** Le même contrôleur avait
téléchargé et vérifié le PDF de la première édition servi en accès libre par la Cowles Foundation :
la référence y résout désormais, l'ISBN est retiré, et la carte a passé son dernier tour. C'est le
geste que le §3 du workflow appelle combler le trou plutôt que changer l'étiquette.

**La leçon est sur la réception, pas sur le contrôle** : une correction dictée par un contrôleur se
recontrôle, et celle-ci a consommé le second des deux tours dont la carte disposait.

### Une attribution qui ne se lit pas sur la signature

`approche-axiomatique-arrow-raynaud` porte **Arrow et Raynaud**, qui ne sont pas les signataires de
l'article dont elle est tirée. L'article parle d'eux **à la troisième personne d'un bout à l'autre**
alors que Raynaud le cosigne.

**Ni le lecteur ni le contrôleur n'ont voulu faire reposer cela sur ce que le texte dit de
lui-même**, et c'est ce qui rend le cas exemplaire. Quatre pièces extérieures l'établissent, dont
la mention de responsabilité d'OpenLibrary tirée des MARC de la Bibliothèque du Congrès, de Harvard
et de Columbia, donc **trois catalogages indépendants**, et un tiers, un document de travail de
l'Université Laval de 1999, qui attribue à « Arrow et Raynaud (1986) » l'observation même que rend
la carte. **La vérification en sens inverse a été faite** : le RDF d'IdRef montre que les travaux
liés du cosignataire écarté ne portent ni sur Arrow, ni sur Raynaud, ni sur le multicritère.

### Une croyance du dépôt, tenue pour établie par trois constats, était fausse

`RESTE-A-FAIRE.md` portait, parmi ses pièges transversaux, que « la table des matières des actes de
1960 de Pergamon contredit ses propres folios, **constaté trois fois indépendamment** ».

**Elle ne les contredit pas.** Le folio 190 est la page d'ouverture du chapitre de P. M. Milner, et
la note de bas de page qu'on y lisait est la sienne, celle de sa subvention M-2455 du National
Institute of Mental Health. La table annonce Newell, Shaw et Simon page 153 et Milner page 190 :
**elle concorde**. La pagination du chapitre est **153-189**, et l'éditeur est Pergamon Press seul,
la mention « Spartan Books » venant vraisemblablement de la conférence de 1962.

**Ce qui a tranché n'est pas un quatrième constat de la même sorte, mais un second exemplaire d'une
autre provenance** : le tiré à part de l'éditeur au Stanford Digital Repository, trente-sept pages
numérotées 153 à 189. Un contrôleur l'a ensuite confirmé de son côté, sur un troisième exemplaire,
le rapport RAND P-1742.

**La règle qui en sort est écrite dans le fichier à la place de l'entrée fausse, parce qu'elle vaut
plus que la correction** : « constaté trois fois indépendamment » n'est pas une preuve. Trois
lecteurs peuvent hériter du même piège, et ils l'ont fait, parce qu'aucun n'avait ouvert le folio
190 pour regarder de qui était la note qu'il portait.

### Le dispositif : ce que six nuits identiques ont fini par apprendre

**Le serveur `documentary` est fermé pour la dixième nuit, et `Task` n'est pas exposé à
l'orchestrateur pour la sixième.** Ce ne sont plus des incidents, et la nuit ne les a pas
rediagnostiqués.

Deux observations neuves, en revanche, sur la façon dont une session orchestre elle-même.

**Le dépôt est écrit par plusieurs mains à la fois, et un `git add -A` global emporte le fichier
d'un agent en cours d'écriture.** C'est arrivé trois fois cette nuit, sans dommage, le contenu
étant identique. Un agent l'a signalé de lui-même dans son compte rendu. **La conséquence n'est pas
une perte mais un message de commit qui ne décrit pas ce qu'il emporte**, et deux verdicts de
contrôle sont ainsi entrés dans le dépôt sous un message qui parlait d'autre chose.

**Pousser au fil de la nuit plutôt qu'en un commit de clôture est meilleur, et c'est nouveau.** Les
quatorze passages précédents groupaient leur travail ; celui-ci a commis et poussé après chaque
étape de la chaîne. Le bénéfice n'est pas la traçabilité, qui était déjà bonne, mais **la
résistance à l'interruption** : à tout moment de la nuit, l'état poussé était un état cohérent, et
une coupure n'aurait coûté que l'étape en cours.

## Passage 14/15 — 2026-09-07

- branche      : **`claude/zen-johnson-mbwwin`, imposée par la session, pas `main`.** Elle partait exactement d'`origin/main`, à `5abcdc1`, qui porte la fusion de la pull request [#98](https://github.com/J-Rbs91/Curiosity/pull/98) du passage 13 : **le travail des passages 07 à 13 est donc bien dans `main`**, vérifié au lever par `git rev-list --left-right --count origin/main...HEAD`, qui rend `0 0`. La parade du passage 12 a été appliquée : `git fetch origin main`, une seule référence, jamais deux refspecs dans le même appel. Le travail de la nuit est poussé sur cette branche, **pull request [#99](https://github.com/J-Rbs91/Curiosity/pull/99) vers `main`, ouverte à la clôture**. **Tant qu'elle n'est pas fusionnée, la nuit suivante reprend depuis cette branche.** Aucune nuit n'a eu lieu le 6 septembre : le passage 13 date du 5, et l'écart de deux jours est un fait de calendrier, pas un travail perdu.
- phase        : **3 (enrichissement d'un domaine), la cinquième de la routine.** Condition A fausse, `corpus:audit` n'affichant aucun domaine « en cours de constitution ». Condition B fausse, `corpus:deepen` projetant 121 approfondissements pour 121 cartes au lever et sa fin de sortie ne listant rien. **La condition C décidait, et elle décidait seule.**
- domaine      : **`operations-management`**, et l'égalité annoncée par le passage 13 était réelle. Quatre domaines ont un enrichissement au journal, `behavioral-economics` le 2 septembre, `sociology-of-work` le 3, `work-psychology` le 4, `systems-thinking` le 5, et ils sortent de la rotation ; aucun des sept autres n'en a, donc le critère de repli s'applique et désigne **une égalité à huit cartes entre `operations-management` et `decision-science`**, que l'ordre de `src/content/taxonomy.ts` tranche en plaçant `operations-management` (ligne 126) avant `decision-science` (ligne 168). En son sein, la priorité 1 est sans objet, les deux thèmes déclarés sans carte étant en sociologie des organisations ; la priorité 2 aussi, `queue.json` ne couvrant que ce même domaine ; **la priorité 3 commande, les angles morts de `corpus/map/operations-management.scouting.md`**.
- validées     : **8 — `etat-de-controle-statistique`, `tolerance-economique-suppose-le-controle`, `tolerances-qui-ne-s-additionnent-pas`, `cout-de-remonter-l-effectif`, `disponibilite-operationnelle`, `fiabilite-fixee-par-la-conception`, `criticite-technique-contre-poids-financier`, `stock-instrument-actif-et-non-residu`, les 8 avec citation**, toutes relues sur l'image de la page. **Cinq en `PASS` au premier tour, trois au second.** C'est le plafond du prompt, atteint exactement. **Le domaine passe de 8 à 16 cartes et de 3 à 4 thèmes**, et le corpus de 121 à **129 cartes**. **Quatre textes, quatre auteurs, et le domaine cesse d'être entièrement anglophone.**
- en review    : 0
- rejetées     : 0. **Quatre concepts entièrement instruits ont été écartés du lot** plutôt que rejetés, chacun avec son motif, leurs dossiers déposés au dépôt : voir la section « Quatre concepts lus, écartés, et pourquoi aucun n'est un rejet ».
- approfondies : **8 — les huit cartes de la nuit**, la phase 3 se terminant par les approfondissements des cartes qu'elle vient de créer. 1 401 à 1 676 mots, aucun refus de projection, aucun avertissement de citation. `corpus:deepen` projette **129 approfondissements pour 129 cartes**, 192 306 mots, 1 491 en moyenne, **et la file est de nouveau vide à la clôture, comme elle l'était au lever**.
- contrôles    : validate 0 erreur (132 enregistrements, 129 validés, **94 avertissements, les 7 nouveaux portant tous sur l'absence de source secondaire**) · build 129 concepts · deepen 129/129 · `git diff --exit-code src/content/generated/` propre après reprojection, **projection vérifiée idempotente sur deux exécutions successives** · test 482/0 · lint 0 · audit : `Operations Management` passe de **3 thèmes / 8 validés** à **4 thèmes / 16 validés / 0 en cours**, et la liste des thèmes sans fiche validée reste à deux, `autorite-domination` et `apprentissage-organisationnel`. Rien à drainer dans `src/content/fixtures/concepts.fixture.ts` : `corpus:build` n'a listé aucune entrée caduque.
- commit       : voir la pull request de la nuit ; les commits sont un par étape de la chaîne, du balayage à la consignation.
- bloqué par   : **le serveur MCP `documentary`, en échec de connexion (`CONNECTION_CLOSED`) pour la neuvième nuit consécutive**, constat fait par le harnais au lever et non sur la foi du journal. **Second blocage, de dispositif, identique à celui des passages 10 à 13** : `Task` n'est pas exposé à `corpus-orchestrator`, donc **la session a orchestré elle-même**, lançant les vingt-deux sous-agents `corpus-*` un par un par l'outil `Agent` du harnais, sans produire elle-même aucune connaissance. **Cinq nuits de suite : c'est l'état du dispositif, pas un accident**, et la nuit suivante n'a pas à le rediagnostiquer. **Troisième blocage, d'accès, constaté sur pièce** : `lccn.loc.gov` répond **500** sur `/mods`, `/marcxml` et `/dc`, ce qui est nouveau et a coûté une parade (voir plus bas) ; Cairn répond `403` derrière DataDome ; HathiTrust `403` ; `apps.dtic.mil` `403` sur la citation comme sur le PDF ; OpenAlex « Insufficient budget » ; Semantic Scholar `429` ; le PDF complet `docAsPDF` de Persée `403` derrière altcha ; l'API plein texte d'Internet Archive refusée par le proxy sortant (`CONNECT 502`) ; SIAM `403` sur ses deux DOI. Aucun n'a été contourné.
- la nuit suivante prend : **phase 3, et `decision-science`.** Les conditions A et B resteront fausses. Cinq domaines ont désormais un enrichissement au journal, `behavioral-economics` le 2 septembre, `sociology-of-work` le 3, `work-psychology` le 4, `systems-thinking` le 5, `operations-management` le 7, et ils sortent de la rotation ; aucun des six autres n'en a, donc le critère de repli s'applique et **désigne `decision-science`, seul à huit cartes**, contre neuf pour `theorie-de-la-mesure`, dix pour la sociologie des organisations et douze pour la cybernétique. **Il n'y a pas d'égalité à trancher cette fois.** En son sein, les priorités 1 et 2 restent sans objet pour la même raison que cette nuit, et **la priorité 3 commande : les angles morts de `corpus/map/decision-science.scouting.md`**, dont `RESTE-A-FAIRE.md` tient déjà la liste sous « Deux textes ouverts et déjà lus, laissés par le lot du 23 août », **deux entrées dont le texte a été ouvert et lu** et qui n'attendent que d'être cardées. La nuit se terminera par les approfondissements des cartes qu'elle aura créées.

### Le serveur `documentary` a répondu une fois, après la clôture, puis s'est redéconnecté

**Constaté après la fusion de la pull request de la nuit, à 05h33 UTC, et écrit ici parce que ce
fait change ce que la nuit suivante doit tenter.** Les sept outils `mcp__documentary__*` ont été
exposés à la session pour la première fois depuis neuf nuits.

**Ils ont été essayés plutôt que crus.** `verify_reference` a résolu le DOI de Guihéneuf,
`10.3406/reco.1956.407156`, et a rendu `resolved: true`, `conclusive: true`, `mismatches: []`,
avec l'auteur, le titre, l'année, la revue et la langue conformes. **C'est une confirmation
indépendante de la référence que le lecteur avait établie cette nuit sans lui.** Puis, dans le
même tour, **le serveur s'est déconnecté de nouveau**, et ses outils ont disparu.

**Ce n'est donc pas un retour, c'est un clignotement, et c'est le deuxième.** Le passage 11 avait
déjà écrit que le retour du 1er septembre à 06h10 « ne s'est toujours pas confirmé ». **La règle
qui en sort pour la nuit suivante** : ne pas planifier le lot en supposant le serveur disponible,
et ne pas non plus le déclarer mort sans l'avoir appelé. **Il s'essaie au lever, en un appel, et
le lot se dimensionne sur ce que cet appel rend**, pas sur ce que ce journal dit.

### Ce que cette nuit a établi, en une phrase

La cinquième nuit de phase 3 double le domaine qu'elle prend, de huit cartes à seize, **et
elle lui donne son premier texte francophone et son premier point d'entrée sur la fiabilité**,
deux manques que sa cartographie déclarait depuis son ouverture sans que personne y aille.

### La fiche qui attendait depuis treize jours, et ce qui l'a débloquée

`etat-de-controle-statistique` était écrite, contrôlée et reçue `PASS` **le 25 août**. Elle
n'était retenue par aucun défaut : le plafond de volume de son lot était de huit et neuf cartes
avaient été reçues. Son contrôleur avait nommé, à l'époque, ce qui la rendrait meilleure :
**son titre porte un syntagme que les deux pages qui la fondent n'emploient pas.** La page 6
écrit « controlled », la page 34 « objective state of control », et l'expression consacrée se
lit page 146, dans une partie que personne n'avait dépouillée.

**La partie III a été ouverte cette nuit, et la page 146 porte bien le syntagme**, au chapitre XI
« Statistical Control », section 1 : « For this reason it is desirable to attain the state of
statistical control in which the natural law of large numbers makes prediction possible. » La
citation de la carte est remontée de la page 6 à la page 146, son localisateur couvre désormais
les trois pages, et la phrase de sa note d'attribution qui renvoyait à la page 146 **a perdu son
objet et a été retirée**. C'est le geste que le §3 du workflow appelle combler le trou plutôt que
changer l'étiquette, et il a rendu en prime un second concept, écarté pour une autre raison.

### Deux voies neuves, et un texte qui cesse d'être hors d'atteinte

**La collection `dticarchive` sert un fonds de rapports de comité, et le premier est ouvert.**
Le rapport AGREE de 1957 sur la fiabilité des matériels électroniques militaires,
`DTIC_AD0141476`, 375 pages, GET 200, sans drapeau de restriction, a été trouvé par une requête
ciblée sur `archive.org/advancedsearch.php`. **Il ouvre le point d'entrée « maintenance et
fiabilité au sens de l'ingénieur », que trois périmètres ouverts avaient explicitement renvoyé
à ce domaine et qu'aucun scout n'avait jamais interrogé.**

**Et les trois rapports DoD légués par la cybernétique répondent.** `DTIC_AD1046519`,
`DTIC_ADA371943` et `DTIC_ADA341017` étaient consignés « items publics, restriction non vérifiée
individuellement, non ouverts » depuis l'ouverture du domaine, le 24 août. Ils rendent tous les
trois **GET 200** après suivi de la redirection HTTP vers HTTPS, et portent tous une mention
« Approved for public release ». **L'échec constaté depuis un an était un échec de test, pas un
échec d'accès** : personne ne les avait demandés.

### L'attribution d'un rapport de comité, et c'est l'acquis de méthode de la nuit

**C'est le point qui a coûté le plus de travail, et il resservira à chaque rapport collectif que
ce dépôt rencontrera.**

Le test d'entrée du domaine exige, en sa condition 2, que le travail soit rattachable à un auteur
identifié. **Le volume AGREE y échouerait :** sa page de titre porte seulement « Report by
Advisory Group on Reliability of Electronic Equipment », et sa seule signature est celle de
l'avant-propos, J. M. Bridges, Chairman, qui déclare le document « a consolidation of the nine
task group reports ». **Une lettre de transmission n'est pas une paternité.**

Ce qui sauve l'attribution est la structure interne : chacun des neuf rapports de groupe porte
**sa propre page de titre datée**, celui d'où viennent les deux cartes portant « MINIMUM
ACCEPTABILITY FIGURES / Task Group 1 / 7 January 1957 ». **L'OCR de l'item rend cette ligne
« 9 JuAufiiy 1997 »**, et deux lecteurs indépendants l'ont écartée sur l'image.

**Le lecteur avait d'abord retenu trois personnes**, Wagner, Carhart et Herd, en déclarant que ce
choix était sa lecture de la mise en page de la liste des membres. **Le contrôle aveugle l'a
renversé, et il a apporté la pièce qui tranche** : le feuillet `n72` porte « APPENDIX F / A Simple
Cost Model for Optimizing Reliability / **by R. R. Carhart and G. R. Herd** ». Le rapport nomme
donc des personnes quand il le veut, et il ne le fait pas pour la section citée ; le rapport
parallèle du Task Group 3 écrit d'ailleurs « This report represents the final results of the work
of the following members and alternate members », rangeant ensemble président et représentants
des services. **Retenir trois noms sur dix revenait à traiter une liste de membres comme une
signature.** Les deux cartes portent désormais l'auteur corporatif `AGREE, Task Group 1`.

**Et la correction a été portée à une carte que son propre contrôleur avait laissée passer.**
`fiabilite-fixee-par-la-conception` était en `PASS`, son contrôleur n'ayant relevé le point que
hors mandat. Elle a été corrigée avec l'autre et repassée devant un contrôleur neuf, qui l'a
confirmée. **C'est la leçon du passage 13 appliquée dans l'autre sens : un contrôle aveugle se
trompe aussi, et rien n'oblige à attendre qu'il se trompe deux fois.**

### Le candidat le plus évident du rapport AGREE, écarté sur la pièce

**La définition canonique de la fiabilité y figure**, page 30 : « Reliability: the probability of
no failure throughout a prescribed operating period ». Une carte en serait sortie sans effort.

**La ligne qui l'introduit l'interdit** : « The following definitions are taken from general
reliability theory. » Le groupe déclare emprunter ses six définitions générales, et sa formule ne
comporte d'ailleurs ni *stated conditions* ni *satisfactory performance*. Le lecteur l'a écartée
de lui-même, et les deux contrôleurs ont vérifié en sens inverse que les cartes retenues ne la
revendiquent nulle part. **Le concept le plus célèbre d'un texte n'est pas toujours de lui.**

### Le premier texte francophone du domaine, et la moitié qui n'est pas de son auteur

Les huit cartes du domaine étaient anglophones. **Guihéneuf 1956, sur la gestion des stocks dans
l'entreprise, en rend deux au français**, vingt-quatre pages lues sur l'image, DOI
`10.3406/reco.1956.407156` résolu.

**Et la moitié de l'article n'est pas de lui, ce qui était le vrai risque.** Sa partie I est une
revue de littérature ; le lot économique y est exposé sous le titre courant « La méthode de
Whitin » ; la classification en cinq rubriques est de Lebas, la méthode A.B.C. et ses chiffres de
A. Rambaux, les méthodes de valorisation de Bouchet et Parenteau, la solution des Forges et
Ateliers de Meudon de Bosselut. **Guihéneuf écarte même explicitement la recherche opérationnelle
de son propos**, en note 21, où il renvoie à « K. Arrow, F. Harris, J. Marschack, *Optimal
inventory policy* » : c'est-à-dire, dans un texte francophone de 1956, **la trace directe des
auteurs que ce dépôt a déjà cardés** sous `penalite-de-rupture` et `regle-de-commande-a-deux-niveaux`.

Ce qui lui revient en propre a été isolé et vérifié deux fois : **l'objection** de la page 79,
posée sans appel de note contre la source qu'il vient d'utiliser, et **la position** de la page 83,
posée à la première personne.

### Une carte qui contredit une carte déjà publiée, et pourquoi c'est une richesse

`stock-instrument-actif-et-non-residu` **contredit `regle-de-commande-a-deux-niveaux`**, publiée
dans le même thème depuis le 25 août : Guihéneuf rejette le renouvellement déclenché par une
valeur minima fixée à l'avance, qu'il juge « trop rigide », là où Arrow, Harris et Marschak
établissent précisément une règle de ce genre.

**C'est une contradiction, pas un doublon, et elle a été rédigée comme telle** : le résumé s'ouvre
sur « Pour Guihéneuf », pour que la carte porte une position d'auteur et non une vérité du thème.
Le contrôleur a vérifié la nuance qui décide de tout, et elle est fine : **Guihéneuf ne rejette pas
le principe d'un seuil**, il renvoie même favorablement au point de commande à la ligne
précédente ; ce qu'il rejette est le déclenchement par une valeur fixée d'avance. Il a vérifié
aussi qu'**aucun débat n'a eu lieu** : Guihéneuf ne discute nulle part Arrow, Harris et Marschak,
qu'il cite en les mettant hors de son propos, et son argument est pratique, pas mathématique.
**Deux auteurs, deux textes, deux réponses opposées à la même question : c'est ce que le thème
gagne.**

### Le renvoi du contrôle, et il ne portait pas sur la citation

Un seul renvoi sur les huit portait sur autre chose qu'une attribution, et **son motif n'était
pas cosmétique**. La citation de `criticite-technique-contre-poids-financier` était verbatim et
sans coupe, mais **le localisateur annonçait la mauvaise section** : le titre « 4° Types de
techniques de gestion des stocks » ne vient qu'aux deux tiers de la page 79, après le passage
cité, qui appartient à la section 3°. **L'objection vise la classification A.B.C., exposée en 3°
et non en 4°** : un renvoi à la mauvaise subdivision fait viser à une objection autre chose que
ce qu'elle vise. Le contrôleur du tour 2 a rétabli lui-même, sur l'image, où commence et finit
chaque section numérotée de la page.

### Ce que deux contrôleurs ont relevé hors mandat, et qui est devenu une correction due

**Le champ `doi_isbn` des deux sources AGREE portait `DTIC AD0141476`**, qui est un numéro
d'accession et non un DOI ni un ISBN. Les deux contrôleurs l'ont noté chacun de son côté, en
précisant l'un et l'autre que l'identifiant est juste et qu'il résout, et que seul le nom du champ
ne lui correspond pas. **Relevé deux fois par deux lecteurs qui ne se sont pas parlé, c'est une
correction due**, et c'est le même mouvement que le crédit de numérisation du passage 13.

**La convention du dépôt existait déjà et se lisait sur pièce** :
`corpus/validated/fragilite-d-un-ordonnancement-optimal.json` porte une source de la même
collection **sans aucun `doi_isbn`**, résolue par son seul `url`. Elle a été appliquée, le numéro
d'accession portant aux `notes`, et la règle du dépôt reste satisfaite, une référence devant
résoudre par DOI, ISBN **ou URL**.

### Un désaccord entre deux contrôles, conservé et non tranché

Deux contrôleurs ont examiné la mention « numéro thématique *Économie de l'entreprise* » portée
par une référence, et **ils ne concluent pas pareil**. L'un l'a vue **sur la couverture imprimée
du fascicule**, sous le titre de la revue. L'autre ne l'a pas trouvée en page 1, où ces mêmes mots
titrent l'article de Jane Aubert-Krier, et juge la glose « juste en substance » sans être un
intitulé imprimé qu'il ait pu voir.

**Les deux lectures portent sur deux objets différents et aucune ne réfute l'autre.** Le désaccord
est écrit dans les `notes` de la carte, avec les deux constats et leur objet, plutôt que tranché
par la réception. Un passage ultérieur rouvrira la couverture s'il le juge utile.

### Quatre concepts lus, écartés, et pourquoi aucun n'est un rejet

Douze concepts ont été instruits pour un plafond de huit. **Les quatre écartés le sont chacun pour
un motif écrit, et leurs dossiers de lecture sont au dépôt** : ce sont les reprises les moins
chères du prochain passage sur ce domaine.

- **`carte-de-controle`** (Shewhart, ch. XIX et XX). **Son propre lecteur refuse d'établir
  l'attribution** : l'objet graphique est construit et nommé page 290, mais Shewhart ne le
  revendique nulle part et ne l'attribue à personne, présentant ses critères par un passif,
  « criteria which have been found to work successfully », exactement la figure de style déjà
  relevée pour « assignable ». L'index des noms ne renvoie à rien d'utile, et le mémorandum de
  1924 n'a pas été ouvert. **Une carte qui porterait la carte de contrôle au crédit de Shewhart
  sur cette seule foi serait une attribution non établie.**
- **`controle-maximum`** (Shewhart, ch. XII). Écarté pour **risque de doublon de fond**, et non
  pour un défaut : sa définition de l'état où les fluctuations viennent d'un système constant de
  causes de hasard côtoie `etat-de-controle-statistique`, et sa limite économique côtoie
  `trois-sigmas-arbitrage-de-cout`, déjà publiée. **Le risque n'est jamais le doublon
  d'identifiant, que le validateur refuse, mais le doublon de fond sous un autre nom.** Il demande
  une lecture qui compare les trois, et elle n'a pas été faite.
- **`limitation-de-l-expansion`** (Bellman, partie III § 4). **Déclaré le plus mince par son propre
  lecteur** : huit lignes, aucun résultat, développement renvoyé à un travail inédit. Sa réserve
  dit que s'il paraît trop court, il doit être versé au premier concept plutôt que gonflé.
- **`stock-ne-de-la-disparite-des-rythmes`** (Guihéneuf, p. 75). Le verbatim est sûr, mais
  **Guihéneuf rattache lui-même l'idée au principe d'accélération d'Aftalion** et renvoie à Barre
  et à Massé. L'attribution se tranche avant le contrôle quand elle est déjà connue.

### Trois reprises annoncées, trois réponses, dont deux négatives

`RESTE-A-FAIRE.md` portait pour ce domaine des reprises nommées. Elles sont closes, et **deux le
sont négativement, ce qui est un résultat et non un échec** :

- **Shewhart, parties V et VI**, « surtout limites de contrôle contre limites de tolérance » : la
  reprise a rendu ce qu'elle promettait, et deux cartes en viennent.
- **Bellman, partie III**, annoncée pour « lissage industriel, problème du traiteur, stock
  optimal ». **Deux des trois objets ne sont pas de Bellman**, et son propre texte le dit : le
  problème du traiteur est reproduit entre guillemets « in the form given by W. Jacobs », et le
  stock optimal est renvoyé à Arrow, Harris et Marschak, « The problem was first formulated by »,
  c'est-à-dire au contenu même de `penalite-de-rupture`, déjà publiée. **La reprise annonçait
  trois gisements, il y en avait un.** La pagination était fausse en prime : la partie III court
  des folios 38 à 44, non 37 à 48, la table des matières du rapport étant décalée d'une unité.
- **Fiore 1987, « trouver le DOI »** : **il n'existe pas**, et c'est établi à trois niveaux, une
  recherche bibliographique Crossref, une requête Crossref au niveau de l'ISSN qui rend zéro pour
  la revue entière, et l'absence de toute chaîne « doi » sur la page Persée, contrastée avec la
  page de Guihéneuf qui en porte une. **C'est le même constat que pour Lesourne 1985 au passage
  13**, et il commence à faire règle : les pièces non-article d'un volume Persée sont souvent
  exactement celles sans dépôt DOI.

### Ce que le balayage a vérifié fermé, et il faut le savoir avant d'y retourner

Trois textes que la culture du champ désigne comme fondateurs sont **vérifiés fermés**, chacun
par Unpaywall et non par supposition : **Little 1961** et sa formule (`10.1287/opre.9.3.383`),
**les rééditions de la formule de Harris** (`10.1287/opre.38.6.947`,
`10.1016/j.ijpe.2014.07.003`), et **Lee, Padmanabhan et Whang 1997** sur l'amplification le long
d'une chaîne (`10.1287/mnsc.43.4.546`). Des copies circulent sur des agrégateurs, **elles ont été
rejetées comme illégitimes**. Ces trois pistes ne sont pas des angles morts à rouvrir : ce sont
des portes fermées, et le budget d'un passage ultérieur ne doit pas y retourner sans voie neuve.

### Trois faits d'accès à porter, relevés en passant

- **`lccn.loc.gov` est tombé cette nuit**, et c'est nouveau : `/mods`, `/marcxml` et `/dc` rendent
  tous trois un HTTP 500, même page d'erreur au même octet. **La parade a été trouvée et vérifiée
  par trois agents indépendants** : `openlibrary.org/api/books?bibkeys=LCCN:<numéro>` rend une
  notice dérivée du MARC de la Library of Congress, à déclarer comme provenance dérivée et non
  comme l'export MODS lui-même.
- **La correspondance folio/feuillet d'un scan change en cours de volume sans rien signaler.**
  Sur l'exemplaire Shewhart, elle vaut `+11` à la page 6 et `+13` à partir de la partie III, le
  saut se produisant quelque part entre les pages 34 et 144. Sur le rapport AGREE, elle vaut `-6`
  dans le rapport du groupe 1 et `-1` en fin de volume. **La règle qui en sort est unique et elle
  a fonctionné huit fois cette nuit : chaque page citée s'identifie sur son propre en-tête ou son
  propre pied imprimé, jamais par un calcul.**
- **Le scratchpad est partagé entre agents lancés en parallèle.** Un lecteur a vu son fichier de
  travail déposé à la racine **écrasé en cours de session** par le fichier d'un autre ouvrage, et
  a tout refait dans un sous-répertoire nommé. **Un agent qui lit un fichier posé à la racine du
  scratchpad peut lire les données d'un autre**, et un lot parallèle doit donc nommer ses
  répertoires.

### Le garde de projection s'est déclenché une seconde fois, sur le même cas

**Le `git diff --exit-code src/content/generated/` de la clôture a de nouveau attrapé une
projection en retard d'un enregistrement maître**, cinq mots d'écart, parce qu'un
`corpus-deepener` a rendu après que la projection eut été calculée. C'est exactement l'incident du
passage 12, et **la parade qu'il avait écrite a fonctionné** : le diff ne se lance pas une fois,
il se relance après que le dernier agent a rendu, et la projection se vérifie idempotente en la
rejouant deux fois. La seconde exécution ne bouge plus. **Un défaut qui se reproduit à l'identique
avec sa parade déjà écrite n'est plus un incident, c'est une étape de la clôture.**

## Passage 13/15 — 2026-09-05

- branche      : **`claude/zen-johnson-cwir6d`, imposée par la session, pas `main`.** Elle partait exactement d'`origin/main`, à `5ef1acc`, qui porte la pull request [#97](https://github.com/J-Rbs91/Curiosity/pull/97) du passage 12 : **le travail des passages 07 à 12 est donc bien dans `main`**, vérifié par `git rev-list --left-right --count`, qui rend `0 0` au lever. Le travail de la nuit est poussé sur cette branche, **pull request [#98](https://github.com/J-Rbs91/Curiosity/pull/98) vers `main`, ouverte à la clôture, vingt-neuf commits, un par étape de la chaîne**. **Tant qu'elle n'est pas fusionnée, la nuit suivante reprend depuis cette branche.** La parade écrite par le passage 12 a été appliquée sans y penser : `git fetch origin main`, une référence à la fois, jamais deux refspecs dans le même appel.
- phase        : **3 (enrichissement d'un domaine), la quatrième de la routine.** Condition A fausse, `corpus:audit` n'affichant aucun domaine « en cours de constitution ». Condition B fausse, `corpus:deepen` projetant 113 approfondissements pour 113 cartes au lever et sa fin de sortie ne listant rien. **La condition C décidait, et elle décidait seule.**
- domaine      : **`systems-thinking`**, désigné sans arbitrage. Quatre domaines ont un enrichissement au journal et sortent de la rotation ; aucun des sept autres n'en a, donc le critère de repli s'applique et désigne celui qui a le moins de cartes validées : **`systems-thinking`, sept cartes, seul à ce niveau** contre huit pour `decision-science` et `operations-management`. Aucune égalité à trancher. En son sein, la priorité 1 est sans objet, les deux thèmes déclarés sans carte étant en sociologie des organisations ; la priorité 2 aussi, `queue.json` ne couvrant que ce même domaine ; **la priorité 3 commande, les angles morts de `corpus/map/systems-thinking.scouting.md`**.
- validées     : **8 — `depassement-et-effondrement`, `modele-mondial-et-modes-de-comportement`, `etat-d-equilibre-global`, `echec-a-apprendre-malgre-l-experience`, `stocks-et-flux`, `ligne-d-approvisionnement-ignoree`, `modele-mental-et-modele-de-simulation`, `systemographie`, les 8 avec citation**, toutes relues sur l'image de la page. **Six en `PASS` au premier tour, deux au second.** C'est le plafond du prompt, atteint exactement. **Le domaine passe de 7 à 15 cartes et de 3 à 5 thèmes**, deux thèmes nouveaux étant déclarés parce que quatre et deux cartes les portent : `croissance-et-limites` et `ce-qui-s-accumule`. Le corpus passe de 113 à **121 cartes**.
- en review    : 0
- rejetées     : 1 — `auto-organisation-du-marche`, `OUT_OF_SCOPE`. Deux concepts lus et instruits ont par ailleurs été **écartés du lot** plutôt que rejetés, leurs dossiers déposés pour un passage suivant : voir la section « Deux concepts lus, écartés, et pourquoi ce n'est pas un rejet ».
- approfondies : **8 — les huit cartes de la nuit**, la phase 3 se terminant par les approfondissements des cartes qu'elle vient de créer. 1 481 à 1 717 mots, aucun refus de projection. `corpus:deepen` projette **121 approfondissements pour 121 cartes**, 179 676 mots, 1 485 en moyenne, **et la file est de nouveau vide à la clôture, comme elle l'était au lever**.
- contrôles    : validate 0 erreur (125 enregistrements, 121 validés, **87 avertissements, inchangés en nombre**) · build 121 concepts · deepen 121/121 · `git diff --exit-code src/content/generated/` propre après reprojection, **projection vérifiée idempotente sur deux exécutions successives** · test 482/0 · lint 0 · audit : `Systems Thinking` passe de **3 thèmes / 7 validés** à **5 thèmes / 15 validés / 0 en cours**, et la liste des thèmes sans fiche validée reste à deux, `autorite-domination` et `apprentissage-organisationnel`. Rien à drainer dans `src/content/fixtures/concepts.fixture.ts` : `corpus:build` n'a listé aucune entrée caduque, et aucun des huit identifiants n'a d'homonyme d'échafaudage.
- commit       : voir la pull request de la nuit ; les commits sont un par étape de la chaîne, du balayage à la consignation.
- bloqué par   : **le serveur MCP `documentary`, en échec de connexion (`CONNECTION_CLOSED`) pour la huitième nuit consécutive**, constat fait par le harnais au lever et non sur la foi du journal. **Second blocage, de dispositif, et il est identique à celui des passages 10, 11 et 12** : `Task` n'est pas exposé à `corpus-orchestrator`, donc **la session a orchestré elle-même**, lançant les vingt-deux sous-agents `corpus-*` un par un par l'outil `Agent` du harnais, sans produire elle-même aucune connaissance. **Quatre nuits de suite : c'est l'état du dispositif, pas un accident**, et la nuit suivante n'a pas à le rediagnostiquer. **Troisième blocage, d'accès, constaté sur pièce** : Cairn répond `403` derrière DataDome, OpenAlex répond « Insufficient budget » avec remise à zéro à minuit UTC, Semantic Scholar `429` sur deux tentatives espacées, le domaine `mcxapc.org` et son sous-domaine `archive.` sont **refusés par le proxy sortant** (`connect_rejected`), l'API plein texte d'Internet Archive est coupée (`CONNECT 502`), et Wiley répond `403` derrière Cloudflare. Aucun n'a été contourné.
- la nuit suivante prend : **phase 3, et `operations-management`.** Les conditions A et B resteront fausses. Cinq domaines ont désormais un enrichissement au journal, `behavioral-economics` le 2 septembre, `sociology-of-work` le 3, `work-psychology` le 4, `systems-thinking` le 5, et ils sortent de la rotation ; aucun des six autres n'en a, donc le critère de repli s'applique et **désigne une égalité à huit cartes entre `operations-management` et `decision-science`**, que l'ordre de `src/content/taxonomy.ts` tranche en plaçant `operations-management` (ligne 126) avant `decision-science` (ligne 168). **L'égalité est réelle cette fois, et c'est la taxonomie qui la tranche.** En son sein, les priorités 1 et 2 sont sans objet pour la même raison que cette nuit, et **la priorité 3 commande : les angles morts de `corpus/map/operations-management.scouting.md`**, dont `RESTE-A-FAIRE.md` dit qu'il hérite de trois rapports mirés sur Internet Archive. La nuit se terminera par les approfondissements des cartes qu'elle aura créées.

### Ce que cette nuit a établi, en une phrase

La quatrième nuit de phase 3 double le domaine qu'elle prend, de sept cartes à quinze,
**et elle le fait en ouvrant six littératures que le lot d'ouverture avait déclarées non
balayées** plutôt qu'en creusant celles qu'il avait déjà ouvertes.

### Ce que le balayage par littératures a rendu, et pourquoi il fallait le faire

La cartographie d'ouverture du 22 août 2026 écrivait sur elle-même deux aveux que peu de
rapports font : **six des neuf littératures de son périmètre n'avaient reçu aucune requête**,
et **deux de ses trois textes ouverts venaient d'un nom écrit de mémoire**. Elle concluait :
« C'est le contraire de ce que le périmètre demande, et c'est la limite principale de ce lot. »

Le balayage a été fait cette nuit, et il a rendu **deux voies d'accès que le dépôt ne
connaissait pas**, l'une et l'autre constatées sur pièce :

- **La mise en ligne d'un ouvrage par son auteur, sans restriction d'emprunt.** *La théorie du
  système général* de Le Moigne est sur Internet Archive avec `access-restricted-item` **absent**,
  déposée par l'auteur après épuisement de la quatrième édition PUF, et la note liminaire de la
  collection porte l'autorisation en toutes lettres. C'est le candidat le plus solide du passage
  et il a rendu la carte `systemographie`.
- **Les extraits autorisés d'UNESCO-EOLSS**, plateforme **jamais mentionnée par le périmètre ni
  par `RESTE-A-FAIRE.md`**, découverte en cours de balayage. Elle sert des extraits d'articles
  fermés ailleurs, chacun portant sa propre mention « Reproduced by permission ». Deux cartes de
  la nuit en viennent, et c'est une voie comparable à `dticarchive` pour `decision-science`.

### Ce que les extraits autorisés valent, et ce qu'ils ne valent pas

**C'est le point de méthode le plus important de la nuit, et il a été payé deux fois.**

Les deux extraits EOLSS annoncent leur résultat dans leur résumé **et s'interrompent avant de
le démontrer**, sur un pavé imprimé « TO ACCESS ALL THE 30 PAGES OF THIS CHAPTER ». Neuf pages
sur trente pour Sterman, dix sur trente pour Paich et Sterman. Les deux lecteurs primaires ont
fait, chacun de son côté, **le geste que le §3 du workflow appelle « combler le trou plutôt que
changer l'étiquette »** : plutôt que de porter la lacune en réserve, ils sont allés ouvrir le
texte ailleurs, et ils l'ont trouvé sur le dépôt DSpace du MIT, servi sans authentification.

- **Sterman** : document de travail Sloan 1933-87 / D-3919, septembre 1987, 42 pages, lu en
  entier. Le verbatim s'y localise, folio 23.
- **Paich et Sterman** : document de travail Sloan 3441-92-BPS, juillet 1992, lu en entier.
  C'est de là que viennent les 122 sujets, les cinq essais, les 13 puis 63 pour cent.

**Et la règle du 22 août se confirme sur pièce** : l'extrait n'est pas le texte de 1987. Même
paragraphe, deux états qui diffèrent mot pour mot, `the larger the quantity on order must be`
contre `the larger the supply line must be`. **Aucun verbatim ne se déplace de l'un à l'autre.**

Une découverte s'ajoute, faite par le lecteur et non par le brief : **la mention de permission
de l'extrait Sterman porte une seconde ligne**, qui nomme aussi *Business Dynamics* de 2000.
Le chapitre est un **composite autorisé de deux sources, et rien n'y dit quelle phrase vient de
laquelle**. Raison de plus pour n'y localiser aucun verbatim.

### Les deux renvois du contrôle aveugle, et ce qu'ils ont attrapé

Deux cartes sur huit sont revenues en `REWORK`, et **aucun des deux motifs n'était visible
depuis le brief seul** : les deux contrôleurs sont allés ouvrir les textes.

**`depassement-et-effondrement`, attribution `douteuse`.** La note d'attribution mettait au point
que le Club de Rome a commandité sans écrire, ce qui est exact. Mais **le vrai revendicant est
Jay W. Forrester**, et **le livre le dit lui-même en note de sa page 21** : « The prototype model
on which we have based our work was designed by Professor Jay W. Forrester ». Ce que la note
disait était vrai ; ce qu'elle omettait la faussait. Le contrôleur du second tour est allé
ouvrir *World Dynamics* dans sa deuxième édition, faute d'accès à celle de 1971, **et a vérifié
que le partage tenait dans les deux sens** : l'index de Forrester ne porte ni « Overshoot », ni
« Collapse », ni « Behavior modes », quand le livre de 1972 intitule une section « The overshoot
mode ». Le « nommé, diagrammé et rendu public » laissé aux quatre auteurs résiste.

**`modele-mental-et-modele-de-simulation`, prose `deborde`.** Le résumé écrivait « la simulation,
elle, le révèle », le pronom reprenant « le comportement » du système : la carte faisait révéler
à la simulation **le comportement du monde**. Le contrôleur a **relevé les trois seules
occurrences du verbe dans les dix-sept pages** : les deux emplois positifs portent sur le
comportement qu'implique la structure qu'on a donnée au modèle, le troisième est négatif, et ce
que Forrester laisse remonter vers le réel il le confie à un autre verbe, « begins to tell
something about real life ». **L'écart se jouait sur un mot.**

Le contrôle du second tour a par ailleurs **corrigé le contrôle du premier** sur un point : le
premier affirmait que Forrester porte « complexe » des deux côtés de sa restriction, le second a
vérifié qu'il ne le fait pas, la concession portant sur « the pieces of a system » et le refus
sur « the known pieces of a complex system ». La carte reproduit l'asymétrie réelle.

### Ce qu'un détail relevé trois fois a fini par obtenir

Trois contrôleurs indépendants, qui ne se sont pas parlé, ont noté **hors de leurs quatre
questions** que le libellé de la source primaire des cartes Meadows créditait la numérisation du
scan de 1972 au Donella Meadows Project, alors que la page qui héberge crédite un partenariat
entre **la bibliothèque du Dartmouth College**, Dennis Meadows et le Sustainability Institute, et
que c'est Dartmouth qui déclare la licence Creative Commons. Aucun n'en a fait un motif de renvoi,
et ils ont eu raison : la référence résout exactement vers ce qu'elle annonce. **Mais relevé trois
fois, le crédit approximatif devient une correction due**, et elle a été faite à la réception.

Elle a coûté quelque chose, et il faut le dire : le libellé combiné faisait 271 caractères pour un
plafond de 230, et **la mention « cinquième tirage de la première édition » a été retirée du champ
affiché** pour faire tenir le crédit exact. Le fait reste établi par les verdicts et par les
`notes`, mais il n'est plus sous les yeux du lecteur, et les trois libellés sont désormais à
230 sur 230. **C'est un arbitrage discutable et il est écrit ici pour pouvoir être rouvert** : on
peut soutenir que le tirage, qui permet de vérifier une citation, vaut mieux à l'écran que le nom
du numériseur.

Deux autres corrections de la même famille, chacune relevée par un contrôleur : le lieu d'édition
de *Business Dynamics*, **Boston au MARC de la Bibliothèque du Congrès** et non New York comme le
disait la mention de permission d'EOLSS ; et le prénom de **Linda** Booth Sweeney, abrégé en
initiale.

### Deux concepts lus, écartés, et pourquoi ce n'est pas un rejet

Le plafond de huit cartes était atteint, et **deux concepts entièrement instruits ont été laissés
de côté**. Leurs dossiers de lecture sont au dépôt : ce sont les deux reprises les moins chères du
passage suivant sur ce domaine, et elles n'attendent que d'être cardées.

- **`referentiel-tef`** (Le Moigne, le référentiel Temps-Espace-Forme). Écarté sur le constat de
  son propre lecteur, qui écrit qu'aucun tiers consulté ne le reprend, décompte fait sur les
  textes intégraux de Pesqueux et de Schmitt, et qu'il l'a rangé dans `dire-systeme` « comme
  meilleur choix disponible et non comme choix juste ». **Un concept dont le lecteur dit lui-même
  que son thème d'accueil n'est pas le sien ne se publie pas** : il attend le thème qui lui
  convient, ou un second texte qui le porte.
- **`croissance-exponentielle-et-doublement`** (Meadows et al.). Le verbatim est sûr, mais son
  lecteur écrit que **ni la croissance exponentielle, ni le temps de doublement, ni la règle des
  70 ne sont d'eux**, et que la devinette du nénuphar leur a été donnée par un tiers, nommé en
  note de la page 29. Une carte qui leur attribuerait la notion serait fausse : c'est
  l'attribution, première des quatre questions du contrôle, et elle se tranche avant le contrôle
  quand elle est déjà connue.

### Trois reprises annoncées, trois réponses, dont deux négatives

`RESTE-A-FAIRE.md` portait trois reprises courtes pour ce domaine. Les trois sont closes, et
**deux le sont négativement, ce qui est un résultat et non un échec** :

- **Meadows 1972** : ouvert, lu, **quatre concepts relevés, trois cardés**. La reprise a rendu
  ce qu'elle promettait et davantage.
- **Lesourne 1985** : la reprise disait « trouver le DOI ». **Il n'existe pas.** Le texte existe
  et il a été lu en entier sur Persée, mais les trois pièces non-article du volume sont
  exactement les trois sans dépôt DOI, et le titre imprimé porte « A la recherche » là où deux
  fichiers du dépôt écrivaient « à la recherche ». **Puis le texte a été rejeté au fond** :
  Lesourne écrit vouloir développer l'auto-organisation « en partant de la théorie
  micro-économique elle-même », et ce n'est pas une structure de boucles, de stocks et de délais.
  Second motif indépendant, qui suffirait seul : il renvoie lui-même la notion à la théorie
  générale des systèmes et emprunte l'autopoïèse à Zeleny, Maturana et Varela.
- **Bertalanffy** : **fermé partout où la nuit a vérifié**, Crossref, Unpaywall et OpenAlex avant
  son épuisement de budget. **Le domaine continue donc de citer Bertalanffy de seconde main**, à
  travers Roig qui le lit et le traduit, et c'est son angle mort le plus visible. Boulding 1956,
  le second texte fondateur, est fermé lui aussi.

### Trois faits à repayer autrement, relevés en passant

- **La notice d'un hébergeur peut être fausse sur deux points à la fois.** L'item Internet Archive
  qui diffuse Le Moigne le date de 1977 et l'annonce comme « la 5eme édition révisée 2006 » :
  c'est la **quatrième édition de 1994**, établi sur la page de titre, le propos liminaire et le
  sommaire. **Et ce n'est pas un second témoin** : le hachage SHA-256 est identique à celui de
  l'autre miroir. **Deux mises à disposition ne font pas deux attestations si c'est le même
  fichier**, et cela se vérifie en une commande.
- **La pagination imprimée peut avoir tort contre la notice.** Le titre courant de tout le numéro
  d'*Économie appliquée* imprime « tome XXXVII » quand sa propre table des auteurs porte
  « Tome XXXVIII ». La règle « la notice n'est pas la page de titre » **ne se retourne donc pas**
  en « l'imprimé fait toujours foi ».
- **La correspondance folio/feuillet d'un scan n'est pas constante.** Dans le scan de 1972, c'est
  folio + 2 jusqu'à la page 102 et folio + 1 ensuite. Une citation introuvable au feuillet
  homonyme n'est pas une citation absente, et un contrôleur a vérifié folio par folio.

## Passage 12/15 — 2026-09-04

- branche      : `claude/zen-johnson-vf0bdp` (imposée par la session, pas `main`). **Le travail du passage 11 est fusionné dans `main`**, et cette branche en partait exactement. Le travail de la nuit y est poussé, puis `origin/main` y a été fusionné à la clôture pour reprendre deux commits parus pendant la nuit, dont un relèvement de sécurité de `fast-uri`. Pull request [#97](https://github.com/J-Rbs91/Curiosity/pull/97) vers `main`, ouverte à la clôture, **onze commits, elle ne porte que le travail de cette nuit**. Tant qu'elle n'est pas fusionnée, la nuit suivante reprend depuis cette branche.
- **erreur de la nuit, corrigée à la clôture, et à ne pas répéter** : le `git fetch origin main claude/zen-johnson-vf0bdp` du lever a **échoué en entier** parce que le second refspec n'existait pas encore côté distant (`fatal: couldn't find remote ref`). Git n'a donc mis à jour **aucune** des deux références, et `origin/main` est resté à `973db4d` tout au long de la nuit alors qu'il était déjà à `83be945`. J'ai écrit, dans ce journal et dans le corps de la pull request, que les passages 07 à 11 n'étaient pas dans `main` et que la branche avait 75 commits d'avance : **c'était faux**, ils y sont, et l'avance réelle était de onze commits pour deux de retard. Les deux textes sont corrigés. **La parade est d'un mot** : un `git fetch` à plusieurs refspecs est tout ou rien, donc on fetch une référence à la fois, ou l'on relit son code de sortie avant de raisonner sur ce qu'il a rapporté.
- phase        : **3 (enrichissement d'un domaine), et c'est la troisième de la routine.** Condition A fausse, aucun domaine à zéro carte validée depuis le passage 06. Condition B fausse, `corpus:deepen` projetant 108 approfondissements pour 108 cartes au lever et sa fin de sortie ne listant rien. La condition C décidait donc, et elle décidait seule.
- domaine      : **`work-psychology`**, désigné sans arbitrage. `behavioral-economics` et `sociology-of-work` ont un enrichissement au journal, daté du 2 et du 3 septembre, et sortent de la rotation ; aucun des neuf autres n'en a, donc le critère de repli s'applique et désigne celui qui a le moins de cartes validées, **sept, à égalité entre `work-psychology` et `systems-thinking`**, l'ordre de `src/content/taxonomy.ts` tranchant en plaçant `work-psychology` (ligne 82) avant `systems-thinking` (ligne 136). En son sein, les priorités 1 et 2 sont sans objet, les deux thèmes déclarés sans carte étant en sociologie des organisations et `corpus/map/queue.json` ne couvrant que ce même domaine : **la priorité 3 commande, les angles morts de `corpus/map/work-psychology.scouting.md`.**
- validées     : **5 — `attention-diffusee-et-selection` (Lahy 1924), `classement-par-valeurs-compensatrices` (Lahy 1924), `personnalite-professionnelle` (Lahy et Korngold 1931), `double-emploi-entre-epreuves` (Mme Henri Piéron 1922), `profils-divergents-a-score-egal` (Mme Henri Piéron 1926), les 5 avec citation**, toutes relues sur l'image de la page, **et les 5 en `PASS` au premier tour sur les quatre questions**. **Le domaine passe de 7 à 12 cartes et de 2 à 3 thèmes.** Le corpus passe de 108 à **113 cartes**.
- en review    : 0
- rejetées     : 0. Trois candidats ont été écartés après lecture complète et non par défaut d'accès, et un quatrième pour restriction constatée : voir la section de cartographie du 4 septembre.
- approfondies : **5 — les cinq cartes de la nuit**, la phase 3 se terminant par les approfondissements des cartes qu'elle vient de créer. 1 580 à 1 674 mots, aucun refus de projection, aucun renvoi. `corpus:deepen` projette **113 approfondissements pour 113 cartes**, 166 955 mots, 1 477 en moyenne, **et la file est de nouveau vide à la clôture, comme elle l'était au lever**.
- contrôles    : validate 0 erreur (116 enregistrements, 113 validés, 87 avertissements, **inchangés en nombre : les cinq avertissements de thème nouveau ont disparu à la déclaration du thème, et un seul avertissement nouveau subsiste, délibéré**) · build 113 concepts · deepen 113/113 · `git diff --exit-code src/content/generated/` propre après reprojection, projection vérifiée idempotente · test 482/0 · lint 0 · audit : `Psychologie du travail` passe de **2 thèmes / 7 validés / 1 en cours** à **3 thèmes / 12 validés / 0 en cours**. Rien à drainer dans `src/content/fixtures/concepts.fixture.ts` : `corpus:build` n'a listé aucune entrée caduque, et aucun des cinq identifiants n'a d'homonyme d'échafaudage.
- commit       : `dc6f5e9` et `6409116` pour les lectures primaires, `dea319d` pour les cinq dépôts, `3e41484` pour la réception, `c54b467` pour les cartes et leurs dossiers aveugles, `6dbd7c4` pour les cinq fiches validées et le thème, `64d01b9` pour la cartographie, `621c886` pour les cinq approfondissements, `bb73434` pour la consignation.
- bloqué par   : **le serveur MCP `documentary`, en échec de connexion (`CONNECTION_CLOSED`) pour la septième nuit consécutive.** Constat fait par le harnais lui-même au lever, et non sur la foi du journal : aucun outil `mcp__documentary__*` n'est exposé à la session. La nuit a donc travaillé sans vérification structurée de référence, par `WebSearch`, `WebFetch`, `curl` et l'API Crossref directe, qui a répondu à chaque DOI interrogé. **Second blocage, de dispositif, et il est identique à celui des passages 10 et 11** : `Task` n'est toujours pas exposé à l'orchestrateur. Constaté cette fois par appel réel, un `corpus-orchestrator` lancé en diagnostic ayant énuméré ses outils et confirmé qu'il n'en a aucun pour lancer un sous-agent. **Trois nuits de suite : ce n'est pas un accident, c'est l'état du dispositif**, et la nuit suivante n'a pas à le rediagnostiquer. La parade employée cette nuit est différente de celle des deux précédentes et elle est meilleure : **la session a orchestré elle-même**, lançant les treize sous-agents `corpus-*` un par un par l'outil `Agent` du harnais, sans produire elle-même aucune connaissance. **Troisième blocage, d'accès, et il est constaté sur pièce** : Cairn répond `HTTP 403` derrière un défi anti-robot DataDome sur deux points d'entrée distincts, l'API SRU de Gallica répond `403 Access Denied` à trois contrôleurs indépendants, et l'API plein texte d'Internet Archive est refusée par le proxy sortant (`CONNECT 502`). Aucun n'a été contourné.
- la nuit suivante prend : **phase 3, et `systems-thinking`.** Les conditions A et B resteront fausses. Trois domaines ont désormais un enrichissement au journal, `behavioral-economics` le 2 septembre, `sociology-of-work` le 3, `work-psychology` le 4, et ils sortent de la rotation jusqu'à ce que les autres soient passés ; aucun des huit autres n'en a, donc le critère de repli s'applique et désigne **celui qui a le moins de cartes validées, et il est seul à ce niveau : `systems-thinking`, sept cartes**, contre huit pour `decision-science` et `operations-management`. **Il n'y a plus d'égalité à trancher.** En son sein, la priorité 1 est sans objet, les deux thèmes déclarés sans carte étant en sociologie des organisations ; la priorité 2 aussi, `queue.json` ne couvrant que ce même domaine ; et **la priorité 3 commande : les angles morts de `corpus/map/systems-thinking.scouting.md`**, dont la section « Les reprises courtes de `systems-thinking` et de `decision-science` » de `RESTE-A-FAIRE.md` tient déjà la liste avec l'accès constaté. Deux entrées y sont **ouvertes et déjà lues** et n'attendent que d'être instruites, et deux autres sont localisées en accès ouvert et non lues, dont l'ouvrage de 1972 sur les limites de la croissance, scan intégral qui répond. La nuit se terminera par les approfondissements des cartes qu'elle aura créées.

### Ce que cette nuit a établi, en une phrase

La troisième nuit de phase 3 rend cinq cartes au domaine désigné par la rotation, cinq `PASS`
au premier tour, **et elle débloque une fiche qui attendait depuis neuf jours en ouvrant sa
source plutôt qu'en abaissant son exigence** : le thème qu'elle bloquait se déclare avec cinq
cartes au lieu d'une.

### Ce qui a débloqué la fiche, et pourquoi c'est le geste qui compte

`attention-diffusee-et-selection` était écrite depuis le 26 août et ne publiait pas : sa source
primaire était en `consulted: partial`, **onze pages ouvertes sur soixante-sept**, et une carte
publiée exige une source primaire lue en texte intégral. Le dépôt écrit noir sur blanc, au §3 de
son workflow, que deux gestes rendent une affirmation honnête et qu'ils sont indiscernables dans
un diff : **changer l'étiquette**, en abaissant l'affirmation, ou **combler le trou**, en allant
chercher ce qui manquait. Le second seul produit un fait.

Les 67 pages ont été ouvertes, quinze relues sur fac-similé. Et le trou comblé a rendu plus que
la fiche qu'il débloquait :

- **une seconde carte**, `classement-par-valeurs-compensatrices`, tirée de pages que personne
  n'avait lues ;
- **trois affirmations du dossier du 26 août démenties sur pièce**, dont une qui n'aurait jamais
  été trouvée autrement : **le barème des 2 000 sujets n'existe pas.** Le mot « barème » ne
  figure nulle part dans l'article, « 2.000 » n'y apparaît qu'une fois, p. 170, comme population
  de rangement d'un cas, et le seul tableau de référence porte sur 1 000 candidats, p. 161. La
  fiche affirmait le contraire depuis neuf jours ;
- **le dispositif du test localisé** p. 117-128 et non p. 131-142, qui décrivent trois autres
  épreuves. La note du 26 août interdisait à la carte de décrire l'appareil : elle le peut
  désormais.

### La première autrice du corpus, et l'anomalie qui l'effaçait

Deux des cinq cartes sont signées **« Mme Henri Piéron »**. Jusqu'à cette nuit, **le corpus
n'affichait aucune autrice.**

**L'anomalie qui l'effaçait a sa cause, et elle est systématique.** Sur les pages d'article de
Persée, la mention affichée « Mme Henri Piéron » **pointe vers la notice d'autorité 49280**, qui
est intitulée « Piéron, Henri (1881-1964) ». Crossref en hérite comme déposant, le membre 2000
étant le programme Persée. Constaté sur deux articles distincts, 1922 et 1926, par deux lecteurs
et deux contrôleurs indépendants. **Toute notice bibliométrique portant sur cette autrice est
suspecte par défaut**, et la règle qui s'en déduit vaut au delà d'elle : la page de titre
imprimée fait foi, et elle se lit sur l'image.

**L'identité est rétablie, et elle est établie sur pièces, non fabriquée depuis un moteur de
recherche.** Mathilde Victorine Félicie Angenout, épouse d'Henri Piéron depuis le 25 octobre
1902, psychologue. Trois témoins ouverts et lus sur image : la notice 77 de Charle et Telkès,
*Les professeurs du Collège de France*, INRP 1988, p. 203, qui donne le mariage et écrit
« psychologue, elle collabora à ses travaux » ; Bernyer dans *L'année psychologique* de 1962,
qui distingue en bibliographie « PIÉRON (Mme H.) » de « PIÉRON (H.) » tout en nommant la première
**Mathilde Piéron** dans son corps ; et une chronique de la *Revue néo-scolastique* de Louvain de
1925, qui distingue typographiquement « par H. Piéron » et « par Mad. H. Piéron » dans une même
liste, contre-témoignage **contemporain** de la publication.

**Et la carte affiche pourtant la forme imprimée, pas le prénom.** C'est la décision la plus
stricte, et c'est le précédent Lahy du dépôt : la fiche de 1924 affiche « J.-M. Lahy » et non
« Jean-Maurice » parce que la signature fait foi. Aucun prénom de femme ne figure sur les deux
articles. L'identité rétablie va dans `attribution_note`, qui la dit en trois phrases, et
l'appareil de preuve dans `notes`, qui ne s'affiche pas.

**Une quatrième signature a été identifiée en cours de contrôle, et elle referme un angle mort
de la même nuit.** La « S. Korngold » qui cosigne l'article de 1931 est **Suzanne Korngold,
devenue Suzanne Pacaud**, cheffe du laboratoire de psychotechnique de la SNCF. Établi sur trois
pièces : Ribeill 1994 p. 117, qui la dit élève de Lahy à l'École pratique des hautes études puis
sa fidèle collaboratrice ; Turbiaux 1983 p. 984, qui liste l'article sous « (avec S. KORNGOLD) » ;
Ohayon 2019 § 13, qui donne les dates. **C'est exactement la figure que le balayage francophone
de la même nuit avait laissée en angle mort**, sans savoir qu'elle était déjà dans le lot sous
son nom de jeune fille.

### Le balayage francophone n'a rien rendu, et c'est le résultat

La cartographie d'ouverture du domaine déclarait son déséquilibre principal : HAL, Cairn,
OpenEdition Books et theses.fr **n'avaient jamais reçu la moindre requête** pour ce domaine. Ils
en ont reçu cette nuit, et **aucun candidat n'en est sorti**.

- **HAL**, huit requêtes. Le motif du rejet est constant et il vaut d'être écrit : ce que HAL
  indexe pour ce domaine est de la **recherche appliquée qui teste un modèle anglophone**, pas
  la source du modèle.
- **Cairn** est fermé, `HTTP 403` sur deux points d'entrée, défi anti-robot DataDome. Non
  contourné. **À traiter comme définitif tant qu'aucune autre voie n'est proposée**, et non
  comme un échec réseau à rejouer.
- **OpenEdition Books** est la seule des quatre à avoir rendu du texte intégral, et la voie qui
  fonctionne est de **parcourir les pages de collection, qui sont du HTML statique**, le moteur
  de recherche étant rendu côté client. Un candidat sérieux en est sorti, lu en entier, puis
  écarté : son objet est une catégorie de risque, pas un état de la personne.
- **theses.fr** ne sert qu'à **vérifier l'existence d'une thèse déjà nommée**, pas à découvrir
  un concept par mots-clés : son API n'a pas d'opérateur de phrase exacte et rend du bruit
  massif.

**Le constat qui en sort dépasse la nuit** : le canon francophone de la psychologie du travail
au sens strict du périmètre est mince, et ce qui manque le plus au domaine est anglophone ou
germanophone. Karasek et Theorell, Siegrist : aucune recherche n'a porté sur eux, et c'est
probablement le plus gros manque du domaine.

### Deux pistes que la cartographie désignait sont closes, avec leur motif

- **Le rapport `DTIC_ADA065892`**, que la cartographie d'ouverture appelait « la piste à ouvrir
  en premier au prochain passage, identifiant en main ». Ouverte, et close. Ce n'est pas un texte
  de Porter et Lawler : la page de titre, lue sur le dérivé image **sans suffixe** comme la règle
  du dépôt l'impose, porte « Paul F. Daspit, Capt USAF », mémoire de master, septembre 1978. Le
  tampon « DDC RECEIVED MAR 15 1979 » est une date d'enregistrement, **et le piège que le lot du
  23 août avait payé une fois a donc été évité cette nuit**. Le texte porte bien une contribution
  propre, mais ses résultats sont mitigés de l'aveu de l'auteur et aucune reprise n'a pu être
  trouvée.
- **Le numéro 344 du *Bulletin de psychologie***, « gisement à moitié dépensé » d'après la
  cartographie. Il ne l'est plus : le passage 11 en avait dépouillé les 55 articles pour un autre
  domaine, et le seul resté en suspens de ce côté-ci a été lu en entier cette nuit et écarté.
  **Aucun budget ne doit plus lui être consacré, par aucun des deux domaines.**

### Ce que le contrôle aveugle a réellement attrapé

| question | résultat sur cinq fiches |
|---|---|
| citation verbatim, à l'endroit annoncé | 5/5 dès le premier passage |
| attribution | 5/5 dès le premier passage |
| prose fidèle aux sources | 5/5 dès le premier passage |
| sources qui résolvent | 5/5 dès le premier passage |

**Aucun renvoi, pour la quatrième fois dans ce corpus, et sur le lot le plus gros des trois
précédents.** Ce n'est pas de l'indulgence : les cinq contrôleurs ont refait leur propre
recherche, ouvert les images des pages, et rendu six remarques hors mandat, dont trois qui
enrichissent le dépôt.

- **L'identification de Suzanne Korngold** vient d'un contrôleur, pas d'un lecteur.
- **Un contrôleur a trouvé une pièce que la carte ne citait pas** et qui confirme l'identité de
  l'autrice : la notice INRP de 1988.
- **Un contrôleur a relevé une nuance de mode dans un résumé sans la renvoyer** : la carte du
  classement écrit que le seuil d'élimination « suit » le marché de la main-d'œuvre, là où Lahy
  écrit qu'il « doit régler » la rigueur de la sélection, c'est-à-dire un énoncé normatif rendu
  en descriptif. Il l'a jugé soutenable, la page décrivant le mécanisme dans les deux sens.
  **La remarque n'a pas été corrigée, et le motif est de méthode** : la corriger aurait voulu
  dire que l'orchestrateur réécrive lui-même une prose qu'aucun contrôleur n'aurait relue, ce
  que le protocole interdit. Elle est portée à `RESTE-A-FAIRE.md` comme reprise courte, à
  trancher par un rédacteur puis un contrôleur.
- **Une erreur de pagination dans une source secondaire a été constatée contre l'imprimé** :
  Ribeill p. 125 arrête l'article de 1931 à la page 148, le folio imprimé donne 149, et la carte
  a raison contre lui.
- Deux remarques sans effet : un désaccord entre secondaires sur l'année de naissance de
  l'autrice, 1877 ou 1878, qu'aucune carte n'affiche ; et une généalogie du profil analytique
  remontant à Rossolimo et Galton, que la carte ne revendique nulle part.

### Le garde de projection s'est déclenché en local, sur le cas exact que le chantier E décrivait

**Un fichier projeté est resté en retard d'un enregistrement maître pendant quelques minutes, et
c'est le `git diff --exit-code src/content/generated/` de la clôture qui l'a vu.** Un
`corpus-deepener` a repoli son fichier **après** que la projection de la nuit eut été calculée : le
commit a donc emporté le maître dans son dernier état et la projection dans l'avant-dernier.
Quatre phrases de l'approfondissement de `attention-diffusee-et-selection` divergeaient entre les
deux.

**C'est exactement le défaut qui a fait vivre `effet-de-cadrage` deux jours avec deux phrases
divergentes**, découvert au passage 08 et corrigé au 02 septembre par le chantier E. Ici il n'a
duré que le temps d'un contrôle, et il n'a jamais atteint `main`. **La leçon qui s'ajoute** : le
`git diff --exit-code` de la §4 ne se lance pas une fois, il se relance **après** que le dernier
agent a rendu, et la projection se vérifie **idempotente** en la rejouant deux fois. C'est ce qui
a été fait, et la seconde exécution ne bouge plus.

### Une seule carte n'affiche aucune source secondaire, et c'est délibéré

Les deux passages précédents ont commencé à solder la dette des 87 avertissements « aucune
source secondaire affichée ». Cette nuit-ci en sert quatre sur cinq, et **elle refuse d'en servir
la cinquième**.

`classement-par-valeurs-compensatrices` n'en porte pas, et le motif est vérifiable : la recherche
plein texte de Persée sur « valeurs compensatrices » rend 28 résultats dont **un seul dans le
corpus psychotechnique, l'article de Lahy lui-même**, et le mot « compensation » est absent des
quatre secondaires ouvertes pour ce lot. **Une caution fausse vaut moins qu'un avertissement.**

Et la leçon du 3 septembre s'est appliquée cinq fois : **une source secondaire ouverte ne se
résume pas par son titre, et ce qu'elle n'atteste pas se dit.** Sur les neuf pièces ouvertes,
**aucune ne discute le concept de la carte à laquelle elle est rattachée** ; cinq nomment le
texte primaire, toutes en bibliographie ou en signalement. Chaque dossier de réception porte les
trois mêmes champs, ce que le corps établit, ce qu'il n'atteste pas, et si la pièce nomme ou non
le texte de la carte, et chaque carte servie le dit dans ses `notes`.

## Passage 11/15 — 2026-09-03

- branche      : `claude/zen-johnson-48i2i8` (imposée par la session, pas `main`). **Le travail du passage 10 est fusionné dans `main`**, pull request [#94](https://github.com/J-Rbs91/Curiosity/pull/94), commit de merge `7bc7e4f`, et **cette branche partait exactement de là** : constaté par `git log claude/zen-johnson-48i2i8..origin/main`, vide dans les deux sens. **Rien n'a été refait.** Le travail de la nuit est poussé sur cette branche. Pull request [#96](https://github.com/J-Rbs91/Curiosity/pull/96) vers `main`, ouverte à la clôture. Tant qu'elle n'est pas fusionnée, **la nuit suivante reprend depuis cette branche**, et non depuis `main`, sinon elle refera ce qui est déjà fait.
- phase        : **3 (enrichissement d'un domaine), et c'est la deuxième de la routine.** Condition A fausse, aucun domaine à zéro carte validée depuis le passage 06. Condition B fausse, `corpus:deepen` projetant 104 approfondissements pour 104 cartes et sa fin de sortie ne listant rien. La condition C décidait donc, et elle décidait seule.
- domaine      : **`sociology-of-work`**, désigné sans arbitrage. `behavioral-economics` ayant un enrichissement au journal daté du 2 septembre, il sort de la rotation ; aucun autre n'en a, donc le critère de repli s'applique et désigne celui qui a le moins de cartes validées, **sept, à égalité entre `sociology-of-work`, `work-psychology` et `systems-thinking`**, et l'ordre de `src/content/taxonomy.ts` tranche l'égalité en plaçant `sociology-of-work` en tête (ligne 72, contre 82 et 136). En son sein, les priorités 1 et 2 sont sans objet, les deux thèmes déclarés sans carte étant en sociologie des organisations et `corpus/map/queue.json` ne couvrant que ce même domaine : **la priorité 3 commande, les angles morts de `corpus/map/sociology-of-work.scouting.md`**.
- validées     : **4 — `predominance-du-conflit-sur-la-negociation` (Dassa 1983), `travail-sale-et-division-morale-du-travail` (Hughes 1958), `effet-societal` (Maurice, Sellier & Silvestre 1979), `classification-negociee-et-salaire-effectif` (Dubois 1982), les 4 avec citation**, toutes relues sur l'image de la page, **et les 4 en `PASS` au premier tour sur les quatre questions**. **Le domaine passe de 7 à 11 cartes** et devient le troisième du corpus par le volume. Le corpus passe de 104 à **108 cartes**.
- en review    : 0
- rejetées     : 0
- approfondies : **4 — les quatre cartes de la nuit**, la phase 3 se terminant par les approfondissements des cartes qu'elle vient de créer. 1 514 à 1 680 mots, aucun refus de projection, aucun renvoi. `corpus:deepen` projette **108 approfondissements pour 108 cartes**, 158 917 mots, 1 471 en moyenne, **et la file est de nouveau vide à la clôture, comme elle l'était au lever**.
- contrôles    : validate 0 erreur (112 enregistrements, 108 validés, 87 avertissements, **les quatre nouveaux portant tous sur un thème nouveau et aucun sur les sources**) · build 108 concepts · deepen 108/108 · `git diff --exit-code src/content/generated/` propre après reprojection · test 482/0 · lint 0 · audit : `Sociologie du travail` passe de **1 thème / 7 validés** à **1 thème / 11 validés**. Rien à drainer dans `src/content/fixtures/concepts.fixture.ts` : `corpus:build` n'a listé aucune entrée caduque, et aucun des quatre identifiants n'a d'homonyme d'échafaudage.
- commit       : `fe304e1` pour les quatre cartes et la cartographie, `f00a43e` pour les approfondissements et la projection.
- bloqué par   : **le serveur MCP `documentary`, en échec de connexion (`CONNECTION_CLOSED`) pour la sixième nuit consécutive.** Constat fait par appel réel avant le lot, et non sur la foi du journal : aucun outil `mcp__documentary__*` n'est exposé à la session. **Son retour du 1er septembre à 06h10 ne s'est toujours pas confirmé.** La nuit a donc travaillé sans vérification structurée de référence, par `WebSearch`, `WebFetch`, `curl`, l'API Crossref directe et l'API Unpaywall. **Deux textes ont été écartés pour cette seule raison**, Penissat 2009 et *Le regard sociologique*, faute d'en avoir pu lire une ligne de corps : la règle « une référence introuvable n'existe pas » a été appliquée durcie, et elle a coûté deux sources, pas une carte. **Second blocage, de dispositif, et il est identique à celui du passage 10** : `Task` n'était toujours pas exposé à l'orchestrateur, qui a lancé ses sous-agents en headless, un processus par maillon, `claude -p --agent <nom>` avec le prompt en stdin et les outils de chaque définition passés par `--allowedTools`. **Deux nuits de suite, donc : ce n'est pas un accident, c'est l'état du dispositif**, et la nuit suivante n'a pas à le rediagnostiquer.
- la nuit suivante prend : **phase 3, et `work-psychology`.** Les conditions A et B resteront fausses. `behavioral-economics` et `sociology-of-work` ont désormais un enrichissement au journal, daté du 2 et du 3 septembre, et sortent de la rotation jusqu'à ce que les autres soient passés ; aucun des neuf autres n'en a, donc le critère de repli s'applique de nouveau et désigne **celui qui a le moins de cartes validées : `work-psychology` et `systems-thinking` sont à égalité avec sept**, et l'ordre de `src/content/taxonomy.ts` tranche en plaçant `work-psychology` (ligne 82) avant `systems-thinking` (ligne 136). **C'est donc `work-psychology`.** En son sein, la priorité 1 est sans objet, la priorité 2 aussi, et **la priorité 3 commande : les angles morts de `corpus/map/work-psychology.scouting.md`**, dont la section « Quatre reprises laissées par le lot du 26 août » de `RESTE-A-FAIRE.md` tient déjà la liste avec l'accès constaté. La nuit se terminera par les approfondissements des cartes qu'elle aura créées.

### Ce que cette nuit a établi, en une phrase

La deuxième nuit de phase 3 rend quatre cartes au domaine désigné par la rotation, quatre `PASS`
au premier tour, **et elle solde la dette de sources secondaires d'un domaine entier** : les sept
cartes antérieures n'en affichaient aucune, les quatre nouvelles en portent chacune une, ouverte
et lue dans son corps.

### La dette de secondaires, soldée pour un deuxième domaine

Le passage 10 avait affiché **la première source secondaire du dépôt** après six lots où
l'avertissement « aucune source secondaire affichée » n'avait pas de remède. Cette nuit-ci
généralise le geste : **quatre cartes, quatre secondaires ou réceptions francophones ouvertes**,
et les seuls avertissements que le lot ajoute portent sur les thèmes nouveaux.

**Et la leçon du 2 septembre s'est appliquée quatre fois, dans le sens qui coûte.** Une source
secondaire ouverte ne se résume pas par son titre, et ce qu'elle **n'atteste pas** se dit :

- **Chapoulie 1997** porte sur la manière de faire de Hughes et **n'expose jamais le sale
  boulot** ; il avertit p. 108 que le privilège accordé aux positions de faible statut est
  seulement méthodologique.
- **Segrestin 2019** ne mentionne ni Dassa ni son article de 1983 : il **n'atteste rien** de sa
  réception, et la carte ne lui fait rien dire.
- **Saglio 2007** ne cite pas Dubois et impute le décrochage du salaire à une autre cause.
- **D'Iribarne 1991** n'est pas un commentaire favorable mais **une objection**, et il vise
  l'ouvrage de 1982, non l'article de 1979 que la carte porte.

**Conséquence à porter aux nuits qui iront chercher d'autres secondaires** : une secondaire vaut
pour ce que son corps établit, jamais pour la caution que son titre semble donner. Les quatre
réserves sont écrites en `notes`, et deux des trois sources en `consulted: partial` le sont pour
cette raison exacte.

### Ce que le contrôle aveugle a réellement attrapé

| question | résultat sur quatre fiches |
|---|---|
| citation verbatim, à l'endroit annoncé | 4/4 dès le premier passage |
| attribution | 4/4 dès le premier passage |
| prose fidèle aux sources | 4/4 dès le premier passage |
| sources qui résolvent | 4/4 dès le premier passage |

**Aucun renvoi, pour la troisième fois seulement dans ce corpus.** Ce n'est pas de l'indulgence :
les contrôleurs ont rendu trois remarques hors mandat, et **la première a été comblée plutôt
qu'étiquetée**.

- **Le `doi_isbn` de Dassa portait l'ISSN de la revue** là où l'article a son DOI propre. Le trou
  a été comblé : `10.3406/sotra.1983.1912` résolu 200 par Crossref **avant écriture**, notice
  concordante, DOI porté sur la fiche. C'est le test de la §3 du workflow appliqué dans le bon
  sens, et c'est le même geste que sur `fonctions-sociales-de-la-greve`.
- **Le titre de Dassa a trois états**, et la fiche suit l'imprimé : page de titre au pluriel
  « Conflits ou négociation ? », titres courants au singulier, Persée et Crossref ayant suivi les
  titres courants.
- La conclusion de Maurice, Sellier & Silvestre commence p. 362 et non 363 ; la page de la
  citation était juste.

**Un incident de dispositif, sur un piège déjà connu et déjà écrit.** Le verdict de la carte de
Dubois est sorti en JSON invalide, sur les guillemets doubles imbriqués repérés aux passages 07 et
08. Réparé par l'échappement seul, aucun caractère du contrôleur modifié. **La parade écrite reste
la bonne** : citer par fragments courts, ou rendre la portion omise par « […] ».

### La relecture sur image a décidé du périmètre, et pas seulement de la lettre

C'est le fait de méthode le plus important de la nuit, parce qu'il déplace ce que la règle sert à
faire.

**Chez Dubois, l'encadré méthodologique de la page 7 n'existe que sur l'image** : la couche texte
de Persée l'omet purement et simplement. C'est lui qui déclare que les quatre entreprises ne
prétendent pas être représentatives et que l'objet est le lien formation / qualification /
salaire. **C'est la pièce qui fait passer le test « une monographie n'est pas un concept »**, le
rejet que le périmètre de ce domaine annonçait comme le plus fréquent. Une lecture faite sur le
seul OCR aurait manqué non pas un mot, mais **ce qui décidait de l'admission de la fiche**.

Jusqu'ici, la relecture sur image servait à rattraper des écarts de lettre. Elle a servi ici à
trancher une frontière. Trois écarts de lettre ont été rattrapés par ailleurs : l'OCR de Persée
écrit « societal » sans accent à ses quatre occurrences chez Maurice, Sellier & Silvestre, et
« résultais » pour *résultats* chez Dassa p. 39. Et **le piège inverse s'est présenté une
troisième fois** : à la page 44 de Dassa, l'imprimé porte lui-même *trarail*, *sup* et un
« Laboratoire de Sociologie du Travail et des Relations **Proportionnelles** », que l'OCR
reproduit fidèlement et qui ne se recopient pas.

### Ce que les agents ont refusé d'écrire, et c'est encore le meilleur signe

- **Le chapeau liminaire d'un article n'est pas de son auteur.** Deux lecteurs ont écarté le
  passage le plus net de leur texte pour cette seule raison, chez Dassa p. 32 et chez Dubois p. 3.
  **Règle nouvelle et à porter** : rien sur la page ne permet de dire si un chapeau est de
  l'auteur ou de la rédaction, donc il ne se cite pas.
- **Une citation qui se retourne hors contexte.** La phrase de Dassa p. 39, « la grande entreprise
  est donc un handicap », 112 caractères et parfaitement citable, se lit hors contexte comme un
  handicap *pour l'entreprise* alors qu'elle est écrite du point de vue des grévistes.
- **Une définition trop longue ne se coupe pas de force.** La définition canonique de l'effet
  sociétal, p. 364, fait 225 caractères, sa meilleure coupe honnête 153 : écartée au profit d'une
  phrase de la p. 363 qui tient en 136 sans aucune coupe, et **conservée en entier dans les
  réserves**. Même geste chez Dubois, dont la récapitulation de la p. 10 a trois membres
  solidaires.
- **Une traduction publiée qu'on n'a pas ouverte ne se cite pas** : *Le regard sociologique*
  (EHESS, 1996) n'a pas été ouvert, et la carte de Hughes déclare sa traduction `in-house`.
- **Une paternité ne se déduit pas d'un titre.** « Effet sociétal » figure déjà au titre du
  rapport LEST d'octobre 1977 des mêmes auteurs ; l'article de 1979 ne le rattache à personne et
  n'en revendique pas la paternité, et l'`attribution_note` s'arrête là. De même, la distinction
  qualification de l'individu / de l'emploi n'est pas de Dubois, qui la donne pour acquise en
  renvoyant au CEREQ 1978 et à Salais 1976.

### Trois rectifications de méthode sur les plateformes, à porter telles quelles

Elles corrigent ou précisent des lignes écrites aux passages 04, 06 et 10 :

1. **Le motif d'URL de page de Persée n'est pas binaire.** Le passage 06 avait établi qu'il vaut
   `_T1_` ou `_F_` selon le fascicule. **Il vaut aussi `_T12_`**, constaté sur
   `socco_1150-1944_1997_num_27_1_1465`. La règle sûre est la seule qui reste : **il se lit sur la
   notice de l'article**, et il ne se présume dans aucun des trois sens.
2. **Le dérivé d'image le plus lisible de Persée est `_1000`, et demander plus grand rend plus
   petit.** `_1400` et `_2000` rendent un fichier inférieur à `_1000` (480 ko), `_710` fait
   154 ko. C'est, sur Persée, le pendant du plafonnement d'Internet Archive constaté au
   passage 10, et la leçon se généralise : **sur ces deux plateformes, le plus grand dérivé
   demandé n'est pas le meilleur.**
3. **Le `page_numbers.json` d'un item Internet Archive peut répondre vide**, et le contournement
   est le `_djvu.xml`. Sur `mentheirwork00hugh`, le décalage image / page imprimée est constant,
   n = page + 5, **établi par lecture et non par inférence** : c'est exactement le piège qui avait
   fait écrire une collation fausse à trois cartes au passage 04.

### Trois angles morts fermés, un qui reste ouvert et n'est pas un vide

**Fermés, et ils ne doivent plus recevoir de budget :**

- **La traduction Maspero 1976 de Braverman rend zéro résultat** sur Internet Archive. Avec les
  deux éditions anglaises de 1974 déjà vérifiées fermées en prêt numérique contrôlé, **la
  déqualification reste sans source primaire atteignable**. C'est un constat, pas une lacune à
  combler par autre chose.
- **Le numéro 344 du *Bulletin de psychologie* est clos négativement**, son sommaire dépouillé en
  entier, cinquante-cinq articles. Le seul qui méritait vérification, Labrousse p. 493-495, lu en
  texte intégral, rapporte son objet à un fait psychosocial individuel et **reste côté
  `work-psychology`** : la frontière écrite d'avance a tenu.
- **Dassa 1983 n'était que repéré**, jamais vérifié en accès, faute de budget au balayage
  d'ouverture. Il a rendu une carte, et c'était bien la reprise la moins chère du domaine.

**Ouvert, et c'est un échec réseau, pas un vide :** **Piore 1975**, sixième HTTP 429 cumulé sur le
bitstream MIT, plus 429 sur l'API CORE et sur Semantic Scholar. **Aucun `access-restricted-item`
n'a jamais été vu sur cet item** : le texte n'est pas fermé par nature, il est limité en débit. Il
se retente hors période de limitation, ou avec une clé d'API CORE si une nuit en obtient une.

### Une entrée de la file voisine a été consommée, et c'est écrit dans la file

`effet-societal` était le **rang 29 de `corpus/map/queue.json`**, la file de la sociologie des
organisations, et il a été instruit ici. Deux écarts avec ce que cette file anticipait, tous deux
inscrits dans son en-tête pour qu'une nuit de chantier B ne les redécouvre pas : **la source
primaire n'est pas l'ouvrage PUF de 1982 mais l'article fondateur de 1979**, servi en texte
intégral par Persée, ce qui rend caduque l'atteignabilité « FAIBLE À MOYENNE » inscrite pour le
livre ; et **la carte est rangée en sociologie du travail**, la frontière se tranchant par l'unité
dont le texte parle, le rapport social qui produit la hiérarchie et non l'organisation prise comme
structure de règles. L'`id` est pris, et le validateur refusera tout doublon.

### Ce que ce lot laisse ouvert sur ce domaine, et commande le prochain passage sur lui

- **Hughes, « Licence and Mandate »**, *Men and Their Work* ch. 6, p. 78-87, repéré par le lecteur
  **dans un volume déjà ouvert et vérifié**, délibérément non instruit pour ne pas écrire deux
  cartes sur un même texte dans un même lot. **C'est l'angle mort le moins cher du domaine.**
- **Touraine 1957**, *Revue économique* 8-5, Persée `reco_0035-2764_1957_num_8_5_407260`,
  **texte différent du Touraine 1955 clos au balayage d'ouverture**, non vérifié page à page.
- **Salais 1976**, accès vérifié 200, frontière non tranchée avec le hors-périmètre « statistique
  publique commentée sans thèse ».
- **Le salaire comme rapport de force reste à moitié ouvert** : une carte l'aborde désormais, par
  la classification, et non par le conflit salarial lui-même.

## Passage 10/15 — 2026-09-02

- branche      : `claude/zen-johnson-9itxcp` (imposée par la session, pas `main`). **Le travail des passages 07 à 09 est fusionné dans `main`**, y compris la suite documentaire [#92](https://github.com/J-Rbs91/Curiosity/pull/92) que le passage 09 laissait en suspens : `main` était au commit de merge `94b1086`, cette branche en part, et **rien n'a été refait**. Pull request [#93](https://github.com/J-Rbs91/Curiosity/pull/93) vers `main`, ouverte à la clôture, CI verte sur les trois checks (`corpus`, `app`, `gitleaks`), **puis fusionnée dans `main`** le 2 septembre à 06h17 UTC, commit de merge `00d7393`. **La nuit suivante repart donc de `main`**, et non de cette branche : tout le travail du passage 10 y est. Cette branche a été redémarrée depuis `main` après la fusion pour porter la présente correction, qui ne touche à aucune carte.

  **`main` a bougé pendant cette nuit, et il faut le savoir avant de repartir** : la pull request [#80](https://github.com/J-Rbs91/Curiosity/pull/80) y a fusionné `deploy-vps.yml`, un troisième workflow, pendant que le lot était en cours. La branche de la nuit a fusionné `main` sans conflit et porté la correction de la CI à ce troisième fichier — voir plus bas.
- phase        : **3 (enrichissement d'un domaine), et c'est la première de la routine.** Condition A fausse — aucun domaine à zéro carte validée depuis le passage 06. Condition B fausse — `corpus:deepen` projetait 100 approfondissements pour 100 cartes et sa fin de sortie ne listait rien. La condition C décidait donc, et elle décidait seule.
- domaine      : **`behavioral-economics`**, désigné sans arbitrage. Aucun domaine n'ayant jamais été enrichi, le journal n'en donne d'enrichissement pour aucun et le critère de repli s'applique : celui qui a le moins de cartes validées, **quatre**, seul à ce niveau. En son sein, les priorités 1 et 2 sont sans objet — les deux thèmes déclarés sans carte sont en sociologie des organisations, et `corpus/map/queue.json` ne couvre que ce même domaine —, donc **la priorité 3 commande : les angles morts de `corpus/map/behavioral-economics.scouting.md`**, dont le chantier D de `RESTE-A-FAIRE.md` tenait la liste chiffrée.
- validées     : **4 — `valeur-comme-fait-psychologique`, `critique-de-l-homo-oeconomicus` (Tarde 1902, t. I), `substitution-des-problemes-aux-secteurs`, `amenagement-onereux-du-monde-exterieur` (Albou 1962), les 4 avec citation**, toutes relues sur l'image de la page. Trois en `PASS` au premier tour, une au second. **Le domaine passe de 4 à 8 cartes validées et cesse d'être le moins doté du corpus.** Le corpus passe de 100 à **104 cartes**.
- en review    : 0
- rejetées     : 0
- approfondies : **4 — les quatre cartes de la nuit**, la phase 3 se terminant par les approfondissements des cartes qu'elle vient de créer. 1 452 à 1 681 mots, aucun refus de projection, aucun renvoi. `corpus:deepen` projette **104 approfondissements pour 104 cartes**, 152 648 mots, 1 468 en moyenne, **et la file est de nouveau vide à la clôture, comme elle l'était au lever**.
- contrôles    : validate 0 erreur (108 enregistrements, 104 validés, 83 avertissements, dont **deux nouveaux et attendus**, les deux cartes d'Albou n'affichant aucune source secondaire) · build 104 concepts · deepen 104/104 · `git diff --exit-code src/content/generated/` propre après reprojection · test 482/0 · lint 0 · audit : `Économie comportementale` passe de **1 thème / 4 validés** à **1 thème / 8 validés**. Rien à drainer dans `src/content/fixtures/concepts.fixture.ts` : `corpus:build` n'a listé aucune entrée caduque, aucun des quatre identifiants n'ayant d'homonyme d'échafaudage.
- commit       : la nuit a été commitée par étapes, six fois, chaque maillon poussé dès qu'il tenait debout ; `97286d7` pour la CI, `e264eaf` pour les quatre cartes, `90fc5e6` puis la projection finale pour l'application.
- bloqué par   : **le serveur MCP `documentary`, en échec de connexion (`CONNECTION_CLOSED`) pour la cinquième nuit consécutive.** Constat fait par appel réel avant le lot, et non sur la foi du journal, comme le passage 09 le demandait : aucun outil `mcp__documentary__*` n'est exposé à la session. Son retour du 1er septembre à 06h10 ne s'est pas confirmé. **La phase 3 a donc travaillé sans vérification structurée de référence**, par `WebSearch`, `WebFetch` et `curl` seuls, et le contrôle aveugle a résolu ses DOI par l'API Crossref directe. Aucune carte n'en a souffert, mais la règle « une référence introuvable n'existe pas » a été appliquée durcie, et c'est elle qui a laissé l'origine du syntagme d'Albou non tranchée. **Second blocage, de dispositif** : `Task` n'était pas exposé à l'orchestrateur, qui a lancé ses sous-agents en headless, un processus par agent, avec les outils que déclare chaque définition. Les deux premiers lecteurs ont rendu un refus d'écrire faute d'accès réseau avant que ce point ne soit corrigé, **et ce refus était le bon geste**.
- la nuit suivante prend : **phase 3, et le domaine que la règle désignera alors.** Les conditions A et B resteront fausses. Le journal donne désormais un enrichissement pour `behavioral-economics`, daté du 2 septembre, donc **il sort de la rotation jusqu'à ce que tous les autres soient passés** ; aucun autre domaine n'ayant d'enrichissement au journal, le critère de repli s'applique de nouveau et désigne **le domaine qui a le moins de cartes validées : `sociology-of-work`, `work-psychology` et `systems-thinking` sont à égalité avec sept**, et l'ordre de `src/content/taxonomy.ts` tranche cette égalité — il place `sociology-of-work` avant `work-psychology`, tous deux avant `systems-thinking`. **C'est donc `sociology-of-work`.** En son sein, la priorité 1 est sans objet (ses thèmes portent tous une carte), la priorité 2 aussi (`queue.json` ne couvre que la sociologie des organisations), et **la priorité 3 commande : les angles morts de `corpus/map/sociology-of-work.scouting.md`**. La nuit se terminera par les approfondissements des cartes qu'elle aura créées.

### Ce que cette nuit a établi, en une phrase

La première nuit de phase 3 rend quatre cartes au domaine le moins doté du corpus, qui cesse de
l'être, et elle affiche **la première source secondaire du dépôt** après six lots où l'avertissement
« aucune source secondaire affichée » n'avait pas de remède.

### La source secondaire, et pourquoi elle vaut plus que son volume

**C'est le fait dominant de la nuit, et il solde une faiblesse structurelle vieille de six lots.**
Jean Milet, « Gabriel Tarde (1843-1904) : Le créateur de la psychologie économique », *Bulletin de
psychologie* 35(357), 1982, p. 907-913, a été **ouvert en entier, ses sept pages sur sept lues sur
l'image**, notes de bas de page comprises, aucune en OCR seul. Elle est portée en
`francophone-reception` sur les deux cartes de Tarde, **qui ne déclenchent plus l'avertissement**.

**Mais elle est portée avec sa réserve, et la réserve est ce qui a demandé le plus de soin.** Milet
est un tardien qui plaide pour son auteur, dans la revue qui servait alors d'organe à la
psychologie économique française, et il renvoie trois fois à son propre ouvrage de 1970 comme appui
de démonstration. **Il récuse lui-même la lecture large de son titre**, page 909 : « l'idée de
fonder l'économie sur la psychologie [...] était dans l'air à cette époque », et il nomme Schmoller,
Wagner et Menger comme chefs d'écoles qui « arborent le titre de psychologie économique » avant
Tarde, puis Bagehot, Royce, Baldwin et Giddings. Ce qu'il revendique tient dans une seule phrase
adversative, et sa conclusion de la page 913 ne dit plus créateur mais « un initiateur ».

**Conséquence appliquée, et vérifiée sur les quatre textes** : une carte qui écrirait que Tarde est
le fondateur, le créateur ou le père de la psychologie économique sur la foi de Milet écrirait un
faux, que Milet dément à la page 909 de l'article dont le titre semble l'autoriser. Ni les cartes,
ni leurs approfondissements ne l'écrivent. **Une source secondaire ouverte ne se résume pas par son
titre**, et c'est la leçon à porter aux nuits qui iront en chercher d'autres : le titre d'un article
est une notice bibliographique, pas une thèse reçue.

### Ce que le contrôle aveugle a réellement attrapé

| question | résultat sur quatre fiches |
|---|---|
| citation verbatim, à l'endroit annoncé | 4/4 dès le premier passage |
| attribution | **3/4 au premier passage** |
| prose fidèle aux sources | 4/4 dès le premier passage |
| sources qui résolvent | 4/4 dès le premier passage |

**Un seul renvoi, et il portait sur ce que ce corpus surveille le plus.** Le contrôleur d'
`amenagement-onereux-du-monde-exterieur` a établi que le syntagme « aménagement onéreux du monde
extérieur » circule comme la définition de l'économie politique par **Raymond Barre**, quand la
carte le présentait comme la formule d'Albou : `attribution: douteuse`, `REWORK`.

**Le renvoi est parti au lecteur primaire et non au rédacteur**, la question étant documentaire et
non rédactionnelle. Ce que le lecteur a établi : « Barre » est **absent des 81 pages**, la page 11
ne porte **aucune note ni aucun appel de note**, la seule dette d'économiste inscrite est Robbins
page 12, et le manuel de Barre est daté de sept ans avant l'article. **Ce qu'il n'a pas pu établir**
: le texte de Barre lui-même, qu'aucune des six routes essayées n'a ouvert. La carte est passée au
second tour avec `authorship` ramené de `SOLE_AUTHOR` à `ASSOCIATED_WITH`, et **elle n'écrit ni
qu'Albou a forgé la formule, ni qu'il l'emprunte** : les deux sont également non établies.

**Un piège d'OCR annoncé a été rencontré et bien tranché.** Le contrôleur de
`critique-de-l-homo-oeconomicus` a vu la couche ABBYY donner « œconomicus » là où l'imprimé porte
« æconomicus », et **il a tranché sur l'image en faveur de la fiche** au lieu de conclure à un
écart. C'est le comportement que les cinq lots précédents cherchaient à obtenir.

### Ce que les agents ont refusé d'écrire, et c'est encore le meilleur signe

- **Que Tarde soit le fondateur de la discipline**, sur aucune des deux cartes ni des deux
  approfondissements, Milet le démentant lui-même.
- **Qu'Albou ait forgé le syntagme**, et symétriquement **qu'il l'emprunte à Barre** : les deux
  sont non établies, et la carte s'arrête à ce qui l'est, le transfert vers la psychologie.
- **Le mot « conduite » sur les cartes de 1962**, absent du texte, qui dit « comportement »
  vingt-huit fois. **C'est ce mot qui écarte le doublon de fond** avec
  `definition-de-la-psychologie-economique`, tirée de l'article de 1982 : le risque n'était pas le
  doublon d'`id`, que le validateur refuse, mais le doublon de fond sous un autre nom.
- **Toute source secondaire sur les deux cartes d'Albou**, aucune n'ayant été ouverte. Les deux
  avertissements de `corpus:validate` qui en résultent sont le compte rendu exact de leur dossier,
  et ils ne se comblent pas.

### Deux rectifications de méthode sur Persée, à porter telles quelles

Elles corrigent des lignes écrites au passage 06 et reprises depuis :

1. **`curl` n'est pas réinitialisé par Persée sur le chemin `/doc/page/`.** Les resets rencontrés
   venaient du **proxy d'agent** (`ws_closed_mid_exchange`, tunnel fermé en cours d'échange), et la
   reprise avec relances a obtenu les 81 pages d'Albou en `HTTP 200`. La cause n'était pas là où le
   passage 06 l'avait placée.
2. **L'endpoint image d'Internet Archive est plafonné** : les dérivés `_1500` et `_2000` rendent le
   même fichier. Demander plus grand ne sert à rien.

Ce qui se confirme, en revanche : **le PDF complet `docAsPDF` de Persée répond `403`** — corps
« This resource is protected by altcha », constaté par trois appels successifs, non contourné —, et
le recoupement se fait donc sur l'image de page.

### Ce que la phase 3 a coûté et rendu, première mesure

**Quatre cartes et quatre approfondissements dans la même nuit**, ce qu'aucune phase 1 ni phase 2
n'avait fait. Le lot visait quatre cartes et en a rendu quatre, toutes citées, ce qui tient la règle
« deux cartes solides valent mieux que huit fragiles » sans avoir eu à s'en servir.

**Le coût de surveillance reste nul, et la courbe du passage 09 se prolonge en phase 3** : aucun
agent n'a eu besoin d'un « écris maintenant », ni les quatre rédacteurs d'approfondissement, ni la
chaîne documentaire. La contre-mesure du chantier C reste écrite sans avoir servi depuis le
passage 07.

**Deux rédacteurs d'approfondissement ont corrigé leur texte après avoir rendu leur compte rendu**,
comme au passage 08. **La parade tient** : reprojeter une dernière fois avant les contrôles de
fermeture, ce qui a été fait, et non projeter dès le dernier compte rendu.

### Le chantier E est fermé, et c'était le mandat de la phase 3

`ci.yml` et `pages.yml` lançaient `corpus:build` puis `git diff --exit-code src/content/generated/`,
ce qui avait l'air de couvrir tout le répertoire projeté. **Mais `corpus:build` n'écrit que
`concepts.generated.ts`** : `deepenings.generated.ts` n'est écrit que par `corpus:deepen`, que la CI
ne lançait pas. Le garde existait, il ne gardait qu'une moitié, et c'est par là qu'une divergence
réelle de l'approfondissement d'`effet-de-cadrage` a vécu trois jours dans le dépôt, du 29 au
31 août.

**Les workflows lancent désormais les deux projections avant le diff**, et le motif est écrit en
commentaire à côté de la correction pour qu'il ne se reperde pas. Contrôle fait sur l'état
courant : build 104, deepen 104, diff propre. **Les trois nuits de phase 2 n'avaient pas mandat d'y
toucher ; la phase 3, qui écrit des cartes et des approfondissements dans la même nuit, l'avait, et
c'est elle que ce trou aurait coûté le plus cher.**

**Ils sont trois, et non deux, et la nuit l'a appris après avoir ouvert sa pull request.** `main` a
bougé pendant le passage : la pull request [#80](https://github.com/J-Rbs91/Curiosity/pull/80) y a
fusionné un troisième workflow, `deploy-vps.yml`, **qui porte le même garde à moitié**. La branche
de la nuit a donc fusionné `main` — sans conflit — et la correction y a été portée aussi.
**C'est là qu'elle vaut le plus cher** : sur le chemin de déploiement, une projection divergente ne
serait pas seulement invisible, elle serait mise en ligne. **Leçon à porter : un garde de
projection se cherche dans tous les workflows, pas dans ceux qu'on connaît**, et un `git grep` sur
`corpus:build` dans `.github/` le dit en une commande.

### Ce qui reste ouvert sur ce domaine, et commande le prochain passage sur lui

- **Barre 1959 reste fermé après six routes essayées**, et c'est lui qui trancherait l'origine du
  syntagme. L'API Google Books répond `429`, Internet Archive n'a pas l'ouvrage.
- **La position de Reynaud dans la querelle n'a jamais été ouverte.** La pièce d'Albou porte
  l'attaque, aux pages 7 et 10, et rien de la réponse.
- **La critique du programme de Katona, annoncée au chapitre IV d'Albou 1962, n'est pas instruite**,
  et c'est **la voie francophone ouverte vers Katona**, dont les deux ouvrages sont vérifiés fermés
  en prêt numérique.
- **La troisième carte de Tarde, sur les prix**, reste non citable : sa matière n'est vue qu'en
  couche OCR dégradée du tome second.
- **L'effet de dotation reste hors lot**, faute d'un thème qui puisse le porter sans reposer sur une
  seule équipe d'auteurs.

## Passage 09/15 — 2026-09-01

- branche      : `claude/zen-johnson-ilrf7b` (imposée par la session, pas `main`). **Le travail du passage 08 est fusionné dans `main`** (PR [#89](https://github.com/J-Rbs91/Curiosity/pull/89) puis [#90](https://github.com/J-Rbs91/Curiosity/pull/90), commit de merge `ffdb1d2`), et cette branche partait de `main` à jour, à ce commit : rien n'a été refait. Pull request [#91](https://github.com/J-Rbs91/Curiosity/pull/91) vers `main`, ouverte à la clôture, CI verte sur les trois checks (`corpus`, `app`, `gitleaks`), **puis fusionnée dans `main`** le 1er septembre à 06h09 UTC, commit de merge `08c2093`. **La nuit suivante repart donc de `main`**, et non de cette branche : tout le travail du passage 09 y est. Une suite documentaire, [#92](https://github.com/J-Rbs91/Curiosity/pull/92), rouvre la même branche depuis `main` après la fusion pour porter deux corrections aux fichiers d'état — la fusion elle-même, et ce que la nuit disait du serveur `documentary`. Elle ne touche à aucune carte. **Si elle n'est pas fusionnée, la nuit suivante la lit avant de partir de `main`** : la ligne « bloqué par » ci-dessous en dépend.
- phase        : 2 (approfondissements), **troisième et dernière nuit de phase 2**. Condition A fausse — aucun domaine à zéro carte validée depuis le passage 06. Condition B vraie au lever de la nuit — `corpus:deepen` listait deux cartes sans approfondissement — et elle décidait seule. Aucune ouverture, aucune nouvelle carte, aucune recherche documentaire. **Elle est fausse à la fermeture, pour la première fois depuis le passage 06.**
- domaine      : aucun. Les deux cartes servies relèvent de deux domaines, psychologie du travail et operations management.
- validées     : 0 — une nuit de phase 2 n'écrit aucune carte. Le corpus reste à **100 cartes validées**, inchangé.
- en review    : 0
- rejetées     : 0
- approfondies : **2 — `trois-etats-psychologiques-critiques` (psychologie du travail, 1 535 mots) et `trois-sigmas-arbitrage-de-cout` (operations management, 1 443 mots).** Deux agents, deux textes, aucun refus de projection, aucun renvoi, aucun « écris maintenant ». **La file passe de 2 à 0** : `corpus:deepen` projette **100 approfondissements pour 100 cartes validées**, 146 324 mots, 1 463 en moyenne, et sa fin de sortie ne liste plus rien. **Les onze domaines sont entièrement servis.** Le chantier A de `RESTE-A-FAIRE.md`, ouvert le 23 août et remonté à trente-quatre cartes le 28, est clos.
- contrôles    : validate 0 erreur (104 enregistrements, 100 validés, 81 avertissements) · build à jour, `git diff --exit-code src/content/generated/` propre avant reprojection puis reprojeté à la clôture · deepen 100/100 · test 482/0 · lint 0 · audit inchangé, ce qui est le résultat attendu d'une nuit qui ne crée aucune carte. Rien à drainer dans `src/content/fixtures/concepts.fixture.ts` : `corpus:build` n'a listé aucune entrée caduque.
- commit       : `ad84359` pour le premier texte ; la nuit a été commitée par étapes, voir la branche.
- bloqué par   : rien pour le travail de la nuit, qui était le plus court de la routine. **Le serveur MCP `documentary` a été en échec de connexion (`CONNECTION_CLOSED`) pendant toute la nuit, pour la quatrième consécutive**, sans conséquence ici, un `corpus-deepener` n'ouvrant aucune source. **Il est revenu à 06h10 UTC, après la fusion**, et il a résolu une référence réelle : le DOI `10.3389/fpsyg.2021.785721` de la reprise 3 du chantier D rend `reachable: true`, `conclusive: true`, aucun écart sur Baratgin, Godin et Jamet 2022. **Mais il a disparu et réapparu trois fois en quelques minutes pendant ce contrôle** : il bat, il n'est pas rétabli. La nuit suivante le constate elle-même avant de s'y fier, et ne tient pas son retour pour acquis sur la foi de cette ligne. **La phase 3 en dépend** : `corpus-scout`, `corpus-primary-reader` et `corpus-blind-reviewer` s'appuient tous les trois sur ses outils de recherche et de vérification de référence. Sans lui, une nuit peut encore travailler par `WebSearch` et `WebFetch`, mais elle perd la vérification de référence, et la règle « une référence introuvable n'existe pas » se durcit d'autant : dans le doute, la carte ne se publie pas.
- la nuit suivante prend : **phase 3, et c'est la première.** Condition A fausse, condition B désormais fausse : la condition C est vraie. La §2 désigne la cible par une règle et non par une préférence. **Aucun domaine n'a jamais été enrichi par la routine** — les passages 01 à 06 étaient des ouvertures, les 07 à 09 des nuits de phase 2 sans domaine — donc le journal ne donne d'enrichissement pour aucun, et le critère de repli s'applique : **le domaine qui a le moins de cartes validées, soit `behavioral-economics` avec quatre**, seul à ce niveau (les suivants en portent sept). En son sein, la priorité 1 est sans objet — les deux thèmes déclarés sans carte, `autorite-domination` et `apprentissage-organisationnel`, sont en sociologie des organisations, pas ici — et la priorité 2 aussi, `corpus/map/queue.json` ne couvrant que la sociologie des organisations. **C'est donc la priorité 3 qui commande : les angles morts de `corpus/map/behavioral-economics.scouting.md`**, et le chantier D de `RESTE-A-FAIRE.md` en tient déjà la liste chiffrée. Les deux cartes de Tarde y sont **la reprise la moins chère du dépôt** : la lecture primaire est faite, complète et rendue, les deux citations relues sur l'image du feuillet, et il ne manque que la rédaction et le contrôle aveugle. En phase 3, la nuit se termine par les approfondissements des cartes qu'elle vient de créer.

### Ce que cette nuit a établi, en une phrase

Deux textes suffisent à clore un chantier qui en comptait trente-quatre quatre nuits plus tôt :
chaque carte du corpus a désormais son approfondissement, et la phase 2 n'a plus d'objet.

### Ce que les trois nuits de phase 2 auront rendu, mesuré

**Trente-quatre cartes servies en trois nuits, du 29 août au 1er septembre.** Seize au passage 07,
seize au passage 08, deux ici. Le plafond de seize s'est tenu deux nuits de suite, et la troisième
n'avait plus que le reliquat à prendre. Les approfondissements projetés passent de 66 à **100**, et
le total de mots de 96 000 environ à **146 324**. Aucune des trois nuits n'a subi de refus de
projection ni de renvoi.

**Le coût de surveillance a disparu au fil des trois nuits, et la courbe est nette** : sept agents
sur huit ont eu besoin d'un « écris maintenant » au passage 06, quatre sur seize au passage 07,
aucun sur seize au passage 08, aucun sur deux ici. La contre-mesure du chantier C reste écrite,
mais elle ne sert plus en phase 2 ; **c'est en phase 1 et en phase 3 qu'elle vaut**, là où un agent
télécharge, océrise et attend le réseau.

**Une nuit de phase 2 est bornée par sa file, pas par son plafond.** Celle-ci a servi deux cartes
en une fraction de sa durée disponible et s'est arrêtée là, la §2 lui interdisant d'ouvrir ou de
créer quoi que ce soit. C'est le comportement attendu : la première condition vraie décide seule,
et une nuit courte vaut mieux qu'une nuit qui déborde sur la phase suivante sans en avoir le
mandat.

### Ce qui reste ouvert derrière la phase 2, et que la phase 3 hérite

**Le garde de la CI ne couvre toujours qu'une moitié du répertoire projeté.** `ci.yml` et
`pages.yml` lancent `corpus:build` puis `git diff --exit-code src/content/generated/`, mais
`corpus:build` n'écrit que `concepts.generated.ts` : `deepenings.generated.ts` n'est écrit que par
`corpus:deepen`, que la CI ne lance pas. Le trou a laissé passer une divergence réelle du 29 au
31 août, corrigée au passage 08. **Il n'a pas été bouché cette nuit non plus** : une nuit de
phase 2 n'a pas mandat de toucher à la CI, et c'est resté vrai jusqu'à sa dernière. Chantier E de
`RESTE-A-FAIRE.md`, deux lignes. **La phase 3 écrit des cartes et des approfondissements dans la
même nuit : c'est elle qui rendra ce trou le plus coûteux**, et elle a le mandat de le boucher.

**La dette de sources secondaires, elle, ne bougera qu'en phase 3.** Les trente-quatre textes
servis en trois nuits déclarent presque tous l'absence de source secondaire ouverte, plusieurs en
nommant précisément ce qu'il faudrait ouvrir. Un `corpus-deepener` n'y peut rien par construction.
**Elle devient la difficulté dominante dès la nuit suivante**, et elle suppose que le serveur
`documentary` réponde — voir la ligne « bloqué par » : il a répondu une fois à 06h10, et il bat.

## Passage 08/15 — 2026-08-31

- branche      : `claude/zen-johnson-jbbigs` (imposée par la session, pas `main`). **Le travail du passage 07 est fusionné dans `main`** (PR [#83](https://github.com/J-Rbs91/Curiosity/pull/83), commit de merge `f72ddc1`), et cette branche partait de `main` à jour, au commit `1929441` : rien n'a été refait. Pull request [#89](https://github.com/J-Rbs91/Curiosity/pull/89) vers `main`, ouverte à la clôture, **puis fusionnée dans `main`** le 31 août à 06h04 UTC, commit de merge `74e74af`, CI verte sur les trois checks (`corpus`, `app`, `gitleaks`). **La nuit suivante repart donc de `main`**, et non de cette branche : tout le travail du passage 08 y est. Tant qu'elle n'est pas fusionnée, **la nuit suivante reprend depuis cette branche**, et non depuis `main`.
- phase        : 2 (approfondissements), **deuxième nuit de phase 2**. Condition A fausse — aucun domaine à zéro carte validée depuis le passage 06. Condition B vraie — `corpus:deepen` listait 18 cartes sans approfondissement en début de nuit, et elle décidait seule. Aucune ouverture, aucune nouvelle carte, aucune recherche documentaire.
- domaine      : aucun. La file du script traverse les domaines : les seize cartes servies relèvent de cinq domaines (science de la décision 5, operations management 3, psychologie du travail 3, sociologie du travail 3, économie comportementale 2).
- validées     : 0 — une nuit de phase 2 n'écrit aucune carte. Le corpus reste à **100 cartes validées**, inchangé.
- en review    : 0
- rejetées     : 0
- approfondies : **16 — deux lots pleins de huit**, le plafond de la nuit. Lot 1 : `heuristiques-de-jugement`, `mecanismes-de-l-objectif`, `mobilite-et-segmentation-de-l-emploi`, `niveaux-de-rationalite-economique`, `normatif-descriptif-prescriptif`, `objectif-specifique-et-difficile`, `penalite-de-rupture`, `penser-a-partir-des-valeurs`. Lot 2 : `precarite-des-trajectoires`, `regle-de-commande-a-deux-niveaux`, `regle-lineaire-de-decision`, `savoir-ouvrier-mis-en-regles`, `seuil-d-insatisfaction-salariale`, `seuils-de-rupture-et-d-ajustement`, `theorie-des-perspectives`, `theories-normatives-du-choix-sous-risque`. **Seize agents, seize textes, aucun refus de projection, aucun renvoi.** La file passe de **18 à 2**, et les approfondissements projetés de 82 à **98** (143 346 mots, 1 463 en moyenne).
- contrôles    : validate 0 erreur (104 enregistrements, 100 validés, 81 avertissements) · build à jour, `git diff --exit-code src/content/generated/` **propre après reprojection** · test 482/0 · lint 0 · audit inchangé, ce qui est le résultat attendu d'une nuit qui ne crée aucune carte. Rien à drainer dans `src/content/fixtures/concepts.fixture.ts` : `corpus:build` n'a listé aucune entrée caduque, et une nuit de phase 2 ne peut pas en produire.
- commit       : la nuit a été commitée par étapes, à mesure que les textes tombaient ; voir la branche.
- bloqué par   : rien pour le travail de la nuit. Deux constats, en revanche, qui ne sont pas de son fait. **La nuit du 30 août n'a pas eu lieu** : le journal saute du passage 07, daté du 29, à celui-ci, daté du 31, et aucun commit de la routine ne porte la date manquante. Le compteur suit les passages, pas le calendrier, et il n'a donc pas été avancé pour elle. **Le serveur MCP `documentary` était toujours en échec de connexion** (`CONNECTION_CLOSED`), pour la troisième nuit consécutive : sans conséquence ici, un `corpus-deepener` n'ouvrant aucune source, mais il redeviendra bloquant dès qu'une nuit de phase 3 cherchera une secondaire.
- la nuit suivante prend : **phase 2 une dernière fois, puis phase 3.** Deux cartes restent sans approfondissement, `trois-etats-psychologiques-critiques` (psychologie du travail) et `trois-sigmas-arbitrage-de-cout` (operations management). Un lot de deux les sert, et **la condition B devient fausse pour la première fois depuis le passage 06.** La nuit suivante enchaîne alors sur la phase 3, dont la §2 désigne la cible : le domaine dont le journal donne l'enrichissement le plus ancien, et en son sein d'abord les thèmes déclarés sans aucune carte validée, que `corpus:audit` liste en fin de sortie — **ils ne sont plus que deux, `autorite-domination` et `apprentissage-organisationnel`**, tous deux en sociologie des organisations, `reaction-insatisfaction` ayant été comblé entre-temps. La file est celle de `npm run corpus:deepen`, en fin de sortie, et elle fait foi contre tout fichier.

### Ce que cette nuit a établi, en une phrase

La routine sert seize approfondissements pour la deuxième nuit consécutive, vide le chantier à
deux cartes près, et la phase 2 touche à sa fin.

### Ce que la nuit a trouvé sans le chercher : la projection avait dérivé de son enregistrement maître

**Le premier `npm run corpus:deepen` de la nuit, lancé pour constater l'état, a rendu un fichier
différent de celui qui était commité.** L'approfondissement d'`effet-de-cadrage` avait été corrigé
dans `corpus/deepenings/` au passage 07, au commit `c84eac6`, sans être reprojeté : deux phrases
disaient « programme » dans `src/content/generated/deepenings.generated.ts` là où l'enregistrement
maître dit « option ». Le lecteur de l'application voyait donc un texte que le dépôt ne portait
plus.

**Aucune CI ne pouvait l'attraper, et c'est le point qui resservira.** Le workflow lance
`npm run corpus:build` puis `git diff --exit-code src/content/generated/`, ce qui a l'air de
couvrir tout le répertoire projeté. Mais `corpus:build` n'écrit que `concepts.generated.ts` :
`deepenings.generated.ts` n'est écrit que par `corpus:deepen`, que la CI ne lance pas. **Le garde
existe, il ne garde qu'une moitié du répertoire.** Le remède tient en une ligne dans les deux
workflows, `ci.yml` et `pages.yml` ; il n'a pas été posé cette nuit, une routine de phase 2
n'ayant pas mandat de toucher à la CI, et il est inscrit au chantier E de `RESTE-A-FAIRE.md`.
La dérive elle-même a été corrigée au premier commit de la nuit.

### Ce que la deuxième nuit de phase 2 confirme, et ce qu'elle corrige

**Le plafond de seize se tient, et il se tient sans surveillance.** Comme au passage 07, les deux
lots de huit ont rendu entiers. **Aucun agent n'a eu besoin d'un « écris maintenant »** cette nuit,
contre quatre sur seize au passage 07 et sept sur huit au passage 06 : la relance, qui était le
coût dominant des nuits d'ouverture, a disparu des nuits de phase 2. La durée moyenne d'un agent
s'est établie autour de cinq minutes, la plus longue à six.

**Un agent peut corriger son texte après avoir rendu son compte rendu, et il faut projeter
après lui, pas avant.** L'agent d'`objectif-specifique-et-difficile` a retiré, une fois son
rapport remis, deux guillemets imbriqués que l'échappement JSON faisait trébucher — le cas repéré
au passage 07 —, en remplaçant la portion citée par « […] » et en rendant le sens omis en français.
La projection du lot 1 avait déjà eu lieu : elle a été refaite à la clôture. **La parade est de
reprojeter une dernière fois avant les contrôles de fermeture**, ce qui a été fait, et non de
projeter dès le dernier compte rendu.

### La faiblesse structurelle, inchangée, et désormais mesurable

**Les seize textes déclarent, presque tous, l'absence de source secondaire ouverte**, et plusieurs
le disent maintenant avec une précision qui vaut plan de travail : `mobilite-et-segmentation-de-l-emploi`
renvoie aux travaux que Grelet et Mansuy créditent elles-mêmes ; `savoir-ouvrier-mis-en-regles`
nomme le Braverman de 1974 comme la source du vocabulaire courant du commentaire, sans l'avoir
ouvert ; `seuils-de-rupture-et-d-ajustement` renvoie à l'article de 1957 du même auteur, connu par
sa seule notice. **Un `corpus-deepener` n'y peut rien**, il n'ouvre aucune source. Cette dette ne
se paiera qu'en phase 3, sur des reprises courtes, et le chantier D de `RESTE-A-FAIRE.md` en tient
la liste. **Elle deviendra la difficulté dominante de la routine dès la nuit d'après la
suivante**, et elle suppose que le serveur `documentary` réponde.

**Ce que les textes ont refusé d'écrire reste le meilleur signe de leur qualité.** Trois refus
méritent d'être notés parce qu'ils portent sur des points qu'un texte pressé aurait comblés :
`regle-lineaire-de-decision` ne dit rien de la démonstration du résultat, l'annexe qui la porte
manquant à l'exemplaire numérisé ; `theorie-des-perspectives` refuse de souder l'aversion aux
pertes à la citation affichée, faute de verbatim ; `normatif-descriptif-prescriptif` ne nomme pas
le métier de deux des trois directeurs du volume, que le texte laisse deviner sans le dire.

## Passage 07/15 — 2026-08-29

- branche      : `claude/zen-johnson-a8t77x` (imposée par la session, pas `main`). **Le travail du passage 06 est fusionné dans `main`** (PR [#82](https://github.com/J-Rbs91/Curiosity/pull/82), commit de merge `973db4d`), et cette branche partait de `main` à jour, à ce commit : rien n'a été refait. Pull request [#83](https://github.com/J-Rbs91/Curiosity/pull/83) vers `main`, ouverte à la clôture, **puis fusionnée dans `main`** le 29 août à 06h35 UTC, commit de merge `f72ddc1`, CI verte sur les trois checks (`corpus`, `app`, `gitleaks`). **La nuit suivante repart donc de `main`**, et non de cette branche : tout le travail du passage 07 y est.
- phase        : 2 (approfondissements). **Première nuit de phase 2 de la routine.** La condition A est fausse depuis le passage 06, aucun domaine n'étant vide ; `corpus:deepen` listait 34 cartes sans approfondissement, la condition B était donc vraie et elle décidait seule. Aucune ouverture, aucune nouvelle carte, aucune recherche documentaire.
- domaine      : aucun. La file du script traverse les domaines et ne se range pas par domaine : les seize cartes servies relèvent de six domaines (operations management 4, sociologie du travail 4, science de la décision 3, économie comportementale 2, psychologie du travail 2, sociologie des organisations 1).
- validées     : 0 — une nuit de phase 2 n'écrit aucune carte. Le corpus reste à **100 cartes validées**, inchangé.
- en review    : 0
- rejetées     : 0
- approfondies : **16 — deux lots pleins de huit**, le plafond de la nuit. Lot 1 : `absorber-les-fluctuations-de-commandes`, `analyse-des-groupes-professionnels`, `asservissement-des-activites-hors-travail`, `attente-du-poste-aval`, `cause-de-hasard-et-cause-assignable`, `cinq-dimensions-de-l-emploi`, `classement-multicritere-electre`, `conduite-economique`. Lot 2 : `critique-de-l-utilite-esperee-subjective`, `definition-de-la-psychologie-economique`, `division-sexuelle-et-rapports-de-sexe`, `effet-de-cadrage`, `flanerie-systematique`, `fonctions-sociales-de-la-greve`, `force-du-besoin-de-developpement`, `fragilite-d-un-ordonnancement-optimal`. **Seize agents, seize textes, aucun refus de projection, aucun renvoi.** La file passe de **34 à 18**, et les approfondissements projetés de 66 à **82** (119 639 mots, 1 459 en moyenne).
- contrôles    : validate 0 erreur (104 enregistrements, 100 validés, 80 avertissements) · build à jour, `git diff --exit-code src/content/generated/` **propre** · test 480/0 · lint 0 · audit inchangé, ce qui est le résultat attendu d'une nuit qui ne crée aucune carte
- commit       : `6c8ceeab` pour la projection du second lot ; la nuit a été commitée par étapes, à mesure que les textes tombaient.
- bloqué par   : rien. **Le fait dominant de la nuit est l'inverse de celui du passage 06** : quatre agents sur seize ont demandé un « écris maintenant », contre sept sur huit la nuit précédente. Aucun n'a échoué. Le serveur MCP `documentary` était toujours en échec de connexion, sans conséquence ici : un `corpus-deepener` ne mène aucune recherche documentaire et n'en a pas l'usage.
- la nuit suivante prend : **phase 2 encore, et le reste de la file.** Dix-huit cartes restent sans approfondissement, soit plus que ce qu'une nuit peut servir à seize. La condition B restera vraie après elle. La file est celle de `npm run corpus:deepen`, en fin de sortie, et elle fait foi contre tout fichier.

### Ce que cette nuit a établi, en une phrase

La routine sert seize approfondissements en une nuit, son plafond, et ramène à dix-huit un
retard qui en comptait trente-quatre au lever du jour précédent.

### Ce que la première nuit de phase 2 a appris, et qui resservira

**Le plafond de seize est atteignable, et il l'est en une nuit.** Les deux lots de huit ont
tenu, aucun n'a été amputé, et la durée moyenne d'un agent s'est établie autour de cinq
minutes. Une nuit de phase 2 vaut donc mécaniquement seize cartes servies tant que la file en
porte assez, ce qui rend le reste du chantier prévisible : dix-huit cartes, soit une nuit
pleine et une nuit courte.

**Le contrôle de projection achoppe sur les guillemets, et trois textes l'ont rencontré.** Le
comparateur de citations normalise `«` et `“` en `"` mais ne recolle pas les espaces : un
verbatim recopié avec des guillemets anglais là où l'imprimé porte des guillemets français à
espaces insécables est signalé absent alors qu'il est juste. Il se rétablit en reprenant la
typographie de l'imprimé, jamais en retirant les guillemets. Un cas voisin s'est présenté sur
des guillemets doubles imbriqués, que l'échappement JSON fait trébucher : la parade est de
citer par fragments courts. **Aucun de ces signalements n'était une erreur documentaire**, et
aucun n'a été contourné en supprimant la citation.

**Un renvoi de contrôle peut être un faux positif et rester une bonne correction.** Sur
`division-sexuelle-et-rapports-de-sexe`, une phrase amputée de ses parenthèses était présentée
entre guillemets : le contrôle la signalait absente, à juste titre, puisqu'elle résultait d'une
manipulation. Les guillemets ont été retirés, le contenu gardé. C'est la deuxième fois que ce
dépôt observe qu'un signalement littéral rend un service que sa règle ne visait pas.

**Le répertoire de travail partagé n'a posé aucun problème cette fois**, la consigne écrite au
passage précédent (préfixer les fichiers de travail par l'identifiant de la carte) ayant été
suivie par les seize agents.

### La faiblesse structurelle que cette nuit n'a pas corrigée, et ne pouvait pas corriger

**Les seize textes déclarent, presque tous, l'absence de source secondaire ouverte.** Le compte
est constant depuis cinq lots d'ouverture et il se lit maintenant dans les approfondissements,
qui l'écrivent noir sur blanc dans leurs `limits`. Un `corpus-deepener` n'y peut rien : il n'ouvre
aucune source et n'en ajoute aucune. **Cette dette ne se paiera qu'en phase 3**, sur des reprises
courtes de domaines déjà instruits, et le chantier D de `RESTE-A-FAIRE.md` en tient la liste avec
l'accès déjà constaté. Elle est signalée ici pour qu'une nuit de phase 3 sache par où commencer.

**Ce que les textes ont refusé d'écrire est, cette nuit encore, le meilleur signe de leur
qualité.** Les comptes rendus les plus solides du lot sont ceux qui nomment une source
`metadata-only` par ce qu'elle détient et jamais par ce qu'elle dirait : l'article de Management
Science d'octobre 1955 pour `absorber-les-fluctuations-de-commandes`, l'article de Johnson de
mars 1954 pour `attente-du-poste-aval`, `The Foundations of Statistics` pour la critique de
l'utilité espérée subjective, dont les postulats restent innommés un à un faute d'ouverture.

## Passage 06/15 — 2026-08-28

- branche      : `claude/zen-johnson-r5n04e` (imposée par la session, pas `main`). **Le travail du passage 05 est fusionné dans `main`** (PR [#81](https://github.com/J-Rbs91/Curiosity/pull/81), commit de merge `996f8b5`), et cette branche partait de `main` à jour, au commit `996f8b5` : rien n'a été refait. Pull request [#82](https://github.com/J-Rbs91/Curiosity/pull/82) vers `main`, **ouverte et non fusionnée à la clôture**. Tant qu'elle n'est pas fusionnée, **la nuit suivante reprend depuis cette branche**, et non depuis `main`, sinon elle refera ce qui est déjà fait.
- phase        : 1 (ouverture de domaine) — `behavioral-economics`, **onzième et dernier domaine sur onze**. Ouverture dans l'ordre complet et en une seule nuit : périmètre, cartographie, cartes, puis thème. **Après ce passage, aucun domaine déclaré n'est fermé à l'instruction, et la phase 1 n'a plus d'objet.**
- validées     : 4 — `definition-de-la-psychologie-economique`, `conduite-economique` (Albou 1982), `niveaux-de-rationalite-economique`, `seuils-de-rupture-et-d-ajustement` (Pierre-Louis Reynaud 1962). **Les 4 avec citation, toutes relues sur l'image de la page, et les 4 en `PASS` au premier tour sur les quatre questions**, par quatre contrôleurs distincts.
- en review    : 0
- rejetées     : 1 — `reciprocite` (Bonein 2008), `OUT_OF_SCOPE`. **C'est le premier enregistrement de rejet du dépôt** : `corpus/rejected/` était vide depuis l'origine.
- approfondies : 0 (une nuit d'ouverture n'en écrit pas ; la file passe de 30 à 34)
- contrôles    : validate 0 erreur (104 enregistrements, 100 validés, 80 avertissements) · build à jour, `git diff --exit-code src/content/generated/` **propre** · test 480/0 · lint 0 · audit : `Économie comportementale` passe de « corpus en cours de constitution » à **1 thème / 4 validés / 0 en cours**
- commit       : `3733f1f` pour la projection ; la nuit a été commitée par étapes, quinze fois, chaque maillon poussé dès qu'il tenait debout.
- bloqué par   : **la lenteur des agents, et c'est le fait dominant de cette nuit.** Sept agents sur huit ont dû être relancés par un « écris maintenant » avant de rendre quoi que ce soit, contre deux au passage 04. Aucun n'a échoué, tous ont rendu, mais la surveillance a coûté plus que l'instruction. Trois manques subsistent, déclarés : **aucune source secondaire n'a été ouverte sur les quatre cartes**, faiblesse structurelle pour le cinquième lot consécutif, **mais une secondaire ouverte est désormais identifiée et vérifiée** (Milet 1982) ; **les deux cartes de Tarde n'ont pas été écrites**, sa lecture ayant rendu trop tard ; et le serveur MCP `documentary` n'était toujours pas exposé.
- la nuit suivante prend : **phase 2, les approfondissements.** La condition A est désormais fausse, aucun domaine n'étant vide, et `corpus:deepen` liste **34 cartes sans approfondissement** en fin de sortie : c'est la file, et elle fait foi. Aucune ouverture, aucune nouvelle carte. Par lots de 8 agents `corpus-deepener` au plus, deux lots au maximum.

### Ce que cette nuit a établi, en une phrase

Le onzième et dernier domaine du corpus est ouvert et instruit en une seule nuit, il rend quatre
cartes qui passent toutes le contrôle aveugle du premier coup, et le corpus n'a plus aucun
domaine vide pour la première fois depuis sa création.

### Ce que la fin de la phase 1 change au dépôt, et il faut le savoir avant de reprendre

**La catégorie « angle mort vers un domaine fermé » n'a plus de destinataire.** Elle a doté cinq
domaines de leur stock d'entrée, et elle disparaît avec ce passage : un candidat mal placé part
désormais chez un voisin ouvert, ou ne s'instruit pas. Le périmètre le dit en toutes lettres dans
sa section d'en-tête, qui passe de « Dix domaines ouverts sur onze » à « Onze domaines ouverts sur
onze ».

**Ce domaine a été le plus mal servi du corpus, et le legs payé au passage 05 l'a sauvé.** Trois
passages avaient écrit n'avoir rien cherché pour lui, ou n'avoir rien vérifié. Les quatre pièces
Persée que le passage 05 lui a léguées étaient « à un appel de la vérification » : cet appel a été
fait avant d'écrire le périmètre, les quatre ont répondu, et **trois des quatre cartes de la nuit
en viennent**. Une dette payée une nuit a rendu la nuit suivante.

### Le fait de méthode de la nuit : trois corrections sur Persée, à porter telles quelles

Ce dépôt lit Persée depuis quatre passages et croyait sa route établie. Trois constats la
corrigent, tous payés cette nuit :

1. **Le motif de l'URL de page n'est pas toujours `_T1_`.** Il vaut `_T1_` sur certains fascicules
   et **`_F_`** sur d'autres : la page 907 de Milet 1982 rend `404` en `_T1_` et `200` en `_F_`.
   **Il se lit sur la notice de l'article**, `https://www.persee.fr/doc/<id_article>`, qui publie
   une URL par page. Il ne se présume pas.
2. **`curl` est réinitialisé par Persée sur le chemin `/doc/page/`** dans cet environnement,
   `Connection reset by peer`, code 000, y compris en `--http1.1`, proxy sortant sain. **Ce n'est
   ni un 404 ni un vide**, et un agent qui conclurait à l'absence de texte se tromperait.
   **`WebFetch` passe sur la même URL.** Le dérivé d'image `renderPage`, lui, passe en `curl`.
3. **Le PDF complet `docAsPDF` répond `403` sur les trois articles ouverts cette nuit.** Le
   recoupement de l'OCR se fait donc sur l'image, pas sur le PDF. Aucun de ces refus n'a été
   contourné.

### Ce que la relecture sur l'image a rattrapé, et une fois de plus elle a payé

Cinq écarts, sur trois exemplaires, dont deux auraient produit un faux :

1. **Une notice d'Internet Archive ment sur la tomaison.** L'item `psychologieecono0001gabr` est
   annoncé « volume 1 » et **sa page de titre porte TOME SECOND**. Les sept tomaisons de Tarde ont
   été établies sur la page de titre imprimée, et confirmées par la signature de volume au pied de
   la page 65, « TARDE. Psych. écon. I. 5 ».
2. **Une ligature, et deux couches OCR qui se contredisent.** L'imprimé de 1902 porte `homo
   æconomicus` ; l'OCR de `03tardgoog` l'aplatit en « œconomicus », celui de `02tardgoog` la rend
   correctement. **C'est l'image qui tranche**, et la citation suit l'imprimé.
3. **L'OCR de Persée corrompt un nom propre et un millésime** dans l'article d'Albou : « Pierre-Louis
   **Renaud** » pour Reynaud, et « septembre-octobre **1981** » là où le contexte impose 1881. Il
   double aussi des mots, « elle saisit ces saisit ces conduites ».
4. **L'OCR corrige silencieusement une coquille de l'imprimé**, ce qui est le piège inverse et
   moins connu : l'intertitre est composé « B. **Puor** une définition » sur la pièce.
5. **L'OCR de Reynaud est fautif au point de rendre tout verbatim faux** : « un terrain privilégié
   recherche esse » facilement accessible ars sondages » pour « un terrain privilégié de recherche
   assez facilement accessible aux sondages ».

### Ce que le contrôle aveugle a réellement attrapé

| question | résultat sur quatre fiches |
|---|---|
| citation verbatim, à l'endroit annoncé | 4/4 dès le premier passage |
| attribution | 4/4 dès le premier passage |
| prose fidèle aux sources | 4/4 dès le premier passage |
| sources qui résolvent | 4/4 dès le premier passage |

**Aucun renvoi, pour la deuxième fois seulement dans ce corpus**, après le lot d'operations
management. Ce n'est pas de l'indulgence : les quatre contrôleurs ont rendu des remarques hors
mandat, et **deux d'entre elles ont changé quelque chose**.

- **La correction appliquée porte sur `conduite-economique`, et elle est du genre exact que ce
  corpus surveille.** Le résumé écartait une position sans dire à qui elle appartient. Or Albou
  l'impute nommément, page 201 : « Alors que les behavioristes [...] ont, **notamment avec
  Watson**, proposé d'enregistrer les "faits" sans se préoccuper de leur signification », et sa
  note 13 vise un contemporain, Katona, « qui m'a dit, en 1966, se vouloir exclusivement *fact
  finding* ». Le résumé nomme désormais le behaviorisme, à longueur constante.
- **Le contrôle des seuils est allé chercher l'antériorité et l'a trouvée.** La notice d'autorité
  Persée signalait un article antérieur du même auteur ; le contrôleur l'a ouvert et a établi que
  **Pierre-Louis Reynaud, « Récessions et seuils économiques », *Revue économique* 8-6, 1957,
  p. 1032-1052, porte déjà « il existe en économie des points critiques »**. L'article de 1962
  n'est donc pas la première formulation. La carte n'en souffre pas, parce qu'elle ne revendiquait
  rien : le résumé écrit « Reynaud constate ». **C'est la prudence de rédaction qui a sauvé la
  carte, pas la chance.**
- **Le piège d'homonymie a été tranché deux fois, séparément.** Le corpus porte déjà une carte de
  Jean-Daniel Reynaud, le sociologue de la régulation conjointe. Les deux contrôleurs ont établi
  sur la signature imprimée de la page 865, et non sur une notice, qu'il s'agit de **Pierre-Louis**
  Reynaud, économiste à Strasbourg, l'un par son affiliation, l'autre par le renvoi que l'auteur
  fait à son propre ouvrage de 1946.

### Le rejet, et pourquoi il compte plus que son volume

**`corpus/rejected/` était vide depuis l'origine du dépôt.** Il reçoit son premier enregistrement,
et le motif est écrit pour que personne n'ait à rouvrir l'article.

Bonein 2008 satisfait la première condition du test d'entrée, son objet étant bien un comportement
économique observé, et la troisième, sa source étant ouverte et lue en texte intégral sur trente
pages. **Elle échoue à la deuxième, sur ses propres mots relus sur l'image** : page 207, « il
semble pertinent de fournir une synthèse relative à la réciprocité [...] en vue d'initier
l'économiste à cette notion » ; page 226, « au regard de la synthèse effectuée ici ». Entre les
deux, aucune expérience conduite, aucun modèle construit, chaque résultat rapporté d'autrui.

**C'est le cas que le périmètre avait prévu et écarté d'avance**, à son troisième constat d'accès :
les textes francophones ouverts de ce champ définissent souvent la discipline plutôt qu'ils
n'établissent un écart. Le rejet applique donc une règle écrite **avant** la lecture, et non un
arbitrage rendu par ce que le lot contenait. C'était l'objet même de la règle.

### Ce qu'il faut savoir avant de reprendre ce domaine

- **Les deux cartes de Tarde sont la reprise la moins chère du dépôt, et de loin.** La lecture est
  faite, complète, et rendue : `corpus/evidence/valeur-comme-fait-psychologique/lecture.json` et
  `corpus/evidence/critique-de-l-homo-oeconomicus/lecture.json`, **les deux citations relues sur
  l'image du feuillet**, sur l'exemplaire `psychologiecono03tardgoog` (University of Michigan,
  collection `americana`, `possible-copyright-status: NOT_IN_COPYRIGHT`). Il ne manque que la
  rédaction des cartes et leur contrôle. Elles n'ont pas été écrites faute de temps, pas faute de
  matière.
- **Une troisième carte de Tarde est repérée et non citable en l'état** : le tome II porte une
  théorie psychologique des prix, « le juste prix [...] n'est définissable qu'en termes
  psychologiques », et le prix déterminé « non pas par les quantités réelles des marchandises
  offertes ou demandées, mais par leurs quantités supposées ». **Vue en couche OCR seulement, non
  relue sur image.** Ce serait la plus directement comportementale des trois.
- **L'effet de dotation a une voie légitime, et il faut la prendre.** Kahneman, Knetsch et Thaler
  1991 est vérifié fermé, deux fois plutôt qu'une : le *Journal of Economic Perspectives* est
  éditorialement en accès libre, mais le lien de téléchargement publié par l'éditeur redirige vers
  `pubs.aeaweb.org`, qui rend **403**. C'est un filtrage anti-robot, pas un paywall, et il ne se
  contourne pas. **La voie de rechange est vérifiée ouverte** : Baratgin, Godin et Jamet (2022),
  « How the Custom Suppresses the Endowment Effect: Exchange Paradigm in Kanak Country »,
  *Frontiers in Psychology* 12:785721, PDF `200`, 839 103 octets.
- **Une source secondaire ouverte existe enfin, et c'est le premier remède au manque structurel de
  cinq lots.** Milet, Jean (1982), « Gabriel Tarde (1843-1904) : le créateur de la psychologie
  économique », *Bulletin de psychologie* 35(357), p. 907-913, id Persée
  `bupsy_0007-4403_1982_num_35_357_12030`, page 907 lue. **Signal à ne pas escamoter** : c'est une
  revendication d'antériorité formulée par un tardien, dans la revue même où Albou et Reynaud
  tenaient la discipline. **L'attribution de la fondation est disputée dans la lignée elle-même**,
  et un lecteur doit la traiter comme une position, pas comme un fait. Coquille à connaître : l'OCR
  signe « J. MUET » pour Jean Milet.
- **Une querelle d'antériorité traverse le lot et n'est pas tranchée.** Albou revendique page 199
  d'avoir posé sa définition « comme Reynaud, et avant même qu'il ne se préoccupe de ce problème »,
  et page 204 que Reynaud a repris ses éléments en 1974 « parfois sans mention d'origine ». Le
  corpus la consigne et ne la tranche pas.
- **La veine `dticarchive` ne porte pas ce domaine, et c'est un résultat, pas un manque.** Deux
  requêtes bien formées, 1 345 résultats cumulés, une seule pièce approchante et hors objet. La
  voie qui a rendu quatre lots précédents est close ici, pour un motif structurel : le bruit
  lexical de « utility » au sens de véhicule ou de réseau électrique militaire. **Ne pas y
  revenir.**
- **Un jalon de la lignée que le périmètre ne connaissait pas** : Maurice Roche-Agussol, entre
  Tarde et Reynaud, items `IA41555614_0038` et `jstor-1883573` repérés, **non vérifiés**.
- **Deux thèmes possibles ne porteraient qu'un candidat** et ne se déclarent pas en l'état :
  réciprocité et économie expérimentale (Bonein seul, et rejeté), marché du travail (Brunet et
  Havet seul, hérité et non lu).

### La lenteur des agents est devenue le coût dominant, et la contre-mesure ne suffit plus

C'est la leçon opératoire de cette nuit, et elle aggrave celle du passage 04. **Sept agents sur
huit ont écrit leur squelette dans les deux premières minutes, puis se sont tus pendant vingt à
quarante minutes**, et il a fallu leur envoyer un « écris maintenant » à chacun. Tous ont rendu
ensuite, aucun n'a été perdu, et plusieurs ont répondu qu'ils avaient déjà écrit leur fichier
complet au moment où le rappel arrivait.

**C'est le point à retenir, et il nuance la contre-mesure** : la surveillance de la taille du
fichier de sortie donne une image en retard sur l'état réel de l'agent, et un rappel envoyé sur
cette foi coûte à l'agent un tour de plus. La contre-mesure reste bonne, elle a rendu quatre
agents cette nuit ; **mais elle se paie, et il faut attendre plus longtemps avant de la
déclencher** que ce que les passages précédents laissaient croire.

### Un piège de séquencement à ne pas repayer, et il a failli coûter le contrôle

**Un dossier aveugle produit par `npm run corpus:brief` est un instantané, et il périme.** Le
rédacteur a modifié le résumé de `niveaux-de-rationalite-economique` **après** que son dossier eut
été produit, et le contrôleur travaillait donc sur une version antérieure du champ que sa quatrième
question contrôle précisément. Le dossier a été régénéré et le contrôleur averti.

**La régénération a été décisive** : le nouveau résumé portait une affirmation de fréquence que
l'ancien n'avait pas, et le contrôleur est allé chercher, puis a trouvé, la phrase qui l'autorise,
page 870, « qui sont celles qui se rencontrent le plus fréquemment dans la pratique ». Sans la
régénération, cette affirmation ne serait passée sous aucun contrôle. **Règle qui en sort : ne
produire le dossier aveugle qu'une fois le rédacteur clos, et le régénérer si la fiche bouge.**

### Le serveur MCP `documentary`, troisième nuit consécutive sans lui

Le diagnostic du passage 05 se confirme et rien n'a changé : le client MCP se connecte au démarrage
de la session, **avant** que le `npm ci` de l'étape 0 n'ait installé `node_modules`, et le serveur,
qui dépend d'une devDependency, échoue donc toujours en `CONNECTION_CLOSED` sans se reconnecter.
Crossref, OpenAlex, Semantic Scholar et Zotero n'ont été interrogés par aucune API cette nuit, sauf
OpenAlex par `curl` direct, **qui a lui-même épuisé son quota journalier en cours de passage**
(HTTP 429, remise à zéro à minuit UTC). Gallica a rendu `403` sur son endpoint SRU.

**La correction n'a de nouveau pas été faite, et le motif est le même** : elle sort du périmètre
documentaire que la §2 de la routine assigne à la nuit, laquelle prescrit que la première condition
vraie décide et décide seule. Elle reste la reprise à plus fort rendement du dépôt, elle ne coûte
pas une nuit d'instruction, et il faudrait que `node_modules` existe **avant** le démarrage de la
session, par un hook `SessionStart` ou par l'image de l'environnement. **C'est la troisième nuit
qu'elle est écrite ici sans être faite** : elle demande une décision hors routine.

## Passage 05/15 — 2026-08-27

- branche      : `claude/zen-johnson-hjfz2m` (imposée par la session, pas `main`). **Le travail du passage 04 est fusionné dans `main`** (PR [#79](https://github.com/J-Rbs91/Curiosity/pull/79), commit de merge `ff3a443`), et cette branche partait de `main` à jour : rien n'a été refait. Pull request [#81](https://github.com/J-Rbs91/Curiosity/pull/81) vers `main`, **ouverte et non fusionnée à la clôture**. Tant qu'elle n'est pas fusionnée, **la nuit suivante reprend depuis cette branche**, et non depuis `main`, sinon elle refera ce qui est déjà fait.
- phase        : 1 (ouverture de domaine) — `sociology-of-work`, **dixième domaine sur onze**, deuxième des trois derniers de la famille « Comprendre les humains et les organisations ». Ouverture dans l'ordre complet et en une seule nuit : périmètre, cartographie, cartes, puis thèmes.
- validées     : 7 — `flanerie-systematique`, `savoir-ouvrier-mis-en-regles`, `division-sexuelle-et-rapports-de-sexe`, `analyse-des-groupes-professionnels`, `fonctions-sociales-de-la-greve`, `mobilite-et-segmentation-de-l-emploi`, `precarite-des-trajectoires` (**les 7 avec citation, toutes relues sur l'image de la page**). Trois au premier tour, quatre au second.
- en review    : 0
- rejetées     : 0
- approfondies : 0 (une nuit d'ouverture n'en écrit pas ; la file passe de 23 à 30)
- contrôles    : validate 0 erreur (99 enregistrements, 96 validés, 75 avertissements) · build à jour, `git diff --exit-code src/content/generated/` **propre** · test 480/0 · lint 0 · audit : `sociology-of-work` passe de « corpus en cours de constitution » à **1 thème / 7 validés / 0 en cours**
- commit       : `81b3f1f` pour la projection ; la nuit a été commitée par étapes, chaque maillon poussé dès qu'il tenait debout, ce qui a sauvé le lot quand le quota a coupé la session en deux.
- bloqué par   : **le plafond hebdomadaire de l'API, atteint en plein vol.** Cinq des sept agents lancés simultanément sont morts en HTTP 429 (« weekly limit, resets 7pm UTC »), dont trois qui avaient déjà écrit leur fichier. La reprise, agent par agent et non plus par vagues de sept, a tout récupéré : **le lot est complet, rien n'a été perdu**. Deux manques subsistent, déclarés et non masqués. **Aucune source secondaire n'a été ouverte sur les sept cartes**, faiblesse structurelle du lot déclarée fiche par fiche. Et **le serveur MCP `documentary` n'était pas exposé**, pour une raison enfin identifiée (voir plus bas) : aucune base bibliométrique structurée n'a été interrogée de la nuit.
- la nuit suivante prend : **phase 1, `behavioral-economics`.** C'est le **onzième et dernier domaine**, le seul encore à zéro carte, la condition A est donc encore vraie et l'ordre de rendement de la §2 le désigne seul. **Il ne part pas de rien, et c'est le fait notable de cette nuit** : la dette envers lui a enfin été payée, sur budget propre, et le legs est détaillé dans la section « La dette envers `behavioral-economics` » de `corpus/map/sociology-of-work.scouting.md`. L'ordre d'ouverture reste non négociable : périmètre, puis scout, puis cartes, puis thèmes.

### Ce que cette nuit a établi, en une phrase

Le dixième domaine sur onze est ouvert en une seule nuit et rend sept cartes, toutes citées et
toutes relues sur l'image, dont six reposent sur la seule couche francophone servie par Persée,
et le dernier domaine fermé reçoit enfin un legs vérifié après trois passages de promesses.

### Le fait de méthode de la nuit : quatre pièges d'OCR, tous attrapés par l'image

C'est la leçon transposable de ce passage, et elle vaut d'être portée telle quelle. La règle
« l'OCR ne suffit pas à citer, la citation se relit sur l'image » a été payante **quatre fois en
une nuit**, sur trois exemplaires différents, et deux de ces cas auraient produit un faux :

1. **Taylor, p. 19** : l'OCR donne « more intricate**'** second thought ». L'image montre une
   salissure d'impression au-dessus de la ligne ; le mot imprimé n'a pas d'apostrophe. Citer sur
   l'OCR écrivait un faux verbatim. Deux contrôleurs l'ont constaté séparément.
2. **Taylor, p. 36** : l'imprimé porte la ligature **formulæ**, que la couche texte aplatit en
   « formulae ».
3. **Chapoulie, p. 86** : l'OCR de Persée corrompt la tomaison en « R. franc. Social. » ; le
   fac-similé donne « R. franç. Sociol. ».
4. **Grelet et Mansuy, p. 97, et c'est le plus grave** : **la conclusion de l'article est
   entièrement absente de la couche OCR de Persée**, l'endpoint de cette page ne rendant que la
   bibliographie qui la suit, et la page 96 se terminant sur une phrase coupée dont la suite
   n'existe nulle part dans l'OCR. **Lire l'OCR seul faisait conclure que l'article n'a pas de
   conclusion.** Or c'est cette conclusion qui établit que les autrices rendent au champ le
   déplacement du statut vers la trajectoire, au lieu de le revendiquer : sans l'image, la carte
   leur attribuait une paternité qu'elles refusent. Le même article a un encadré, page 95, dont
   l'OCR ne donne que le titre.

**À retenir pour Persée** : une page servie en HTTP 200 par l'endpoint OCR n'est pas une page
lue. Le rendu peut omettre des blocs entiers sans le signaler, et les tableaux, encadrés et
conclusions en page pleine sont les premiers concernés.

### Ce qu'il faut savoir avant de reprendre ce domaine

- **Le contrôle aveugle a rendu quatre `REWORK` sur sept, tous sur la quatrième question**, et
  aucun sur l'attribution, la citation ou les sources. C'est la question de la prose qui porte
  tout le risque de ce corpus, et les quatre défauts étaient du même genre : un mot qui élargit
  ou rétrécit ce que le texte dit. La flânerie naissait « des relations entre ouvriers » quand
  Taylor l'impute au rapport employeur-ouvrier ; Kergoat faisait de la division sexuelle du
  travail « l'enjeu » quand elle écrit « un enjeu fondamental », et l'imprimé oppose les deux
  formulations par la graisse à trois lignes d'écart ; Durand faisait varier les trois fonctions
  avec la conjoncture quand sa conclusion ne fait varier que le bargaining ; Chapoulie visait
  l'interactionnisme quand le corps de l'article combat le fonctionnalisme d'un bout à l'autre,
  l'interactionnisme lui servant de munition avant de devenir cible en conclusion.
- **Deux de ces quatre défauts venaient de la conclusion ou de l'annonce d'un article, pas de son
  corps.** Durand annonce page 276 plus qu'elle ne démontre, et le corps corrige en variation
  asymétrique ; Chapoulie récapitule page 114 dans des termes qui ne rendent pas la hiérarchie de
  ses vingt-six pages de critique. **Une carte écrite sur la seule conclusion d'un article est une
  carte à risque**, et c'est le complément de lecture qui l'a révélé dans les deux cas.
- **Trois cartes ont été retenues par le verrou de publication avant de passer**, et c'est le
  dispositif qui a fonctionné : le rédacteur a écrit `consulted: "partial"` plutôt qu'un
  `full-text` inexact sur Chapoulie, Durand et Grelet et Mansuy, dont les lectures étaient
  incomplètes. Les trois lectures ont été complétées dans la nuit, et **les trois compléments ont
  rapporté quelque chose** : Chapoulie établit sa thèse dès la page 96 et non en conclusion,
  Durand valide son hypothèse mot pour mot page 286, Grelet et Mansuy voient leur prudence
  d'attribution confirmée page 97.
- **Deux sources ne portaient pas leur DOI** : Durand affichait l'ISSN de la revue, Kergoat rien
  du tout. Les deux contrôleurs l'ont signalé hors des quatre questions. Les DOI ont été résolus
  avant écriture (code 200, vers exactement les URL Persée déjà portées) : `10.3406/sotra.1979.1609`
  et `10.3406/genre.1992.879`. **Réflexe à généraliser** : un article Persée a presque toujours un
  DOI propre, plus résolvant que l'ISSN de sa revue.
- **Un seul thème est déclaré là où cinq étaient disponibles**, et c'est une décision, pas un
  oubli. `marche-du-travail-et-trajectoires` porte deux cartes de deux auteurs distincts, Grisez
  1980 et Grelet et Mansuy 2004 : c'est un thème. `organisation-scientifique-du-travail` porte lui
  aussi deux cartes, **mais toutes deux de Taylor et du même livre**, et le précédent de la
  cybernétique a établi qu'un thème pourvu par un seul ouvrage n'en est pas un : il se déclarera
  quand un second auteur le rejoindra, et la littérature francophone sur l'organisation
  scientifique du travail existe pour cela. `division-sexuelle-du-travail`, `conflit-et-greve` et
  `groupes-professionnels` ne portent qu'une carte chacun. **Les quatre thèmes non déclarés restent
  affichés par leur libellé** : aucune carte n'est perdue, et aucune page vide n'est créée.
- **Braverman est clos, négativement et vérifiablement** : les deux éditions de 1974 sur Internet
  Archive (`labormonopolycap00brav`, `labormonopolycap00harr`) portent `access-restricted-item:
  true` en prêt numérique contrôlé. Trois passages se léguaient ce nom sans jamais vérifier son
  accès ; c'est désormais un résultat et non une dette. **La traduction française chez Maspero
  (1976) n'a pas été cherchée** : c'est la seule piste restante sur ce texte.
- **La reprise la moins chère du domaine est Dassa 1983** (« Conflit ou négociation ? Les grèves,
  leurs résultats et la taille des entreprises », *Sociologie du travail* 25-1, Persée
  `sotra_0038-0296_1983_num_25_1_1912`), repéré et **jamais vérifié en accès**, sur la même route
  que Durand donc à coût quasi nul. Il donnerait à `conflit-et-greve` sa seconde carte.
- **Piore 1975 est un échec réseau, pas un vide** : le PDF MIT DSpace
  (`dspace.mit.edu/bitstream/handle/1721.1/64001/notesfortheoryof00pior.pdf`) a rendu **HTTP 429
  trois fois de suite**. À retenter hors période de limitation.
- **Deux gisements francophones restent ouverts et non dépouillés** : le numéro 344 du *Bulletin
  de psychologie* (1980), toujours à moitié dépensé, et les pages impaires 91 à 109 de Chapoulie,
  jamais servies ou jamais ouvertes, dont la page 109 que le serveur n'a jamais rendue.

### Un faux rouge de `gitleaks` à connaitre, il se reproduira

Le scan de secrets est passé au rouge sur cette pull request, et **ce n'était pas une fuite** :
il n'a rien scanné du tout. Le job a rendu `fatal: Invalid revision range c23486f^..fe6120b`,
puis « scanned ~0 bytes », puis un code de sortie 1.

**Cause** : `gitleaks-action` résout le SHA de tête par l'API, mais travaille sur le `merge` ref
déjà construit. Cette nuit ayant été commitée par étapes et poussée plusieurs fois de suite, un
run lancé pour `d1e6f0e` s'est vu demander de scanner jusqu'à `fe6120b`, poussé quelques secondes
plus tard et absent de son graphe d'objets. Le run suivant, sur la tête à jour, a scanné
**28 commits et 388 Ko** et rendu « no leaks found ». `fetch-depth: 0` est déjà réglé dans
`.github/workflows/gitleaks.yml` : ce n'est pas le problème.

**Ce qu'il faut en faire** : rien, sinon ne pas s'en alarmer. Le rouge porte sur un commit
dépassé, il se résout seul au run suivant, et la concurrence du workflow annule déjà les runs
périmés hors `main`. **Une nuit qui voit `gitleaks` au rouge doit d'abord lire le log** : si elle
y trouve « Invalid revision range » et « scanned ~0 bytes », c'est cette course et non un secret.
Le seul geste qui l'éviterait serait de grouper les pushes, ce qui coûterait la garantie que le
commit par étapes a apportée cette nuit quand le quota a coupé la session.

### Le serveur MCP `documentary` échouera à chaque nuit, et la cause est identifiée

Ce n'est pas un aléa : c'est structurel, et aucun des quatre passages précédents ne l'avait
diagnostiqué, tous le constatant comme une fatalité. Le serveur est lancé par `node
scripts/mcp/documentary-server.mjs` et dépend de `@modelcontextprotocol/sdk`, une devDependency.
**Le client MCP se connecte au démarrage de la session, avant que `npm ci` de l'étape 0 n'ait
installé `node_modules`** : la connexion échoue donc toujours en `CONNECTION_CLOSED`, et le client
ne se reconnecte pas en cours de session.

Vérifié cette nuit : une fois `npm ci` passé, le serveur répond correctement à une poignée de main
JSON-RPC (`{"result":{"protocolVersion":"2024-11-05","serverInfo":{"name":"documentary"}}}`). **Le
serveur fonctionne, c'est l'ordre de démarrage qui est faux.** La correction n'a pas été faite
cette nuit parce qu'elle sort du périmètre documentaire de la routine, mais elle est simple et
elle rendrait Crossref, OpenAlex, Semantic Scholar et Zotero à toutes les nuits suivantes : il
faut que `node_modules` existe **avant** que la session ne démarre, par un hook `SessionStart` ou
par une installation dans l'image de l'environnement. **C'est la reprise à plus fort rendement du
dépôt**, et elle ne coûte pas une nuit d'instruction.

## Passage 04/15 — 2026-08-26

- branche      : `claude/zen-johnson-gg1vwh` (imposée par la session, pas `main`), pull request [#79](https://github.com/J-Rbs91/Curiosity/pull/79) vers `main`, **ouverte et non fusionnée à la clôture**. **Le travail du passage 03 est fusionné dans `main`** (PR [#78](https://github.com/J-Rbs91/Curiosity/pull/78), puis PR #77), et cette branche partait de `main` à jour, au commit `3ac78f8` : rien n'a été refait. Tant que la présente pull request n'est pas fusionnée, **la nuit suivante reprend depuis cette branche**.
- phase        : 1 (ouverture de domaine) — `work-psychology`, **neuvième domaine sur onze**, premier des trois derniers de la famille « Comprendre les humains et les organisations ». Ouverture dans l'ordre complet et en une seule nuit : périmètre, puis cartographie, puis cartes, puis thèmes.
- validées     : 7 — `cinq-dimensions-de-l-emploi`, `trois-etats-psychologiques-critiques`, `force-du-besoin-de-developpement`, `objectif-specifique-et-difficile`, `mecanismes-de-l-objectif`, `seuil-d-insatisfaction-salariale`, `asservissement-des-activites-hors-travail` (**les 7 avec citation, toutes relues sur l'image de la page**)
- en review    : 1 — `attention-diffusee-et-selection` (Lahy 1924), **écrite et non contrôlée**, retenue avant le contrôle par une règle du dépôt et non par un défaut : sa source primaire est en `consulted: partial`, onze pages ouvertes sur soixante-sept, et une fiche publiée exige une source primaire lue en texte intégral. Reste en `corpus/candidates/`.
- rejetées     : 0
- approfondies : 0 (une nuit d'ouverture n'en écrit pas ; la file passe de 16 à 23)
- contrôles    : validate 0 erreur (92 enregistrements, 89 validés, 63 avertissements) · build à jour, `git diff --exit-code src/content/generated/` **propre** · test 480/0 · lint 0 · audit : `work-psychology` passe de « corpus en cours de constitution » à **2 thèmes / 7 validés / 1 en cours**
- commit       : `b508362` pour la projection ; la nuit a été commitée par étapes plutôt qu'en un commit de clôture, chaque maillon étant poussé dès qu'il tenait debout.
- bloqué par   : **rien de documentaire.** Deux manques sont déclarés et non masqués. **La dette envers `behavioral-economics` n'a pas été payée** : le plafond de requêtes du scout a été atteint avant qu'une requête ciblée ait pu partir, et c'est un vide de méthode, pas un vide vérifié. Et **aucune source secondaire n'a été ouverte sur les sept cartes**, ce qui est la faiblesse structurelle du lot, déclarée fiche par fiche.
- la nuit suivante prend : **phase 1, `sociology-of-work`.** Deux domaines restent à zéro carte, la condition A est donc encore vraie, et l'ordre de rendement de la §2 désigne la sociologie du travail. **Elle ne part pas de rien** : ce passage lui lègue Taylor, *The Principles of Scientific Management*, item Internet Archive `cu31924085713331`, collections `cornell` et `americana`, **sans restriction de prêt constatée**, ce que le legs d'`operations-management` avait laissé en suspens. L'ordre d'ouverture reste non négociable : périmètre, puis scout, puis cartes, puis thèmes.

### Ce que cette nuit a établi, en une phrase

Le neuvième domaine sur onze est ouvert en une seule nuit, là où le huitième en avait demandé
deux, et il rend sept cartes dont la couche francophone est plus riche que la couche
anglophone, ce qui n'était jamais arrivé dans ce corpus.

### Ce qu'il faut savoir avant de reprendre ce domaine

- **La reprise la moins chère est `attention-diffusee-et-selection`**, et ce qui lui manque est
  nommé : une lecture complète de l'article de Lahy, dont onze pages seulement ont été ouvertes.
  Trois sections sont désignées et non localisées : le protocole du test d'attention diffusée
  (probablement p. 131-142), les tableaux de corrélation (p. 168-169), et le barème des
  2 000 sujets. Une fois le texte lu en entier, la fiche passe en contrôle et son thème,
  `juger-quelqu-un-apte`, se déclare avec elle.
- **Le numéro 344 du *Bulletin de psychologie*, de 1980, est un gisement à moitié dépensé.**
  C'est un numéro entier de psychologie du travail, servi en texte intégral par l'endpoint page
  de Persée. Deux de ses articles ont rendu une carte ; **cinq autres ont été lus et écartés
  pour un motif écrit** (Leplat 11696 et Francès 11726 sont des textes d'orientation sans thèse
  propre, Lévy-Leboyer 11734 relève de la dette socio-technique, Grisez 11729 et Savall 11735
  penchent vers des voisins), et **le reste du numéro n'a pas été dépouillé**.
- **La couche anglophone ouverte tient sur deux rapports de l'Office of Naval Research**, et
  c'est tout ce que ce champ offre en accès libre : le canon que tout le monde nommerait,
  Herzberg 1959 et Walker & Guest 1952, est en prêt numérique et **un prêt numérique ne
  s'emprunte pas**. Ce n'est pas à retenter, c'est à contourner par la littérature grise.
- **Une piste ouverte et non lue** : `DTIC_ADA065892`, « An Integration of Contemporary Theories
  of Work Motivation » (1978), accès a priori ouvert, contenu non ouvert faute de budget.
- **Deux pièges d'exemplaire, payés cette nuit et transposables.** La couche OCR de
  `DTIC_AD0779828` est inexploitable pour citer, deux contrôleurs l'ont constatée séparément. Et
  le `page_numbers.json` d'Internet Archive est **une inférence automatique, pas une lecture** :
  il annonce 94 feuillets pour 88 sur cet item, et c'est lui qui a fait écrire une collation
  fausse à trois cartes.

## Passage 03/15 — 2026-08-25

- branche      : `claude/zen-johnson-f21p0e` (imposée par la session, pas `main`), pull request [#78](https://github.com/J-Rbs91/Curiosity/pull/78) vers `main`, **ouverte et non fusionnée à la clôture**. **Le travail du passage 02 est fusionné dans `main`** (PR #76, commit `45cbae0`), et cette branche part de `main` à jour : rien n'est refait. Tant que la présente pull request n'est pas fusionnée, **la nuit suivante reprend depuis cette branche**.
- phase        : 1 (ouverture de domaine) — `operations-management`, huitième domaine, **le domaine rend enfin ses cartes**. Périmètre et cartographie existaient depuis le passage 02 : cette nuit a sauté ces deux étapes et instruit directement, comme le passage 02 l'avait prescrit.
- validées     : 8 — `cause-de-hasard-et-cause-assignable`, `trois-sigmas-arbitrage-de-cout`, `regle-de-commande-a-deux-niveaux`, `penalite-de-rupture`, `regle-lineaire-de-decision`, `absorber-les-fluctuations-de-commandes`, `attente-du-poste-aval`, `fragilite-d-un-ordonnancement-optimal` (**les 8 avec citation, toutes relues sur l'image de la page**)
- en review    : 1 — `etat-de-controle-statistique`, **`PASS` sur les quatre questions au premier tour**, retenue par le seul plafond de volume et non par un défaut. Reste en `corpus/candidates/` avec son verdict.
- rejetées     : 0
- approfondies : 0 (une nuit d'ouverture n'en écrit pas)
- contrôles    : validate 0 erreur (84 enregistrements, 82 validés, 55 avertissements) · build à jour, `git diff` propre sur `src/content/generated/` après commit · test 476/0 · lint 0 · audit : `operations-management` passe de « corpus en cours de constitution » à **3 thèmes / 8 validés / 1 en cours**
- commit       : `379ed46`, commit unique de clôture du passage 03 (les huit cartes, les trois thèmes, la cartographie corrigée et les trois écritures de consignation).
- bloqué par   : **rien.** La leçon opératoire du passage 02 a été appliquée à la lettre et elle a tenu : sources pré-identifiées avant le lancement des agents, interdiction de relire les gros fichiers en entier, écriture du fichier de sortie exigée tôt, requêtes bornées. Les cinq agents de la première vague ont tous écrit dans les deux minutes et aucun n'a été arrêté, là où trois scouts consécutifs avaient consommé la nuit précédente. Deux manques subsistent, déclarés et non masqués : **aucune source secondaire n'a été ouverte sur les huit cartes**, et **le balayage francophone a rendu trois candidats atteignables sans qu'aucun soit lu**, son budget de vingt requêtes ayant été consommé par le triage de Persée et de Numdam.
- la nuit suivante prend : **phase 1, `work-psychology`.** Trois domaines restent à zéro carte, la condition A est donc encore vraie, et l'ordre de rendement de la §2 désigne la psychologie du travail. C'est un balayage entier : ni périmètre, ni cartographie, ni stock d'entrée, un seul cas de frontière consigné (Mackworth 1948 sur la vigilance, **tranché du côté de `human-factors` et donc pas à réclamer**). L'ordre d'ouverture est alors non négociable : périmètre, puis scout, puis thèmes, puis concepts.

### Ce que cette nuit a établi, en une phrase

Le huitième domaine sur onze, ouvert sans carte depuis deux passages, rend huit cartes qui portent
toutes une citation relue sur l'image, et trois thèmes dont aucun ne repose sur une carte unique.

### Ce qu'il faut savoir avant de reprendre ce domaine

- **La reprise la moins chère du dépôt est `etat-de-controle-statistique`** : écrite, contrôlée,
  reçue `PASS`, et retenue par le plafond. Ce qui la ferait meilleure est nommé : son titre porte
  un syntagme que les deux pages qui la fondent n'emploient pas, et le contrôleur a établi que
  l'expression consacrée se lit p. 146, dans une partie du livre que personne n'a dépouillée.
- **Les identités bibliographiques des quatre candidats sont désormais établies sur la pièce**, et
  trois des quatre étaient mal décrites par la cartographie. Le détail est dans la section
  « Reprise du 25 août 2026 » de `corpus/map/operations-management.scouting.md`, qui fait foi
  contre les sections antérieures du même fichier.
- **Trois candidats francophones sont atteignables et non lus** : Guihéneuf 1956 sur Persée (DOI
  résolu), Fiore 1987 sur Persée (**identifiant non confirmé par DOI, à reconfirmer avant usage**),
  De Almeida 1998 sur Numdam (**GET du PDF non testé**). C'est la reprise la plus rentable du
  domaine, et elle comble le manque que le passage 02 déclarait comme son principal.
- **Deux gisements restent ouverts dans des textes déjà lus** : les parties V et VI de Shewhart
  (limites de contrôle contre limites de tolérance) et la partie III de Bellman (lissage
  industriel, stock optimal).

## Passage 02/15 — 2026-08-24

- branche      : `claude/zen-johnson-zfxtk9` (imposée par la session, pas `main`), pull request vers `main`. Le travail du passage 01 (PR #71) **est fusionné dans `main`**, et cette branche part de `main` à jour : rien n'est refait. Tant que la présente pull request n'est pas fusionnée, **la nuit suivante reprend depuis cette branche**.
- phase        : 1 (ouverture de domaine) — `operations-management`, huitième domaine, dernier de la famille « Comprendre la production et les systèmes ».
- validées     : 0
- en review    : 0
- rejetées     : 0
- approfondies : 0
- contrôles    : validate 0 erreur (75 enregistrements, 74 validés, 50 avertissements) · build à jour, `git diff` propre sur `src/content/generated/` · test 476/0 · lint 0 · audit : `operations-management` toujours 0 thème / 0 validé.
- commit       : commit unique de clôture du passage 02 (périmètre, cartographie, et les trois écritures de consignation).
- bloqué par   : **le maillon `corpus-scout` a coûté toute la nuit d'instruction.** L'ouverture a produit son périmètre (§`operations-management` de `corpus/perimeter.md`) et sa cartographie (`corpus/map/operations-management.scouting.md`, 244 lignes), **mais aucune carte**. Trois scouts ont été lancés : le premier a rassemblé une dizaine de sources (Shewhart, Bellman P-651, rapport HMMS, rapport de stock AD 422810, Sterman, deux PDF Pesqueux) puis a tourné plus d'une heure sans jamais écrire le fichier ; arrêté. Le deuxième, relancé avec les sources déjà en scratchpad et consigne d'écrire tôt, a écrit un squelette de sections puis a redéfilé sans remplir le corps ; arrêté. Le troisième, chirurgical (sources pré-identifiées, relecture des gros fichiers interdite, écriture d'abord), a écrit la cartographie en une passe après un rappel « écris maintenant ». **Leçon opératoire, à porter au prochain passage** : ces agents accumulent tout en contexte et n'écrivent qu'en toute dernière action ; il faut leur donner les sources déjà identifiées, leur interdire la relecture des gros textes, et borner explicitement le nombre de requêtes. Le décor était planté d'avance dans `corpus/RESTE-A-FAIRE.md` (« un agent lancé en parallèle doit préfixer ses fichiers de travail »), mais le coût réel n'était pas la contamination, c'était la latence de lecture.
- la nuit suivante prend : **phase 1, `operations-management` de nouveau** — le domaine reste à 0 validé (condition A), et son périmètre et sa cartographie existant désormais, elle saute périmètre et scout et **instruit directement**. Ordre de priorité donné par la cartographie : d'abord les deux candidats propres (Shewhart *Economic Control of Quality* 1931 ; Bellman *Mathematical Aspects of Scheduling Theory*, RAND P-651, 1965), dont l'accès est confirmé et la référence identifiable ; ensuite le rapport HMMS et le rapport AD 422810, dont **l'identité bibliographique est « à préciser »** avant toute fiche (une référence qui ne résout pas n'existe pas) ; en parallèle, le **balayage complémentaire** que la cartographie réclame avant toute déclaration de thème (couche francophone non cherchée, files d'attente, quantité économique de commande, flux tiré, contrainte).

### Ce que cette nuit a établi, en une phrase

Le huitième domaine sur onze est ouvert dans l'ordre exigé, périmètre puis cartographie, avec
quatre candidats atteignables dont deux propres ; il n'a pas rendu de carte, la chaîne d'agents
ayant consommé la nuit, et il s'instruira au passage suivant sans repartir de zéro.

### Ce qu'il faut savoir avant de reprendre ce domaine

- **Les quatre frontières déjà tranchées depuis l'autre côté ont été reprises telles quelles** dans le périmètre (`cybernetics`, `systems-thinking`, `human-factors`, `decision-science`), sans les rouvrir. Le legs des deux voisins qui avaient consigné des textes est **tout entier non ouvert** : trois rapports DoD de `cybernetics` (items `dticarchive` non ouverts) et Delatour et al. de `human-factors` (notices HAL sans fichier). Ils restent en angle mort, pas en rejet.
- **La couche francophone n'a pas été cherchée** : c'est le manque le plus net de la cartographie, à combler en priorité au balayage complémentaire (Persée, HAL, Cairn, OpenEdition Books, theses.fr — gestion industrielle, productique, génie industriel).
- **Les trois domaines fermés restants** (`sociology-of-work`, `work-psychology`, `behavioral-economics`) ont chacun reçu une requête ciblée obligatoire : Taylor/Braverman repérés mais accès non vérifié pour le premier ; littérature dispersée sans texte primaire identifié pour le deuxième ; Schweitzer & Cachon 2000 repéré mais paywallé pour le troisième. **Aucun candidat vérifié, aucun « vide » établi** : trois repérages sans accès, à reprendre avec une base bibliographique structurée quand le MCP `documentary` sera exposé.

## Passage 01/15 — 2026-08-23

- branche      : `claude/upbeat-archimedes-hhx6zg` (imposée par la session, pas `main`), pull request [#71](https://github.com/J-Rbs91/Curiosity/pull/71) vers `main`, **ouverte et non fusionnée à la clôture**. **La nuit suivante reprend depuis cette branche**, et non depuis `main`, tant que la pull request n'est pas fusionnée : sinon elle refera ce qui est déjà fait.
- phase        : 1 (ouverture de domaine)
- domaine      : `decision-science`
- validées     : 8 — `theorie-des-perspectives`, `effet-de-cadrage`, `heuristiques-de-jugement`, `theories-normatives-du-choix-sous-risque`, `critique-de-l-utilite-esperee-subjective`, `normatif-descriptif-prescriptif`, `penser-a-partir-des-valeurs`, `classement-multicritere-electre` (dont **8 avec citation**)
- en review    : 0
- rejetées     : 0
- approfondies : 0
- contrôles    : validate 0 erreur (75 enregistrements, 74 validés, 50 avertissements) · build à jour, `git diff` propre sur `src/content/generated/` · test 419/0 · lint 0
- commit       : `15f09af` (projection des huit cartes ; le présent journal suit dans le commit de clôture)
- bloqué par   : **le sous-agent `corpus-orchestrator` n'a pas pu lancer la chaîne**, son outil `Task` étant désactivé dans cette session. Il a constaté que les sessions filles lancées en repli n'héritent d'aucune permission réseau, et il a refusé de s'accorder cette permission lui-même par `--allowedTools` ou par un fichier de réglages écrit pour l'occasion. **C'était la bonne décision** et elle a coûté un aller-retour, pas le lot : la chaîne a été conduite depuis la session elle-même, un agent par maillon, les contextes restant séparés. Le contrôle est donc resté aveugle, ce qui n'aurait pas été le cas si un seul agent avait tout fait.
- la nuit suivante prend : **phase 2**. Plus aucun domaine n'est vide au sens de la condition A, et `corpus:deepen` liste en fin de sortie **les huit cartes ci-dessus**, qui sont exactement la file. Aucune ouverture, aucune nouvelle carte.

### Ce que cette nuit a établi, en une phrase

Le septième domaine sur onze est ouvert dans l'ordre complet, périmètre puis cartographie puis
thèmes puis cartes, et il rend huit cartes qui portent toutes une citation relue sur l'image de
la page.

### Ce qu'il faut savoir avant de reprendre ce domaine

- **Deux thèmes seulement ont été déclarés là où la cartographie en proposait quatre.** Les deux
  écartés existent, leurs textes sont ouverts et lus, et ils attendent : « Agréger des
  préférences » n'aurait porté qu'une carte (Arrow 1948, rapport RAND ouvert, OCR dégradé), et
  « Chercher une solution plutôt que la calculer » repose sur deux textes du même trio d'auteurs
  sur le même programme, dont la cartographie dit elle-même qu'un seul concept devrait en sortir.
- **Le domaine n'a aucune signature féminine.** À surveiller et à porter au prochain passage, pas
  à corriger par quota.
- **Cinq des huit cartes reposent sur le même exemplaire numérisé**, le recueil de 1988. C'est la
  faiblesse structurelle du lot, déclarée dans les `notes` des cinq fiches.

---

# Bilan des quinze passages — écrit le 8 septembre 2026, à la clôture du dernier

Ce bilan est la dernière chose que la routine écrit. Il dit ce qu'elle a ouvert, ce qu'elle laisse
ouvert, et par quel bout reprendre à la main. **Les chiffres qui suivent sont ceux que les scripts
ont rendus à la clôture du passage 15**, et non un décompte tenu de nuit en nuit : `corpus:validate`
136 validés sur 140 enregistrements et 0 erreur, `corpus:deepen` 136 approfondissements pour
136 cartes et une file vide, `corpus:audit` 11 domaines et 44 thèmes, `npm test` 482 sur 482.

## Ce que la routine a fait, en chiffres que les scripts rendent

| | avant | à la clôture du quinzième |
|---|---:|---:|
| cartes validées | 66 au lever du passage 01 | **136** |
| approfondissements projetés | 66 au lever du passage 07 | **136** |
| mots d'approfondissement | environ 96 000, au même point | **203 687** |
| domaines sans aucune carte | 6 sur 11 | **0** |
| thèmes déclarés | non relevé | **44** |
| thèmes déclarés sans carte | 3 | **2** |
| fiches rejetées avec motif | 0 | **3** |

**Les deux lignes d'approfondissement se lisent au passage 07 et non au passage 01**, et c'est un
fait de régime : **les six premiers passages n'en ont écrit aucun**, étant tous des nuits
d'ouverture de domaine. La colonne de gauche dit donc, pour ces deux lignes, l'état au moment où la
phase 2 a commencé.

**Elle a doublé le corpus**, et elle l'a fait en trois régimes successifs que son propre prompt
ordonnait : cinq nuits d'ouverture de domaine, trois nuits d'approfondissement, six nuits
d'enrichissement.

## Les trois choses qu'elle a ouvertes, et qui n'existaient pas avant elle

**1. Les onze domaines sont instruits.** Six étaient vides au premier passage. Le dernier,
`behavioral-economics`, a été ouvert et instruit dans la même nuit, le 28 août. **La conséquence la
plus lourde n'est pas le remplissage mais la disparition d'une règle** : la catégorie « angle mort
vers un domaine fermé », qui a doté cinq domaines de leur stock d'entrée et qui fut le meilleur
investissement de méthode du dépôt, **n'a plus de destinataire**. Un candidat mal placé part
désormais chez un voisin ouvert, ou ne s'instruit pas.

**2. Aucune carte validée n'attend son approfondissement, et cela tient depuis le 1er septembre.**
L'écart entre ce qui est validé et ce qui est servi avait atteint trente-quatre cartes le 28 août.
Il a été refermé en trois nuits, puis **rouvert et refermé dans la même nuit six fois de suite**, la
phase 3 se terminant par les approfondissements des cartes qu'elle crée. Ce n'est pas un chantier
qui se rouvrira : c'est une propriété du régime.

**3. Le garde de projection couvre les deux fichiers du répertoire projeté.** Découvert sans le
chercher au passage 08 : `corpus:build` n'écrit que `concepts.generated.ts`, et la CI ne lançait
jamais `corpus:deepen`. **Une correction portée à un approfondissement sans reprojection passait
donc la CI sans être vue**, et c'était arrivé, une carte ayant vécu trois jours avec deux phrases
divergentes entre son enregistrement maître et sa projection. Les trois workflows lancent
maintenant les deux projections avant leur diff. Le garde s'est déclenché deux fois depuis, aux
passages 12 et 14, sur le même cas exact.

## Ce qu'elle laisse ouvert, par coût croissant

**1. La file de la sociologie des organisations, et c'est le chantier au meilleur rendement du
dépôt.** Vingt-cinq entrées sur trente restent à instruire dans `corpus/map/queue.json`. **La
routine n'y a jamais touché**, parce que sa règle de rotation la menait ailleurs chaque nuit : le
domaine porte dix cartes, ce qui ne l'a jamais désigné comme le moins doté. Sa cartographie est
faite, l'accessibilité de chaque entrée est constatée, le rang de chacune est motivé, **et un lot y
démarre sans passage de scout**. La reprise la moins chère du dépôt s'y trouve : `couplage-lache`,
seule fiche non validée du corpus, en `CANDIDATE` sans notes ni verdict depuis des semaines.

**2. Deux thèmes affichent encore une page vide.** `autorite-domination` et
`apprentissage-organisationnel`, écrits avant toute instruction documentaire pour construire
l'application. Le second se pourvoirait par le rang 10 de la file, `apprentissage-double-boucle`.
**Le premier n'a aucune entrée dans la file qui le pourvoie**, et c'est un écart à chercher plutôt
qu'à combler par un rapprochement commode : il porte sur ce qui fait qu'un ordre est obéi sans
contrainte, et les entrées qui en approchent visent autre chose.

**3. Les reprises courtes des six domaines enrichis.** Chacune est écrite dans
[`corpus/RESTE-A-FAIRE.md`](RESTE-A-FAIRE.md) avec son accès constaté et son coût. Les moins chères
sont partout les mêmes : **des concepts déjà lus et instruits, écartés au plafond de volume de leur
nuit**, dont les dossiers sont au dépôt. Il y en a trois pour `decision-science`, trois pour
`operations-management`, deux pour `systems-thinking`.

**4. Les dettes de source secondaire.** Cent des cent trente-six cartes déclenchent l'avertissement
« aucune source secondaire affichée ». **Deux domaines seulement en sont sortis**,
`behavioral-economics` et `sociology-of-work`, et chaque fois par une reprise courte qui a ouvert
une réception francophone. C'est le manque le plus répandu du corpus et il ne se paie qu'en
phase 3.

## Les six règles que la routine a payées, et qui valent après elle

Elles sont dispersées dans `RESTE-A-FAIRE.md` et dans `docs/corpus-workflow.md`. Les voici
ensemble, parce qu'aucune n'était connue au premier passage.

**1. Combler le trou plutôt que changer l'étiquette.** Deux gestes rendent honnête une affirmation
trop forte : abaisser l'affirmation, ou aller chercher ce qui manquait. **Les deux sont
indiscernables dans un diff**, et seul le second produit un fait. La règle a rendu, à elle seule,
une fiche bloquée neuf jours, une fiche bloquée treize jours, et une source qui a résisté à deux
tours de correction.

**2. Une autorisation d'ayant droit se constate.** Elle ne se déduit ni de l'âge du texte, ni de
l'absence de restriction d'emprunt, ni d'un `is_oa: true`. La règle a fait retirer les URL de six
sources, refuser deux articles pourtant ouverts, et **elle a aussi fait gagner** : un manifeste
IIIF portait l'autorisation en clair quand la page de notice répondait `503`.

**3. Ce qui n'a pas été lu sur l'image n'a pas été lu.** L'OCR ne suffit jamais à citer, et il ne
suffit pas non plus à contrôler. Corollaires payés : un dérivé d'image d'Internet Archive tronque
en silence, la correspondance folio/feuillet n'est pas constante et ne se calcule pas,
`page_numbers.json` est une inférence automatique, et `file` sous-compte les pages d'un PDF IIIF.

**4. Un auteur qui rapporte un énoncé n'en est pas l'auteur.** Dans un texte de problématique, la
thèse d'ouverture est souvent celle dont l'auteur se démarque, et la citation se prend après la
charnière. La règle a fait rejeter deux textes de synthèse, écarter une dizaine de concepts, et
elle a été le motif de la moitié des renvois de contrôle.

**5. Un accord de plusieurs lecteurs sur une seule pièce ne prouve rien.** Ce qui tranche est un
**second exemplaire de provenance distincte**. Le dépôt a porté deux semaines une croyance
« constatée trois fois indépendamment » qui était fausse, et c'est un tiré à part d'un autre fonds
qui l'a défaite, pas un quatrième lecteur.

**6. Le contrôle aveugle se trompe aussi, et la réception encore plus.** Un contrôleur a été
renversé par le suivant sur une attribution ; **la réception s'est trompée en corrigeant une source
que le contrôle avait justement signalée**, et il a fallu le second tour pour la redresser. Le
dispositif tient parce qu'il est redondant, pas parce qu'un de ses maillons serait sûr.

## L'état du dispositif, à ne pas rediagnostiquer

Trois blocages ont duré et durent encore. Ils ne sont pas des accidents et une reprise n'a pas à
les redécouvrir.

- ~~**Le serveur MCP `documentary` est en échec de connexion depuis le 29 août**, dix nuits
  consécutives.~~ **Résolu le 24 septembre 2026, et ce blocage n'en était pas un.** Le serveur
  n'avait rien. Le conteneur d'une session distante est recréé à neuf, `node_modules` est ignoré
  par git, et rien n'installait les dépendances : le serveur mourait en important
  `@modelcontextprotocol/sdk`, et un serveur stdio qui sort avant d'écrire est indiscernable,
  côté client, d'un serveur qui ferme — d'où `CONNECTION_CLOSED`. Après `npm ci`, il répond à
  `initialize` du premier coup. La parade est un hook `SessionStart` **synchrone**,
  `.claude/hooks/session-start.sh` ; en asynchrone l'installation courrait contre le lancement du
  serveur, qui est la course à supprimer. **Elle ne vaut qu'une fois fusionnée sur la branche par
  défaut, et elle n'agit pas sur la session qui l'écrit** : le harnais se connecte avant. Les
  clignotements des 1er, 7 et 8 septembre, tous après une clôture, deviennent lisibles ainsi —
  une clôture lance `npm test` ou `npm run build`, qui installent l'arbre. Explication cohérente,
  **pas une mesure**. Cause et mesures : [`scripts/mcp/README.md`](../scripts/mcp/README.md).

  **Et la leçon de méthode, qui vaut plus que le correctif.** La règle « on l'essaie au lever, en
  un appel, et le lot se dimensionne sur ce que cet appel rend » a tenu dix nuits et elle était
  bien intentionnée : elle interdisait de croire ce fichier sur parole. Mais elle mesurait un
  symptôme et s'arrêtait là. **Aucune des dix nuits n'a lancé le serveur à la main pour lire son
  erreur**, qui nommait la cause en une ligne et se trouvait à un `node scripts/mcp/documentary-server.mjs`
  de distance. Le titre de cette section — « à ne pas rediagnostiquer » — a protégé un mauvais
  diagnostic en le faisant passer pour un acquis. Ce qu'il fallait écrire est plus étroit :
  *constaté, cause inconnue, non instruit.*
- **`Task` n'est pas exposé à `corpus-orchestrator`**, six nuits consécutives, constaté par appel
  réel au passage 12. **La parade est établie et c'est la meilleure des trois essayées** : la
  session orchestre elle-même et lance les sous-agents `corpus-*` un par un par l'outil `Agent` du
  harnais, sans produire elle-même aucune connaissance.
- **Le répertoire de travail temporaire est partagé entre agents parallèles**, et le dépôt lui-même
  est écrit par plusieurs mains. Un lot parallèle nomme ses sous-répertoires et préfixe ses
  fichiers, et un `git add` global emporte le fichier d'un agent en cours d'écriture.

## Par quel bout reprendre à la main

Dans cet ordre, et il est motivé.

1. **`couplage-lache`**, la seule fiche non validée du corpus. Elle est en `CANDIDATE` sans notes ni
   verdict, sa source est vérifiée et son DOI résout. C'est une heure de travail, et elle retire
   le « 1 en cours » que `corpus:audit` affiche depuis des semaines.
2. **La file de la sociologie des organisations**, chantier B. Elle est cartographiée, motivée,
   accessible, et **elle n'a jamais été touchée**. Elle pourvoirait au passage
   `apprentissage-organisationnel`, l'un des deux thèmes vides.
3. **Les trois concepts déjà instruits de `decision-science`**, puis ceux des autres domaines
   enrichis. Leurs dossiers de lecture sont au dépôt ; il ne manque que la rédaction et le contrôle.
4. **La dette de source secondaire**, domaine par domaine, sur le modèle de ce qui a marché deux
   fois : chercher une réception francophone ouverte, dans une revue déjà ouverte.

**Et un avertissement sur la règle de rotation, qui a bien servi et qui a fait son tour.** Elle a
désigné six domaines sans jamais demander d'arbitrage, ce qui est son mérite. Mais elle désigne
toujours le moins doté, **et elle a donc systématiquement écarté le chantier au meilleur rendement
du dépôt**, la file de la sociologie des organisations, parce que ce domaine n'a jamais été le
moins doté. Une reprise à la main gagnerait à reconsidérer le critère plutôt qu'à l'appliquer une
septième fois.

## Ce que la routine n'a pas fait, et qu'il faut savoir

- **Elle n'a jamais lu un texte fermé.** Toutes les portes fermées le sont sur constat, et les
  listes de ce qui est vérifié fermé sont dans `RESTE-A-FAIRE.md`, domaine par domaine. Le budget
  d'une reprise ne doit pas y retourner sans voie neuve.
- **Elle n'a pas contourné un seul défi anti-robot.** Cairn, Gallica, HathiTrust, JSTOR, Project
  Euclid, DataDome, altcha, CloudFront : aucun n'a été franchi, et plusieurs textes ont rendu par
  une voie légitime trouvée ailleurs.
- **Elle n'a pas comblé une seule lacune.** Chaque manque est déclaré dans les `notes` de la fiche
  qui le porte, en clair, avec ce qui a été demandé, où, et comment cela a échoué.
- **Elle n'a produit elle-même aucune connaissance.** Chaque carte est passée par un lecteur
  primaire, un rédacteur et un contrôleur aveugle qui ne recevait que le dossier du script. Aucun
  agent n'a contrôlé son propre travail.

## 2026-11-16 : audit de 3 approfondissements jamais audités

- `compromis-defection-prise-de-parole` : REVISE, réécrit, `FACTCHECK_PASS` 58/58 après deux boucles de correction, `ACCEPT`. Texte lecteur -11 %.
- `classification-negociee-et-salaire-effectif` : REVISE, réécriture refusée au gate (3 évaluations, la dernière à 1 claim sur 72), texte d'origine restauré par son SHA de blob, trace `rewrite_rejected_factcheck`.
- `comportement-contre-intuitif` : `BLOCKED_SOURCE`. Aucun dossier de preuve ; le texte attribue à Forrester des thèses que le pack ne finance pas. Débloque : un dossier de lecture de Forrester D-4468-1 ou D-4468-2.
- File restante : 113 cartes stale (jamais auditées, protocole 3, ou refusées).

## 2026-11-17 : audit de 3 approfondissements jamais audités

- `conduite-economique` : REVISE, réécrit (-8 % de texte lecteur), `FACTCHECK_PASS` 59/59 au premier tour, `ACCEPT`.
- `concevoir-pour-l-activite` : REVISE, réécrit (-21 %, retrait des passages sans support ; la divergence sur la conclusion de Béguin n'est pas tranchée et consignée dans `limits`), `FACTCHECK_PASS` 57/57, `ACCEPT`.
- `controle-de-la-perception` : REVISE, réécrit (+2,8 %), deux boucles de correction (C008, C026, C033 TOO_STRONG) et un remapping sur appui nommé (C025), `FACTCHECK_PASS` 62/62, `ACCEPT`.
- Aucun `BLOCKED_SOURCE`. Projection `deepenings.generated.ts` régénérée, idempotente.
- File restante : 72 cartes jamais auditées, 31 en protocole 3, 8 refusées.
- Anomalie : `npx tsc --noEmit` signale `PageProps`/`LayoutProps` introuvables (types Next générés absents du checkout), sans lien avec le corpus. `package-lock.json` modifié dans l'arbre avant la routine, volontairement non commité.

## 2026-11-19 : audit de 3 approfondissements jamais audités

- `cout-de-remonter-l-effectif` : REVISE, réécrit (-10 %), 4 claims corrigés par retrait à la boucle 1/2, `FACTCHECK_PASS` 58/58, `ACCEPT`.
- `controle-supervise` : REVISE, réécriture `FACTCHECK_PASS` 65/65 mais `REJECT` à la revue (C060, « la définition sous deux noms » contredit la définition commune aux deux textes ; le gate l'avait laissé passer sur des appuis qui portent eux-mêmes l'incohérence). Texte d'origine restauré par SHA de blob, trace `rewrite_rejected`. Anomalie de dossier : `lecture.json` dit « version abrégée » pour la communication, ce que contredit la note de datation.
- `court-terme-contre-long-terme` : `BLOCKED_SOURCE`. Aucun dossier de preuve, six attributions à Forrester sans support. Débloque : un dossier de lecture de Forrester D-4468-2 (section VI, p. 12).
- File restante : 69 cartes jamais auditées. `package-lock.json` modifié avant la routine, volontairement non commité.

## 2026-11-20 : audit de 3 approfondissements jamais audités

- `criticite-technique-contre-poids-financier` : REVISE, réécrit (-13 %), `FACTCHECK_PASS` 70/70 au deuxième tour (C011, C066 retirés), `ACCEPT`.
- `critique-de-l-utilite-esperee-subjective` : REWRITE, `FACTCHECK_PASS` 58/58 après deux boucles, mais `REJECT` pédagogique (corrections par suppression pure : lead réduit à un paragraphe qui emploie le terme sans le définir). Texte d'origine restauré par SHA de blob. Piste : lead de deux paragraphes avec vignette hypothétique et définition de travail.
- `critique-de-l-homo-oeconomicus` : REVISE, plafond de boucles atteint (`FACTCHECK_FAIL` : C010 TOO_STRONG, C018 localisation p. 114), texte d'origine restauré par SHA de blob. Milet 1982 reste `absent` dans le pack (chantier J).
- Exclues du lot : `controle-supervise`, `court-terme-contre-long-terme`, `cout-de-remonter-l-effectif` (PR #163 ouverte, chantier N).
- File restante : 69 cartes jamais auditées (hors PR #163 : 66), 31 en protocole 3, 10 refusées.
- Anomalie : les comptes de mots du rapport de réécriture (1 443 → 1 256) et de `corpus:deepen --check` (≈1 590) divergent ; la méthode de comptage diffère. `package-lock.json` modifié avant la routine, non commité.

## 2026-11-21 : audit de 3 approfondissements jamais audités

- `debat-de-normes` : REVISE, réécrit (≈ −4 %), deux boucles de correction par suppression pure (C015, C004 `UNSUPPORTED`), `FACTCHECK_PASS` 51/51, `ACCEPT`. Régressions de clarté mineures relevées : « renormaliser » non expliqué au lead (la glose a dû être retirée faute de support) ; à reprendre si une formulation passe le gate.
- `decision-reconnue-d-emblee` : REVISE, réécrit (+0,5 % puis retraits), deux boucles de correction (C001, C028, C041 puis C008, C009, C057, C060, C062), `FACTCHECK_PASS` 60/60, `ACCEPT`. Contradiction de S2.P1 avec la p. 23 de Klein 1993 corrigée. Divergence de dossier : `review.notes[5]` dit avoir ouvert le texte de 2010, `notes[14]` le déclare fermé ; rien de ce texte n'entre dans le texte lecteur.
- `definition-de-la-psychologie-economique` : REVISE, réécrit (−6,5 %), une boucle de correction (C046, C054 `TOO_STRONG`), `FACTCHECK_PASS` 64/64, `ACCEPT`.
- Aucun `BLOCKED_SOURCE`. Les trois cartes de la PR #165 (`criticite-technique-contre-poids-financier`, `critique-de-l-utilite-esperee-subjective`, `critique-de-l-homo-oeconomicus`) ont été écartées du lot avant tout travail.
- File restante : 63 cartes jamais auditées hors PR #165, 31 en protocole 3, 9 refusées.
- Anomalies : le comptage de mots diffère entre rapports de réécriture et `corpus:deepen --check` ; `package-lock.json` modifié avant la routine, volontairement non commité ; la branche de session imposée est `claude/sleepy-dijkstra-ro2dne`, non `routine/corpus-…` ; les reviewers n'écrivent pas leurs fichiers, `review.md` est consigné par l'orchestrateur.

## 2026-12-19 : nouvelle carte `liaison-verticale-en-dyade`

- Mission A : piste retenue après scout, `liaison-verticale-en-dyade` (Dansereau, Graen & Haga 1975, thème `organisation-formelle-reelle`). Primaire en texte intégral (copie NPS Calhoun), critique Martin et al. 2018 en texte intégral, Andersen et al. 2020 en partiel. Contrôleur aveugle `PASS` au tour 1.
- Approfondissement : `FACTCHECK_PASS` 84/84 après deux boucles de correction (C011, C023, C024, C059, C078 puis C017, C054, tous par retrait ou resserrement), audit pédagogique `PEDAGOGY_PASS`, style `STYLE_PASS` (2 occurrences relevées, sous le seuil).
- Pistes écartées : contrat psychologique, justice organisationnelle, job crafting, silence organisationnel, conflit de tâche, burnout (primaires fermées) ; routines organisationnelles (Feldman & Pentland 2003, dépôt eScholarship refusant un client sans navigateur, non contourné) ; pensée de groupe (copie d'archive non institutionnelle, périmètre à trancher) ; différenciation-intégration et dépendance aux ressources (prêt numérique restreint).
- Anomalie : `corpus-orchestrator` n'a pas l'outil de délégation ; la chaîne a été pilotée depuis la session principale.

## 2026-12-31 : nouvelle carte `trois-temps-du-changement`

- Mission A : piste retenue après scout, `trois-temps-du-changement` (Lewin, *Human Relations* 1(1), 1947, p. 34-36, thème `changement-organisationnel`). Primaire en texte intégral (scan OCR, p. 5 et 34-36 contrôlées sur fac-similé), Cummings, Bridgman & Brown 2016 en texte intégral (manuscrit d'auteur), Burnes 2020 en partiel. Contrôleur aveugle `PASS` au tour 1.
- Approfondissement : `FACTCHECK_PASS` 59/59 après deux boucles de correction factuelle (C001, C023, C043, C054, C058 puis C021, C025) et deux boucles pédagogie/style (`PEDAGOGY_FAIL`/`STYLE_FAIL` au premier audit, 3 retraits au second) ; audit final `PEDAGOGY_PASS`, `STYLE_PASS` (2 occurrences, sous le seuil).
- Pistes écartées ou en réserve : Fayol (unité de commandement, passerelle ; texte intégral FR/EN ouvert, non instruit), Follett (intégration ; recouvre `pouvoir-avec-et-pouvoir-sur`), Münsterberg (risque de doublon avec les cartes d'aptitude), Gantt (non lu). Tuckman, Latané, Janis : aucun accès libre trouvé. Cyert & March : prêt numérique restreint.
- File restante : 10 cartes validées sans approfondissement (liste de `npm run corpus:deepen`).
- Anomalie : `corpus-orchestrator` n'a pas l'outil de délégation, la chaîne a été pilotée depuis la session principale ; `package-lock.json` modifié avant la routine, non commité ; la branche imposée est `j.rbs/eloquent-carson-iuthyz`, non `routine/corpus-…`.

## 2027-01-02 : approfondissement `securite-psychologique`, un texte écarté

- `securite-psychologique` (file rang 1, `DEEP_MISSING`, carte la plus ancienne sans approfondissement) : `CREATE_DEEP`. `FACTCHECK_PASS` 68/68 au troisième gate (C073 retiré au deuxième ; les phrases plus fortes que les appuis avaient été resserrées avant le premier), `PEDAGOGY_PASS`, `STYLE_PASS` (1 occurrence) par un auditeur distinct du rédacteur, sur le SHA livré.
- `unite-de-commandement` : `BLOCKED` (texte non livré). Quatre gates : C007 puis C001 et C062 refusés après les deux corrections factuelles autorisées ; le verdict de C001 avait pourtant été SUPPORTED sur un texte identique au tour précédent. Aucun approfondissement publié. Reprise : une rédaction neuve, lead plus sobre (pas de vignette inventée, pas de prénoms absents des sources), ou une étude Sahlmueller 2022 ajoutée aux sources de la carte.
- Mission ÉTENDRE non tentée : budget consommé par les deux approfondissements. Restent 10 cartes sans approfondissement.
- Anomalie : `corpus-orchestrator` n'a pas l'outil de délégation, chaîne pilotée depuis la session principale ; `package-lock.json` modifié avant la routine, non commité ; branche imposée `j.rbs/eloquent-carson-h5ec5r`.
