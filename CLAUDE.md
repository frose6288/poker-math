# Poker math lab: project brief

Read this before changing anything. It records what the app is, where it lives, how to update it, and the deliberate decisions behind it, so they don't get "fixed" by accident.

## What it is
A single-file HTML study app for a live, low-stakes 9-max cash-game player ($1/$2–$1/$3) learning poker math. Built in a Claude chat in December 2026. Five views, hash-routed.

**Navigation (v4):** a slim sticky top bar (logo + Terms). Tabs read **Home · Learn · Drill · Play · Review** (v6 added Review; at 720–1099px the tabs drop their color squares and shrink so the top bar fits on one line); on phones (<720px) they're a fixed bottom tab bar, on wider screens they sit in the top bar. The big yellow hero header shows only on Home. Each tool view opens with a title and a **How it works** button (pop-up sheet) that holds the how-to text.

**Two tracks (v4, extended v5):** everything is split into **The basics** (Modules 1–3, lessons 1–12: before the flop, outs, pot odds) and **Advanced · optional** (Modules 4–5, lessons 13–18: implied odds, EV, MDF, bluffs). The advanced material is labeled, always visible, never hidden, with a "skip until the basics feel automatic" note.

1. **Home** (`#home`, default): hero, short pitch with a "Continue with lesson N" button, "the decision in 3 questions", the two track cards (each with Learn/Drill/Play steps, progress and a button to the first unfinished lesson in that track), one compact row per tool, and a note that hand rankings are assumed.
2. **Tutorial** (`#learn`): 18 lessons in 5 **modules** (never "units"):
   - Module 1, Before the flop (v5, yellow): 1 why position matters (9-max seat strip UTG, UTG+1, MP, LJ, HJ, CO, BTN, SB, BB colored early/middle/late/blind; who acts first/last; why acting last makes money), 2 starting hands by seat (shorthand incl. T = ten; open-raise ranges for Early/Middle/Late; raise don't limp, $8–$10 open + about $2 per limper at $1/$2; dominated offsuit aces/kings), 3 preflop math (combos 6/4/12/16, blockers, set mining ≈ 11.8% ≈ 7.5 : 1 with the 15–20× effective-stack live rule, suited adds only 2–3%).
   - Module 2, Outs & drawing odds: 4 what counts as an out, 5 draws to know cold (tappable draw table with definitions and examples), 6 rule of 2 and 4 (flop-first), 7 tainted and dead outs, 8 odds vs. percentages.
   - Module 3, Pot odds: 9 pot odds as a ratio, 10 break-even % (definition, "play the spot 4 times" picture, the classic mistake, "same price, two ways"), 11 call or fold (links to the game), 12 bet-size cheat sheet (defines b = bet ÷ pot and derives b ÷ (1 + 2b)).
   - Module 4, Implied odds: 13 implied odds, 14 reverse implied odds.
   - Module 5, EV, MDF & bluffs: 15 EV, 16 EV of a bluff, 17 MDF, 18 bluff-to-value ratio (shows both the dollar and the b forms).
   - **Code layout:** `UNITS` keeps its original indexes (0 outs, 1 pot odds, 2 implied, 3 EV) and the new module is index 4; `ORD=[4,0,1,2,3]` / `modNum()` give the displayed module number. `L` (lessons) is in display order, so the 3 preflop lessons are `L[0..2]`. `NB` (basics count) and `NL` (total) are computed, so don't hard-code lesson numbers in code.
   - Opening ranges live in `OPEN` (Early: 66+, ATs+ KJs+ QJs, AQo+; Middle: 22+, A8s+ KTs+ QTs+ JTs T9s, AJo+ KQo; Late: 22+, A2s+ K9s+ Q9s+ J9s+ T9s 98s 87s 76s 65s, ATo+ KJo+ QJo). The lesson table and the trainer both read it; change it in one place.
   - Lesson list: a sidebar on desktop (≥960px) grouped by track; on phones a "Lesson N of 18 ▾" button that opens the same list in a sheet. Advanced lessons show an "ADVANCED · OPTIONAL" sticker and a dashed note at the top. Lesson 12's next button reads "Advanced lessons →".
   - Each lesson has a body, an "Example" ticket and a multiple-choice quick check. Lesson topics loosely follow the book *Essential Poker Math* but the wording is original; never copy the book's text.
3. **Trainer** (`#train`): endless randomized multiple-choice questions. Topic chips grouped as Basics (Preflop, Outs & equity, Pot odds) and Advanced · optional (Implied odds, EV & bluffs); **Advanced topics are off by default**, Preflop is on. Score is one slim row above the question. 14 question types; Preflop's are raise-or-fold by seat (from `OPEN`; out-of-range hands come from the late range plus a near-miss list), combo counting and blockers (counted by enumerating the deck), and set mining (7.5× break-even amount, or call/fold by effective stack: ≥25× call, ≤10× fold, nothing in between). Preflop is `CATS[4]` (appended so saved `po.set.on` arrays keep their meaning). Wrong answers built from a known mistake show "What probably happened:" plus the worked solution; off by rounding shows orange "So close". A topic-matched "Live table tip" changes every question.
4. **Call or Fold** (`#play`): deals real hands (hero cards, flop or turn, pot, villain bet, a stated villain read). Guided steps (outs → equity → break-even % → implied odds if any → decision) or Decision only. Mode and spot chips (Turn, Flop all-in, Flop facing a bet; plus Advanced: Implied odds hands) live in a collapsed **Table settings** panel whose summary line shows the current choices. **Implied odds hands are off by default.** Breakdown shows clean/tainted/dead out cards with reasons, the math, the verdict, and an EV-dollar score. The remaining card(s) are "run out" afterward with a reminder that results don't change whether the decision was right. Animated deal, bet slam, muck on fold, pot bump on call, stamp verdict, EV count-up.
5. **Hand Review** (`#review`, v6, orange): a basic heads-up calculator for grading a hand the owner played. Tap a slot, then a rank and a suit (rank grid + suit row; used cards are disabled). Enter hero's 2 cards, the flop, and optionally the turn (flop and turn only, by choice). Villain is either **What I put him on** (default; quick picks built from the board: top pair, overpair, two pair of the top two, a set of each unpaired board rank hero doesn't hold, a made flush, a straight; each pick is kept only if it really makes that hand; pairs kicker-free, same placeholder model as Call or Fold) or **Exact cards** (for showdowns, with a reminder to judge on what was known). Then pot before his bet, his bet, on the flop "More betting to come" vs "He's all-in", and I called / I folded. Output: verdict stamp (Good call / Good fold / Should've folded / Should've called, or orange **Close spot** within 2.5% equity), EV in dollars, and the same breakdown as Call or Fold (outs groups, outs, equity, break-even, decision), reusing `analyze`, `outsGroups`, `outsLine`, `eqLine`, `beLine`. When hero is behind, equity uses the app's outs model (46/47 denominators, flop all-in formula); with exact cards tainted outs count fully. When hero is ahead or tied, it enumerates the real runouts (ties split) and lists villain's outs. Pot-odds only: a fold verdict on a non-all-in draw adds a pointer to the implied odds lesson. Code lives in the `/* ---------- hand review ---------- */` block (`RV`, `drawReview`, `rReads`, `rReview`, `rEnum`).

Plus a **Terms** glossary (tappable dotted-underlined words open a pop-up card; a Terms button lists all).

## Where it lives
- **GitHub repo (source of truth):** `frose6288/poker-math`, branch `main`. Files: `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `icon-maskable-192.png`, `icon-maskable-512.png`, `CLAUDE.md`.
- **Live app (GitHub Pages):** https://frose6288.github.io/poker-math/. Installed on the owner's Android phone as a PWA ("Poker Math"); works offline.
- **claude.ai artifacts (neither updates automatically; the GitHub version is the live one):**
  - **Public link shared with friends:** https://claude.ai/code/artifact/4fb42198-29c3-4ee6-9367-2c83fc022ee3 (also https://claude.ai/artifact/Aqqyb9exoMHo6q44vRSjhc). Since 2026-12-18 it's a "We've moved" page with an Open Poker Math button to GitHub Pages and install steps. Leave it alone unless asked; the old app is in its version history.
  - **Private older copy:** https://claude.ai/artifact/KUrc1d12K4dEvtHmtLpuf9 (slug 95a825a1-7111-468b-b971-431f8b655c5c), no PWA hooks.

## How to update
1. Connect the repo (add_repo `frose6288/poker-math` with push access) and shallow-clone it. The Claude GitHub App is installed on this repo, so pushes work.
2. Edit `index.html` (everything is in that one file).
3. **Bump `VERSION` in `sw.js`** (pml-v2 → pml-v3 …) on every release so installed copies refresh their offline cache.
4. Test in a headless browser: click through all 15 lessons, fuzz the trainer (thousands of questions: no NaN/undefined, no duplicate options), fuzz Call or Fold (hundreds of deals through every step), check phone (390px) and desktop (1280px) widths, and confirm no console errors.
5. Commit and push to `main`. Pages republishes in about a minute; installed apps update the next time they open online.

## Owner preferences
- Math always in **stacked fractions** (the `F(top, bottom)` helper / `.fr` class). Never sideways fractions like 1/x.
- Step-by-step instructions to the owner: **one step at a time**, then wait.
- The owner plays a lot of live poker: use real table language.

## Design style (keep it)
Playful neo-brutalism with Memphis accents. Thick near-black outlines (2–4px), hard offset shadows with no blur (hover lifts, press sinks into the shadow), flat saturated colors on cream: yellow #ffd23f, pink #ff4f9a, cobalt #3b6cff, mint #3ddc97, orange #ff8a2b, ink #151515, cream #fdf3e1. Each module/topic owns an accent. Fonts: Archivo Black (display), Work Sans (body), Space Mono (labels, numbers). Slight sticker rotations, highlighter stripes behind key words, ticket-shaped callouts, chunky buttons. Feedback: green correct, pink wrong, orange close, confetti for wins. Dark mode: light outlines on charcoal #1c1c1f, accents stay bright. No gradients, soft shadows, glassmorphism or hairline borders. Respect prefers-reduced-motion.

## Deliberate decisions (don't undo without asking)
**Wording**
- Drawing odds are said misses first: "4 to 1" / "4 : 1". Never "4 to 1 against".
- "Modules", not "units". Tab labels are Learn / Drill / Play; the tools keep their names Tutorial / Trainer / Call or Fold.
- The trainer is **multiple choice only**. A typed-answer mode was tried and removed at the owner's request.
- Ratios use non-breaking spaces so "3 : 1" never wraps.

**Math rules**
- Unseen cards: 47 on the flop, 46 on the turn (cards in other hands count as unseen).
- Rule of 4 applies only when both cards come for one price (all-in). Facing a normal flop bet, use × 2 (and 47 for the exact figure). Over 8 outs: outs × 4 − (outs − 8).
- Break-even % = call ÷ (pot + bet + call); your own call is in the denominator. Pot odds = (pot + bet) : call; it's the same price as a ratio.
- Bet-size form: b = bet ÷ pot, break-even = b ÷ (1 + 2b). Cheat sheet: ¼ pot 17%, ⅓ 20%, ½ 25%, ⅔ 29%, ¾ 30%, pot 33%, 1½ 38%, 2× 40%.
- Bluff break-even fold % = bet ÷ (pot + bet). MDF = pot ÷ (pot + bet). Bluff share = bet ÷ (pot + 2 × bet).
- Implied odds: final pot needed = call ÷ equity (as a decimal), minus the pot after calling. The expected payoff is a stated estimate: **½ of villain's stack for a calling station, 15% for a tight player**, and the table read says so up front.
- EV of a call = win% × (pot incl. villain's bet) − lose% × call. Call-or-fold EV scoring credits |EV| for the right decision and debits it for the wrong one (decision, not result).

**Call or Fold out counting**
- Every hand states villain's hand ("Assume villain has …"). Outs are the cards that **beat that hand**, judged by a real 7-card evaluator. Ties and kicker-only wins don't count. Top-pair villain is modeled kicker-free.
- **Tainted (½ each):** outs that only make one pair (e.g. pairing an overcard), and a straight out that is itself the third-or-later card of its suit on the board (only when villain's read isn't a flush/straight). A board that's already three-suited does NOT taint non-suited straight cards (that was a bug, fixed).
- **Dead (0):** cards that improve the hero *using the hero's cards* (pair a hole card, complete the hero's flush/straight, or fill a set/two pair) but still lose. Board-pairing cards that don't use the hero's cards are not listed at all (that was a bug, fixed).
- Villain reads: top pair (most), two pair (top two), a set, a made flush (only with 3+ of a suit on board), a straight (only on connected boards where at least 3 two-card rank combos make one). Hand families: draws ~50%, pairs ~30%, sets ~10%, two pair ~10%. About 45% of hands are correct calls. Spots too close to call (within 2.5% equity, or implied-odds within ~20%) are re-dealt, and the rule-of-thumb decision must match the exact one.
- Live-pool exploit notes assume low-stakes players under-bluff big bets and over-call.

**Storage**
- localStorage keys: `po.tut` (lesson index + done list), `po.stats` (trainer score), `po.set` (trainer topics), `po.game` (game settings), `po.gstats` (game score), `po.rev` (v6: the Hand Review's current inputs). Keep these keys and shapes so saved progress keeps loading.
- `po.tut.v5`: the v5 update inserted 3 lessons at the front, so saved lesson index and done list were shifted by +3 once. New saves carry `v5:1`. Don't remove it. `po.set.v5` turned the new Preflop topic on once.
- `po.set.v4` and `po.game.v4` are one-time flags: the v4 update switched Advanced trainer topics and implied-odds hands **off once** on devices that had them on (owner's choice), then respects whatever the user picks. Don't remove the flags or the switch-off will run again.

## Ideas discussed but not done
- Google Play release via PWABuilder (Trusted Web Activity). Needs a Play developer account and, for new personal accounts, a closed test with 12 testers opted in for 14 days. Owner said "no need" for now.
- A review prompt for a stronger model to audit the whole file was written; the owner may bring findings back to verify.
