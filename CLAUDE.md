# Poker math lab: project brief

Read this before changing anything. It records what the app is, where it lives, how to update it, and the deliberate decisions behind it, so they don't get "fixed" by accident.

## What it is
A single-file HTML study app for a live, low-stakes 9-max cash-game player ($1/$2–$1/$3) learning poker math. Built in a Claude chat in December 2026. Four views, hash-routed:

1. **Home** (`#home`, default): purpose, "the decision in 3 questions", a card per tool with how-to and progress, a suggested 4-step path, and a note that hand rankings are assumed.
2. **Tutorial** (`#learn`): 15 lessons in 4 **modules** (never "units"):
   - Module 1, Outs & drawing odds: 1 what counts as an out, 2 draws to know cold (tappable draw table with definitions and examples), 3 rule of 2 and 4 (flop-first), 4 tainted and dead outs, 5 odds vs. percentages.
   - Module 2, Pot odds: 6 pot odds as a ratio, 7 break-even % (definition, "play the spot 4 times" picture, the classic mistake, "same price, two ways"), 8 call or fold (links to the game), 9 bet-size cheat sheet (defines b = bet ÷ pot and derives b ÷ (1 + 2b)).
   - Module 3, Implied odds: 10 implied odds, 11 reverse implied odds.
   - Module 4, EV, MDF & bluffs: 12 EV, 13 EV of a bluff, 14 MDF, 15 bluff-to-value ratio (shows both the dollar and the b forms).
   - Each lesson has a body, an "Example" ticket and a multiple-choice quick check. Lesson topics loosely follow the book *Essential Poker Math* but the wording is original; never copy the book's text.
3. **Trainer** (`#train`): endless randomized multiple-choice questions. Topic chips: Outs & equity, Pot odds, Implied odds, EV & bluffs. 11 question types. Wrong answers built from a known mistake show "What probably happened:" plus the worked solution; off by rounding shows orange "So close". A topic-matched "Live table tip" changes every question.
4. **Call or Fold** (`#play`): deals real hands (hero cards, flop or turn, pot, villain bet, a stated villain read). Guided steps (outs → equity → break-even % → implied odds if any → decision) or Decision only. Spot chips: Turn, Flop all-in, Flop facing a bet, Implied odds hands. Breakdown shows clean/tainted/dead out cards with reasons, the math, the verdict, and an EV-dollar score. The remaining card(s) are "run out" afterward with a reminder that results don't change whether the decision was right. Animated deal, bet slam, muck on fold, pot bump on call, stamp verdict, EV count-up.

Plus a **Terms** glossary (tappable dotted-underlined words open a pop-up card; a Terms button lists all).

## Where it lives
- **GitHub repo (source of truth):** `frose6288/poker-math`, branch `main`. Files: `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `icon-maskable-192.png`, `icon-maskable-512.png`, `CLAUDE.md`.
- **Live app (GitHub Pages):** https://frose6288.github.io/poker-math/. Installed on the owner's Android phone as a PWA ("Poker Math"); works offline.
- **claude.ai artifact:** "Poker math lab", https://claude.ai/artifact/KUrc1d12K4dEvtHmtLpuf9 (slug 95a825a1-7111-468b-b971-431f8b655c5c). It's an older copy without the PWA hooks. It is not updated automatically; the GitHub version is the live one.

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
- "Modules", not "units".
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
- localStorage keys: `po.tut` (lesson index + done list), `po.stats` (trainer score), `po.set` (trainer topics), `po.game` (game settings), `po.gstats` (game score). Keep these keys and shapes so saved progress keeps loading.

## Ideas discussed but not done
- Google Play release via PWABuilder (Trusted Web Activity). Needs a Play developer account and, for new personal accounts, a closed test with 12 testers opted in for 14 days. Owner said "no need" for now.
- A review prompt for a stronger model to audit the whole file was written; the owner may bring findings back to verify.
