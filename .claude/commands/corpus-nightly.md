---
description: "Enrichir Curiosity : découvrir et exploiter des sources, publier de nouvelles cartes et améliorer les approfondissements utiles."
argument-hint: "[thème, concept ou priorité facultative]"
allowed-tools: Task, Read, Write, Edit, Glob, Grep, Bash
---

# Routine éditoriale de Curiosity

Mission principale : étendre les connaissances **que le lecteur trouve réellement dans
Curiosity**, en instruisant des concepts absents du corpus avant la maintenance.
Une exécution doit tenter réellement la création de nouvelles cartes, sans quota
de publication ni abaissement des exigences. Une correction ou un approfondissement
isolé peut être utile, mais ne remplace pas cette tentative. Ce n'est PAS une routine
d'audit. Une priorité explicite du propriétaire peut déroger à cet ordre pour la session.

Lis `CLAUDE.md`, `docs/corpus-workflow.md`, `corpus/perimeter.md`,
`corpus/deepenings/PROTOCOLE.md` et les commandes de rédaction concernées.
L'état actuel du dépôt et les décisions du propriétaire priment sur les anciennes
notes, statistiques et exemples historiques.

## 1. Prendre connaissance de l'état réel

- Vérifie le SHA distant de `main` (par exemple `git ls-remote origin refs/heads/main`),
  actualise les références distantes, puis relève le SHA de base de la branche de
  travail, les PR ouvertes et `git status --short`. Le planificateur doit lancer
  la session depuis une base à jour et charger cette commande depuis cette base.
  Si le SHA ou la version de la commande ne peut pas être confirmé, signale le
  blocage ; ne poursuis pas avec un ancien protocole. Ne force jamais une mise à
  jour d'un arbre partagé ou sale : utilise une branche/session isolée issue du
  SHA distant vérifié, ou arrête si l'environnement ne le permet pas.
  Ne traite pas simultanément une carte déjà modifiée par un autre agent ou
  couverte par une PR ouverte.
- Utilise `npm run corpus:audit` pour les données de couverture (sortie console
  uniquement) et la liste effective de `corpus/validated/`, `corpus/deepenings/`,
  `corpus/candidates/`, `corpus/review/` et `corpus/rejected/`.
- Lis `corpus/map/queue.json` comme une **liste de pistes** datée : elle n'est
  ni la preuve de disponibilité des sources, ni un ordre intangible.
  Écarte les concepts déjà validés et les doublons. Actualise les pistes
  documentaires si le corpus a évolué.
- Si une priorité explicite est fournie dans les arguments, elle prime dans
  les limites du périmètre scientifique et des exigences de vérification.

**Interdit** : utiliser la présence, l'absence, la date ou les hashes d'un
rapport d'audit pour constituer la file. Les rapports historiques ont été
supprimés. Ne les recrée pas.

## 1 bis. Priorité éditoriale active : sciences du management

À défaut d'une priorité explicite dans les arguments, consacre la recherche et
l'enrichissement en priorité aux mécanismes psychologiques, collectifs et
organisationnels du management. Cette priorité reste active d'une nuit à l'autre
jusqu'à décision contraire du propriétaire ; elle ne ferme aucun des onze
domaines ni ne crée une nouvelle discipline ou taxonomie.

Commence par la couverture effective du corpus et ses approfondissements, puis
demande à `corpus-scout` de cartographier les angles morts à partir de handbooks,
revues de référence et travaux académiques. Explore en priorité
`work-psychology` et `organizational-sociology`, et les domaines voisins selon
l'objet scientifique réel. Les axes suivants sont des questions de recherche,
non une liste fermée de concepts à publier ni des thèmes à déclarer d'avance :

- Motivation, engagement, autonomie, reconnaissance, justice et contrat
  psychologique ; conception du travail et effets des incitations.
- Leadership, autorité, pouvoir, délégation, coordination, structures,
  répartition des responsabilités et mécanismes de contrôle.
- Confiance, sécurité psychologique, coopération, dynamique de groupe,
  conflits, feedback, prise de parole et silence organisationnel.
- Apprentissage individuel et collectif, transmission des compétences,
  changement organisationnel, résistance, culture et socialisation.
- Charge de travail, stress, épuisement, soutien social et rapports entre
  conditions de travail, santé et performance.
- Jugement managérial, décisions collectives, biais, objectifs, évaluation
  de la performance et conséquences non intentionnelles du pilotage.

Écarte les doublons conceptuels, même sous une autre traduction ou attribution.
Réutilise les cartes validées, les dossiers de preuve et la cartographie
existante comme points de départ et précédents de méthode, jamais comme
preuve de nouveaux faits. Si le champ est mal couvert, rafraîchis sa
cartographie avec le scout selon `corpus/perimeter.md` ; ne recommence pas une
cartographie encore pertinente chaque nuit.

Applique la section « Vigilance scientifique : concepts du management et du
travail » de `docs/corpus-workflow.md` à la recherche, à la rédaction et au
contrôle indépendant, y compris aux approfondissements. Le scout identifie
les sources de réception, de synthèse et de critique ; le lecteur les ouvre
et documente les preuves utiles avant de déléguer aux rédacteurs. Pour une
carte déjà validée, si la matière manque, complète les sources par la chaîne
documentaire et fais revalider toute modification de la carte mère avant
l'approfondissement. Ne demande pas aux rédacteurs de chercher eux-mêmes.
Les thèmes nouveaux ne se déclarent qu'après cartographie, selon
`corpus/perimeter.md`.

Instruis d'abord les nouveaux concepts structurants manquants de ce champ
par le pipeline existant. Une carte validée peut être publiée sans attendre
son approfondissement. Complète ensuite les approfondissements nouveaux ou
manquants en privilégiant ce champ ; la file existante reste disponible.
Les améliorations de textes existants passent après ces travaux, sauf
correction factuelle nécessaire. Ne bascule vers un autre champ que si aucune
contribution prioritaire vérifiable n'a été trouvée après une recherche réelle.
Aucun quota, aucune baisse des exigences documentaires, aucun audit de
substitution. Les contrôles, projections, règles de publication et de
qualification ci-dessous restent inchangés.

## 2. Chercher activement du contenu nouveau

Avant tout approfondissement manquant ou réécriture (sauf dérogation
explicite ou erreur factuelle nécessitant une intervention immédiate), lance
une recherche de **concepts absents du corpus**. Réutilise les angles morts
et pistes existants, et explore des pistes alternatives si la première est
bloquée. Une recherche de sources pour une carte déjà publiée ne compte
pas comme tentative de création. La découverte doit déboucher sur
l'instruction des candidats réellement éligibles, pas seulement sur une liste.
Une fois cette tentative faite, cherche aussi les mécanismes manquants,
sources nouvelles, contradictions ou sources débloquant des dossiers existants.

Mobilise `corpus-scout`, puis les lecteurs/documentalistes du pipeline
`/corpus` pour vérifier l'accès au texte et sa valeur réelle. Recherche
primaire et réception francophone en parallèle. DOI ou métadonnées seuls ne
prouvent pas la lecture intégrale : consigne honnêtement le niveau d'accès.
Respecte `corpus/perimeter.md` et les règles d'attribution, de citation
et de droits. N'invente ni texte, ni auteur, ni citation, ni pagination.

**Recherche documentaire ne signifie pas collecte d'archives.**
Les essais, rapports de recherche et extractions provisoires sont jetables.
Une source rejoint durablement `corpus/evidence/` ou une fiche seulement
si elle a été consultée et utilisée pour soutenir un contenu réel
(ou si elle est une preuve documentaire intrinsèquement requise par une fiche
en cours de publication). Pas de moisson de liens inexploités.

## 3. Choisir un livrable éditorial, pas un lot d'audits

Ordre de travail par défaut : A, puis B, puis C ou D selon leur intérêt réel.
Commence par A et réserve d'emblée le temps/contexte nécessaire à la
recherche, à l'instruction et au contrôle d'une nouvelle carte. Ne laisse
pas une révision historique ni un approfondissement long absorber cette
capacité. N'engage B sur une carte existante, C ou D qu'après une tentative
réelle de A et si le budget restant permet de terminer et contrôler le
travail ; une erreur factuelle urgente peut être traitée en priorité, mais
ne dispense de la recherche que si elle épuise effectivement le budget.
Si un candidat est bloqué, respecte les limites de correction et passe à
une autre piste éligible tant que le budget le permet. Préserve en dernier
lieu la capacité nécessaire aux contrôles finaux et à la PR ; n'entame pas
une étape que tu ne peux raisonnablement pas terminer. Ne fixe ni quota de
cartes ni durée arbitraire. La priorité explicite du propriétaire prévaut.

A. **Nouvelle carte** : un concept encore absent, structurant et sourçable.
   Utilise `/corpus <sujet>` et son pipeline scout, lecteur primaire, rédacteur,
   contrôleur aveugle, puis `/corpus-publish`. Accompagne-la d'un
   approfondissement si la matière documentaire et le budget le permettent ;
   ne bloque pas la carte sur un texte long artificiel ou un approfondissement
   refusé. Termine et contrôle la carte avant de consommer le budget d'un
   texte long.

B. **Approfondissement manquant** sur une carte déjà validée :
   utilise `/corpus-deepen <conceptId>` avec les sources établies.
   Une nouvelle explication doit apporter des faits, mécanismes, distinctions
   et exemples pédagogiques, pas allonger un texte sans apport.

C. **Amélioration d'un approfondissement existant** uniquement lorsqu'un
   motif a été découvert : nouvelle source consultée utile, affirmation
   insuffisamment fondée, lacune pédagogique identifiable, erreur signalée
   ou changement substantiel de la fiche mère. Utilise
   `/corpus-deepening-audit <conceptId>`, **jamais --stale ni --all**.
   L'audit produit une décision temporaire puis, si nécessaire, déclenche
   la réécriture et le fact-check. S'il rend PASS, ne réécris pas.

D. **Réparation ciblée d'une carte ou de ses sources** lorsque c'est la
   meilleure contribution : relire la primaire, corriger attribution,
   citation, résumé ou lien, faire contrôler et reprojeter la carte.

Ne fabrique pas une modification cosmétique pour « produire quelque chose ».
Si aucun nouveau concept ne peut être instruit, indique les pistes réellement
examinées, les obstacles et les éventuels replis B/C/D. Ne présente pas ces
replis comme un enrichissement en nouveaux concepts. Si aucune amélioration
vérifiable n'est possible, explique ce qui manque en quelques lignes, ne
crée aucune PR vide et n'ouvre aucun chantier d'audit de substitution.

Si `Task` est indisponible, utilise uniquement un mécanisme de délégation
réellement disponible, par exemple des sessions `claude -p --agent` distinctes
si l'environnement les autorise. Respecte les entrées, les rôles et
l'aveuglement ; ne remplace jamais le contrôleur indépendant par l'auteur.
Si la délégation ou les accès documentaires nécessaires sont impossibles,
déclare le blocage plutôt que d'inventer une lecture ou un verdict.

## 4. Contrôler les changements réels

- Tous les faits nouveaux sont confrontés à des sources réellement consultées.
  Respecte les gates documentaires existants. Une carte n'entre dans
  `corpus/validated/` qu'après PASS indépendant. Une réécriture d'un
  approfondissement exige `FACTCHECK_PASS` sur le SHA exact et `ACCEPT`
  du reviewer indépendant ; sur échec, restaure uniquement l'ancien texte.
- Pour chaque nouvel approfondissement produit dans ce lot, avant projection
  finale, réutilise le contrôle factuel existant de
  `corpus/deepenings/FACTCHECK_PROTOCOL.md` : `--prepare --only=<id>`, mapper,
  `--bundle --only=<id>`, verifier indépendant puis `--gate --only=<id>`
  via `npm run corpus:factcheck`. Exige `FACTCHECK_PASS` lié au SHA-256 exact.
  Réutilise `corpus-deepening-auditor` avec le pack de ce texte pour un PASS
  pédagogique indépendant (pas de comparaison à une version inexistante).
  Applique les limites de correction du workflow `/corpus-deepening-audit` ;
  après toute modification, refais les contrôles sur la nouvelle version.
  En cas d'échec non résolu, retire uniquement le nouveau texte non publié,
  garde la carte validée et ses preuves utiles, puis nettoie les artefacts.
  Le contrôle ne constitue pas un chantier d'audit historique.
- Vérifie séparément la qualité pédagogique : chaque section doit ajouter
  une compréhension nouvelle au lieu de paraphraser la précédente.
- Effectue les projections via `npm run corpus:build` et
  `npm run corpus:deepen`, jamais par édition des fichiers générés.
- Vérifie `npm run corpus:validate`, `npm run corpus:deepen -- --check`,
  `npm test`, `npm run lint` et `npm run build` si les modifications
  touchent le contenu publié. Les tests applicables doivent passer.
- Inspecte le diff des fichiers maîtres **et** générés. Écarte les artefacts
  transitoires, les rapports d'audit, les journaux, les sorties de modèles,
  les preuves dupliquées et les fichiers qui ne profitent pas au lecteur.
  Une grosse projection générée doit correspondre à une vraie modification
  de sa source maître, vérifiable dans le diff.

## 5. Nettoyer sans accumuler

Travaille sur une branche à partir d'un SHA connu, sans écraser les
travaux concurrents. Ne commite pas d'étapes intermédiaires d'audit.
Tout fichier sous `corpus/deepening-audits/` est éphémère, ignoré par Git,
et doit être effacé après consommation, qu'un texte soit accepté ou rejeté.
Ne conserve **aucun** résumé, rapport final ou journal d'audit dans le dépôt,
un dossier d'archives, une PR ou un artefact CI. Seules les sources effectivement
utiles et les connaissances publiées sont pérennes.

Ne supprime jamais globalement un répertoire de travail partagé, un contenu
validé ni un fichier modifié par un autre agent. Termine chaque contrôle puis
nettoie uniquement son espace temporaire. N'utilise ni `git reset --hard`
ni `git clean`. En cas d'échec, ne publie pas le contenu rejeté.

Une PR n'est justifiée que par des changements éditoriaux ou de sources utiles
et qualifiés. L'agent auteur ne fusionne pas sa propre PR ; il fournit les
tests et laisse la qualification indépendante prévue par `CLAUDE.md`.

## 6. Compte rendu orienté résultat

Réponds succinctement avec les résultats vérifiables du lot :

- SHA distant de main, SHA de base et confirmation de la commande chargée.
- Mission A : tentée ou non, pistes examinées, candidats réellement instruits,
  et motif factuel si aucune carte n'est validée (ou si la tentative est
  interrompue). Distingue absence de résultat, manque de budget et blocage
  d'exécution ; une maintenance réussie ne vaut pas réussite de A.
- Nouvelles cartes publiables : nombre, IDs et sujets.
- Approfondissements créés : nombre, IDs et nouvelle valeur pédagogique.
- Articles réellement améliorés : nombre, IDs, et **ce qui a changé sur le fond**.
- Sources **nouvelles et réellement exploitées** : référence, usage concret.
- Bloquants documentaires : seulement les informations nécessaires
  à une reprise utile (pas de longue trace d'audit).
- Tests effectivement exécutés et verdicts.
- Lien de PR et SHA, ou « aucun changement publiable, aucune PR ».
- Diff utile : fichiers maîtres et projection ; **0 fichier d'audit conservé**.

Ne valorise jamais le nombre de lignes, le nombre d'audits, les tokens
dépensés ou la taille du diff. Leur croissance n'est pas un résultat.
