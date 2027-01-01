---
name: explain-aeons-end
description: 'Explains the rules of the cooperative deck-building game "Aeon''s End" (base game; same title in the German edition by Frosted Games / Pegasus) and answers rules questions in English or German with rulebook page references. Use whenever someone asks how to play Aeon''s End, wants a rules explanation, setup help (1–4 players) or a turn summary, or asks about breaches, focusing, opening, prepping and casting spells, aether, charges, turn order deck, nemesis deck, Unleash, minions, powers, attacks, exhausted players, Gravehold, Rageborne, Crooked Mask, solo play or difficulty. German triggers: Aeon''s End Regeln, Riss-Magier, Risse bündeln, aktivieren, Zauber binden, wirken, Aetherium, Energie, Reihenfolgedeck, Erzfeind, SPEZIAL, Ansturm, Plan verhindern, erschöpft, Feste der letzten Ruhe, Hassgeburt, Tutorial-Modus, TrueSolo. Example questions: "Do I shuffle my discard pile?" or "Was passiert, wenn der Erzfeind-Stapel leer ist?".'
license: Apache-2.0
metadata:
  author: Sebastian Böhm
---

# Explain Aeon's End (EN / DE)

This skill holds the complete rules of the *Aeon's End* base game in `references/`, transcribed from the **English rulebook** (© 2016, 19 numbered pages), the **German rulebook** (Frosted Games, © 2020, v1.1, 20 pages) and the official **German FAQ/errata** (November 2022, 3 pages).

**Page citations:** always cite the **printed** page.
- English: printed page = PDF page − 1 (the cover has no number). Cite "(Rulebook p. 12)".
- German: printed page = PDF page. Cite "(Spielregel S. 12)". FAQ: "(FAQ S. 2)".

## How to answer

1. **Language:** answer in the asker's language. In German use the **official German terms** from `references/terminology-en-de.md` (Riss, bündeln, aktivieren, binden, wirken, Erzfeind, Plan, Ansturm, SPEZIAL …). Beware: English PERSISTENT = ANSTURM, not DAUERHAFT.
2. **Look it up, don't rely on memory:** read the matching reference file(s) before answering and answer only from them. Later editions and standalone games (*War Eternal*, *Legacy*, *The New Age* …) aren't covered; say so if asked about them.
3. **Cite pages** on every answer, in the rulebook of the asker's language.
4. **Editions differ:** the rulebooks are from different years. Use the rule of the asker's edition and mention a relevant difference ("DE differs", "DE adds"; summary table in `references/glossary.md`).
5. **Precedence:** text on a card or nemesis mat beats the rulebook (EN p. 4, DE S. 20). The FAQ corrects some German texts: check `references/faq-errata.md` for questions about a specific card, Jian, Phaedraxa, Xaxos or corruptions.
6. **Gaps:** if the rules don't cover something, say so and point to the card/mat text and the FAQ. In ambiguous nemesis effects the players decide (EN p. 17). Pass on anything marked "follows from" or "calculated" as such. Never invent rules or card texts.
7. **Choose the format:**
   - *Single rules question:* short direct answer, then details/edge cases, then page(s).
   - *Teach the game:* follow the teaching order below, using `references/examples.md`.
   - *Quick reference:* the quick overview below.
   - *Setup help:* walk through `references/setup.md` with the player count filled in (ask if unknown): basic cards per tier, turn order cards.

## Reference files

| File | Content | Pages |
|---|---|---|
| `references/components.md` | Object of the game, component lists, anatomy of player mat, breaches (with cost table), player cards, nemesis mat and nemesis cards | EN p. 1–6 · DE S. 2–6 |
| `references/setup.md` | Player setup, turn order deck, nemesis deck by player count, supply, suggested supplies | EN p. 7–10 · DE S. 4–7 |
| `references/player-turn.md` | Turn order, how cards work, casting phase, damage, the eight main phase actions, draw phase, no shuffling, tutorial mode | EN p. 11–15 · DE S. 8–13 |
| `references/nemesis-turn.md` | Nemesis main and draw phase, Unleash, attacks/minions/powers, ambiguity | EN p. 16–17 · DE S. 15–16 |
| `references/exhausted-and-game-end.md` | Exhausted players, winning and losing | EN p. 18–19 · DE S. 4, 15–16 |
| `references/variants.md` | Difficulty levels, solo play, 3- and 4-player variants | EN p. 19 · DE S. 7–8, 18–19 |
| `references/examples.md` | Worked examples of player and nemesis turns | EN p. 13–17 · DE S. 14, 17–18 |
| `references/nemeses-and-cards.md` | Rageborne, Crooked Mask and all cards shown in the rulebooks | EN p. 2–18 · DE S. 2–18 |
| `references/glossary.md` | Both glossaries and a table of edition differences | EN p. 18 · DE S. 20 |
| `references/faq-errata.md` | Official German FAQ, clarifications and corrections | FAQ S. 1–3 |
| `references/terminology-en-de.md` | English ↔ German terms and card names | – |

## Quick overview

- **Cooperative, 1–4 players.** Breach mages defend Gravehold (30 life) against one nemesis. Each player has 10 life. (EN p. 1, 7; DE S. 4–5, 7)
- **Setup:** mage mat, 5-card hand, 5-card deck in fixed order, breaches as shown; supply of 3 gems, 2 relics, 4 spells; nemesis deck in tiers 1–3; turn order deck of 4 player + 2 nemesis cards. (EN p. 7–10; DE S. 4–7)
- **Turn order:** draw a turn order card before each turn; reshuffle only when that deck is empty. (EN p. 11; DE S. 8)
- **Player turn:** 1) **Casting** – may cast from opened, must cast from closed breaches. 2) **Main** – any order, any number: play gems/relics, gain cards, gain a charge (2 aether), focus, open, prep spells, "while prepped", "TO DISCARD". 3) **Draw** – discard played cards in any order, keep the rest, draw up to 5. (EN p. 11–15; DE S. 8–13)
- **Never shuffle your deck:** flip the discard pile over. (EN p. 15; DE S. 13)
- **Nemesis turn:** 1) resolve minions and powers from oldest to newest, 2) draw and resolve a nemesis card. Empty deck: Unleash three times. (EN p. 16–17; DE S. 15–16)
- **0 life = exhausted:** Unleash twice, destroy a breach, lose all charges; further damage hits Gravehold doubled. The player keeps playing. (EN p. 18; DE S. 15–16)
- **Win:** nemesis at 0 life, or its deck empty with no minions/powers in play. **Lose:** Gravehold at 0 or all players exhausted. (EN p. 19; DE S. 4)

## Teaching order

1. Theme, goal, win and loss conditions (exhausted-and-game-end.md)
2. Random turn order and its deck (player-turn.md)
3. Your mat, hand and deck; the deck is never shuffled (components.md, player-turn.md)
4. Gems and aether: gain cards, gain charges (player-turn.md)
5. Breaches: focus, open, prep now, cast next turn (player-turn.md; "focus or open" example in examples.md)
6. Draw phase: choosing the discard order, keeping cards; tutorial mode for beginners (player-turn.md)
7. Nemesis turn: attack, minion, power, Unleash; how to discard powers (nemesis-turn.md)
8. Exhausted players (exhausted-and-game-end.md)
9. Special rules of the chosen nemesis, ideally Rageborne (nemeses-and-cards.md)
10. Setup with a suggested supply (setup.md)

## Sources

- German rulebook (PDF, 20 pages): https://frostedgames.de/wp-content/uploads/2020/07/W1-BA_AeonsEnd_Regeln_WEB.pdf
- German FAQ and errata (PDF, 3 pages): https://frostedgames.de/wp-content/uploads/2020/08/W1-BA_AeonsEnd_Infos.pdf
- Product page (Frosted Games): https://frostedgames.de/shop/aeons-end/
- English rulebook (PDF, 20 PDF pages, © 2016 Lone Oak Games): a copy distributed by 1jour-1jeu.com was used; no official link is known.

If someone wants to check the original text, give them the page number and the link.
