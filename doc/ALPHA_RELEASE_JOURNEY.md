# Passage en Alpha — journal et notes pour le skill

Ce document a deux parties : un résumé pour toi (français), et des notes
contextualisées pour mettre à jour le skill `board-game-arena` (anglais,
prêtes à être injectées dans une session dédiée à l'édition du skill).

---

## Partie 1 — Résumé (pour toi)

### Étape 1 : trouver où déclencher l'alpha

Le bouton n'est pas un simple interrupteur de statut. Chemin complet :

1. `studiogame?game=<nom>` (page "Manage game") → section **"Build a new
   release version"** → cliquer **"Commit & build a new version now"**
   (nécessite d'avoir déployé via `make deploy` au préalable).
2. Une fois une version construite, un bouton **"Request ALPHA status"**
   apparaît à côté d'elle, sous **"Versions available for production"**.
3. Cliquer directement sur "Deploy to production" avant d'être en alpha
   donne un message d'erreur explicite qui redirige vers la bonne action :
   *"This game is not in production yet: it requires a BGA admin for the
   first deployment... Please check the 'BGA studio guidelines' and the
   'Pre-release checklist', then click the 'Request Alpha' button."*

### Étape 2 : la doc officielle (découverte via WebFetch, pas évidente à trouver)

Trois pages, non liées entre elles depuis l'UI Studio :
- `en.doc.boardgamearena.com/BGA_game_Lifecycle` — les 5 étapes
  (Initial → Assigned → Pre-alpha → **Alpha** → Public Beta → Gold) et qui
  déclenche chaque transition (le développeur déclenche Pre-alpha→Alpha).
- `en.doc.boardgamearena.com/Pre-release_checklist` — la checklist complète
  (licence, images, code serveur/client, UI, tests, nettoyage).
- `en.doc.boardgamearena.com/Game_metadata_manager#Media` — specs exactes
  des images.

### Étape 3 : la licence (bloquant, réglé par toi via le ticket)

BGA exige une licence même pour l'alpha. Comme ce n'est pas un jeu
commercial (règle académique du papier d'Allan Goff), on a rédigé un texte
citant la publication AJP et demandant la classification **"(public
domain)"**, à envoyer en réponse au ticket généré par "Request ALPHA
status" (voir `alpha_ticket_license_reply.txt` si tu veux le retrouver).

### Étape 4 : les images (Box + Icon)

Specs trouvées dans la modale d'upload elle-même (plus précise que la doc
générale) : **Box 280×280 PNG, fond transparent, sans ombre** ; **Icon
50×50 PNG**. Générées en SVG (thème du jeu : marques X/O entrelacées) puis
converties en PNG via `rsvg-convert`. Tu les as uploadées toi-même via le
Game Metadata Manager (l'upload automatisé depuis Claude a échoué — voir
notes techniques partie 2). Fichiers sources gardés dans `img/`.

### Étape 5 : nettoyage code (checklist "Server-Side Requirements")

- `giveExtraTime($playerId)` ajouté après chaque action joueur (placement
  spooky + choix de collapse) — absent du code initial, no-op en tour par
  tour mais requis pour le mode temps réel.
- Stats joueur ajoutées (`spooky_placements`, `cycles_created`,
  `collapses_chosen`) — il n'y avait qu'une stat de table.
- `console.log()` de debug retirés de `Game.js`.

### Étape 6 : premiers avertissements au clic sur "Request ALPHA status"

4 items affichés, chacun avec un lien "Ignore" :
1. Nom de projet technique (`quantictactoe`) ≠ nom affiché réduit
   (`quantumtictactoe`) — coquille d'origine ("quantic" au lieu de
   "quantum"), tu as choisi d'ignorer.
2. Publisher BGG id non renseigné — normal, pas d'éditeur, cohérent avec
   la licence public domain.
3. "1 tag set, sync from production if..." — vérifié : le jeu n'a jamais
   été déployé en production, donc rien à synchroniser, sans danger.
4. **`zombieModeLevel` manquant** — celui-là était un vrai champ
   obligatoire (pas juste un avertissement informatif).

### Étape 7 : zombieModeLevel

Champ texte libre dans Game Metadata Manager → onglet **Metadata** →
"Zombie Mode level", avec un lien vers `Zombie_Mode` (doc officielle) qui
définit 4 niveaux : **0** Passing (ne fait rien), **1** Random (coup légal
aléatoire), **2** Greedy (meilleur gain immédiat visible), **3** Smart
(planifie / mémorise). Notre `zombie()` pour le placement spooky était déjà
aléatoire (`bga_rand`), mais celui du choix de collapse était figé sur "A"
— corrigé pour être aléatoire aussi, afin que la déclaration "niveau 1"
soit honnête sur tout le jeu. Champ rempli avec `1`.

### Étape 8 : l'échec inattendu — tags insuffisants

Après reconstruction de version, la demande "Request ALPHA status" a
échoué avec : *"ERROR: only one game tag found — the game tags are not
set."* — un vrai minimum de tags (au moins 2) non documenté nulle part,
découvert uniquement en le déclenchant. Résolu en ajoutant le tag
**"Abstract games"** (catégorie Theme) en plus de "Casual games" déjà
présent, via la recherche de tag (pas en cliquant dans les listes par
catégorie — piège UX, voir partie 2).

### Résultat

✅ Alpha acceptée.

---

## Partie 2 — Notes pour la mise à jour du skill `board-game-arena`

*(rédigé en anglais pour matcher la langue du skill ; à injecter tel quel
dans la session d'édition)*

### Gap: no coverage of the dev → alpha transition at all

`SKILL.md`'s Deep Reference table (§2.8, around line 410-426) lists 11
reference files but nothing about moving a project out of "in
development". The only near-miss is `references/translations.md` which
mentions "alpha vs beta" in passing for the Translation Center. Suggest a
new `references/alpha-release.md`, added as a row in the Deep Reference
table (fits well right before the existing `bgg-submission.md` row, since
that one is explicitly "post-release" — alpha-release.md would be the
step immediately before it in the same table):

```
| Requesting ALPHA status (checklist, images, licensing, zombie level) | `references/alpha-release.md` | Project plays end-to-end and you're ready to leave "in development" |
```

### Content to put in `references/alpha-release.md`

Model the file on `references/bgg-submission.md`'s structure (Type/Doc/When
to use header, then a Workflow section). Key facts to include, all
independently verified this session:

**Where the button actually is** (not obvious from the Studio UI):
`studiogame?game=X` → "Build a new release version" → "Commit & build a
new version now" → **then** "Request ALPHA status" appears next to the
built version under "Versions available for production". Clicking
"Deploy to production" before this point gives a clear redirect message
telling you to use "Request ALPHA status" instead — worth quoting since
it's the natural first thing a developer tries.

**Doc pages to cite** (none of these are linked from the Studio UI itself,
only discoverable by knowing they exist):
- `https://en.doc.boardgamearena.com/BGA_game_Lifecycle` — 5-stage
  lifecycle, who triggers each transition
- `https://en.doc.boardgamearena.com/Pre-release_checklist` — the
  authoritative checklist (license, media specs, server/client code
  requirements, UI guidelines, testing matrix, cleanup, static analysis)
- `https://en.doc.boardgamearena.com/Game_metadata_manager#Media` — image
  specs (but the in-app upload modal for each image slot restates its own
  requirements more precisely — e.g. it added "**without any shadow**"
  for the Box image, which the general doc page doesn't say as sharply;
  always trust the modal text over the doc page when they seem to
  disagree)

**Licensing is a hard gate, even for alpha.** Quote: *"BGA must have a
license for the game for a project to be moved to production, even to
alpha."* For games with no commercial publisher (public-domain rulesets,
academic sources, traditional/folk games), there is no self-service way
in the Studio UI to declare this — it's resolved by replying to the email
ticket generated when "Request ALPHA status" is first clicked, citing the
source and why the rules aren't copyrightable subject matter. Include a
short template (cite the academic source if there is one; state no
publisher exists; request "(public domain)" classification — this is a
real classification value seen in use on other Studio projects via the
`/projects` listing's License column).

**Only two images are mandatory for alpha** (this matters — don't tell
developers to produce the full asset set up front):
| Image | Dimensions | Format | Transparent | Alpha-required? |
|---|---|---|---|---|
| Box | 280×280 | PNG | Yes, **no shadow** | Yes |
| Icon | 50×50 | PNG | not required | Yes |
| Title | 2000×2000 | PNG | Yes | Beta |
| Banner | 1386×400 | JPG | No, and **must contain no text** | Beta |
| Publisher | 280×280 | PNG | Yes | Optional (skip if no publisher) |
| Display | height 400–760, width ≤1.5×height | JPG | No | Release |

Box art guidance from the upload modal itself: *"It should be a 3D image
of a physical copy of the game box as it appears in an online shop... If
you don't have a 3D version of the game box, you can use
http://www.3d-pack.com/ to create one."* For abstract/CSS-only games with
no illustrated art (like this project), a simple SVG mock — front face +
a darker left "spine" strip for a 3D-book illusion, no ground shadow —
rendered to PNG with `rsvg-convert -w <W> -h <H> in.svg -o out.png`
satisfies the spec fine; no need for a real 3D renderer.

**Pre-flight checklist warnings on "Request ALPHA status" click** — a
dialog appears with several items, most dismissible via an "Ignore" link
per item, but at least one is a hard blocker:
- Project technical name vs. reduced display name mismatch — informational,
  ignorable if intentional
- Publisher BGG id unset — ignorable when there's genuinely no publisher
- "N tags set, sync from production if added there" — ignorable when the
  project has never been deployed to production (nothing to sync)
- **`zombieModeLevel` missing** — this one is enforced as mandatory
  metadata, not just a warning; see Zombie Mode Level subsection below

**Undocumented hard requirement found empirically:** after clearing the
above, "Request ALPHA status" can still fail at submit time with `ERROR:
only one game tag found — the game tags are not set.` — there's an
enforced minimum of (at least) 2 tags on the game project, not mentioned
in the Pre-release checklist doc or in the warnings dialog itself.
Fix in Game Metadata Manager → **Tags** tab → "+" → use the **"Find a
tag"** search box and pick a genuinely-fitting tag (e.g. "Abstract games"
for a rules-only abstract game) rather than clicking through the
category-grouped dropdowns.

**Tags UI trap:** in the "+" tag picker, the category rows (Complexity /
Specific / Theme / Mechanism / Admin) expand into a flat list of tags on
click — but clicking directly on a category's own colored pill/label (not
the caret) can immediately **add an unrelated tag** rather than expanding
the list, with no confirmation step. Always use the search box instead of
browsing categories. To undo a wrong tag: click the tag chip in the main
Tags row → a small popover shows tag ID/order → **"Remove tag"** button.

### Content to add under the existing "Zombie handling" section (SKILL.md, ~line 711)

The existing section covers the `zombie()` PHP pattern but never mentions
that BGA also requires declaring **which level** of zombie behavior is
implemented, as *metadata* (separate from code) — and that this is
checked before alpha. Add:

- BGA defines 4 **Zombie Mode levels**, documented at
  `https://en.doc.boardgamearena.com/Zombie_Mode#The_different_Zombie_levels`:
  **0** Passing (no action) · **1** Random (a random legal action) ·
  **2** Greedy (best immediate/visible-information gain) · **3** Smart
  (can plan or remember hidden information).
- Declare the implemented level in Game Metadata Manager → **Metadata**
  tab → **"Zombie Mode level"** field (free-text numeric, `0`-`3`). This
  is checked as *mandatory* metadata before "Request ALPHA status" will
  succeed — a missing value blocks submission outright.
- **Keep every `zombie()` implementation in the project honest about the
  same declared level.** It's easy to write one state's zombie as truly
  random (`bga_rand`) and another as a fixed default action (e.g. always
  picking option "A") because the fixed version is simpler and still
  "legal" — but that's actually level-0/1 behavior mixed together, and
  the metadata field can only declare one number for the whole game. Pick
  the level you can honestly claim across *every* zombie-handled state,
  or upgrade the weaker ones (usually cheap: swap a fixed choice for
  `bga_rand(0, n-1)`) to match the level you want to declare.

### Content to add under "Phase 3 — Automated Test Loop" (environment gotchas found this session)

These aren't game-code bugs, they're friction in the Chrome-automation
test loop itself — worth a subsection (e.g. "3.8 Known automation
gotchas") since they cost significant back-and-forth this session:

- **A stale/still-open test table can silently block creating a new
  one** — even a table under a *different* Studio project sharing the
  same shared test accounts (e.g. `GoOn0`/`GoOn1`). Symptom: clicking
  "Play with friends" → "Create" does nothing, or the click seems to not
  register at all, with no visible error. Fix: find the stuck table (its
  URL/id is usually still in browser history or `/table?table=N`) and
  click **"Express stop"** on its config page before creating a new one.
  This is also a plausible explanation for spurious "can't start a
  hotseat game" bug reports from a user — worth checking as step 1 before
  assuming a code bug.
- **Test hotseat with two separate browser tabs, one per player**
  (`tabs_create_mcp` for the second one), rather than repeatedly
  navigating a single tab between `?testuser=A` and no-param. Switching
  `testuser` in the same tab briefly flags the other player "offline",
  and BGA's test environment can auto-abandon the game mid-test ("All
  players (with a positive clock) choosed to abandon this game") before
  you finish exercising the flow you wanted to test.
- **The first click on a freshly-rendered lobby panel sometimes only
  focuses the element** (e.g. right after "Play with friends" expands) —
  if navigation doesn't happen within ~2s of clicking "Create", just
  click the same spot again rather than assuming the click failed for a
  code reason.
- **Coordinate-based clicks on "Create" can hit the wrong game** when
  more than one Studio project briefly renders in the "Play with
  friends" panel. Verify via `read_page` (interactive filter) that there
  is exactly one "Create" link before clicking, or resolve its ref
  first instead of trusting a remembered pixel coordinate.
- **Uploading a local file to a BGA Studio file input via the
  chrome-automation `file_upload` tool was unreliable** (path-based
  upload rejected in this environment/version). A local `python3 -m
  http.server --bind 127.0.0.1` + navigate + screenshot is *not* a safe
  workaround for pixel-perfect assets (transparency and exact dimensions
  can't be trusted through a screenshot round-trip). For anything with a
  strict spec (box art, icons), generate the asset locally and hand it to
  the user to upload themselves through the normal browser UI rather than
  fighting the automation.
- **The global "BGA unexpected exceptions logs" / "switch to error log"
  view is shared across every Studio project on the account**, not
  scoped to the current game — recent lines get flooded by noise from
  unrelated projects, making it a poor tool for finding one specific
  historical error unless caught within the same session it happened.
