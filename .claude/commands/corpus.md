---
description: Instruire un ou plusieurs concepts par le pipeline documentaire, jusqu'à la carte affichable
argument-hint: <auteur, thème ou concept> [nombre de candidats]
allowed-tools: Task, Read, Write, Edit, Glob, Grep, Bash
---

Lance le pipeline documentaire du corpus sur : **$ARGUMENTS**

Délègue à `corpus-orchestrator`. Tu ne produis toi-même aucune connaissance :
tu transmets la demande et rends compte du résultat. Lis les règles canoniques
de `docs/corpus-workflow.md` et `corpus/perimeter.md`. Pour les sujets du management,
applique leur vigilance scientifique à chaque étape.

## Le livrable

Utilise exclusivement `corpus/schema/carte.schema.json` et les champs actuels :
`id`, `slug`, `status`, `title` (48 caractères max), `themes` et si nécessaire
`theme_labels` et `domain`, `authors`, `attribution_note`, `quotation`
(facultative, 150 caractères max, verbatim localisé et traduction déclarée),
`hook` (85 max), `summary` (170 max), `sources` (5 max, au moins une primaire
réellement consultée en texte intégral), `review`. Respecte aussi les règles
et plafonds du validateur. Une citation inexistante reste nulle ; aucune
affirmation ne s'appuie sur une source non lue.

## Chaîne existante

0. Si la cartographie manque ou est périmée, demande à `corpus-scout` de
   cartographier le champ depuis les handbooks et revues, selon le périmètre.
   Réutilise la cartographie et la file `corpus/map/queue.json` existantes,
   en écartant les doublons et les entrées déjà validées.
1. `corpus-scout` repère les concepts admissibles et vérifie les voies
   d'accès aux primaires ; recherche académique et francophone en parallèle.
2. `corpus-primary-reader` ouvre les textes et constitue les preuves de
   lecture dans `corpus/evidence/<id>/lecture.json`. Il ouvre aussi les
   sources secondaires utiles à la vigilance scientifique si nécessaire.
3. `corpus-card-writer` rédige en lot les cartes à partir des lectures
   établies, au format carte actuel. Le rédacteur ne fait pas de recherche.
4. `npm run corpus:brief -- <id>` génère le seul dossier transmis à
   `corpus-blind-reviewer`, distinct de l'auteur, qui contrôle attribution,
   citation, sources et prose. Deux tours de correction maximum ; rejette
   ensuite le candidat non conforme sans bloquer les autres.
5. `corpus-editor` applique les verdicts PASS, valide et projette via
   `/corpus-publish`. Aucun passage en validated sans PASS indépendant.

Aucun quota ni équilibrage artificiel. Sans argument, pars des pistes encore
non instruites de la file, avec la priorité éditoriale active si applicable.
Si aucune primaire n'est réellement accessible, pas de carte. Si `Task`
est indisponible, suis le mode de délégation distinct prévu par
`/corpus-nightly` ; aucune substitution du contrôle par l'auteur.

## Compte rendu

Indique le sujet, les candidats réellement instruits, les cartes validées
(IDs, avec/sans citation), les cartes en revue ou rejetées et les motifs,
puis les contrôles exécutés et l'état de projection. Pas de rapport d'audit
pérenne.
