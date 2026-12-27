---
name: explain-dominion
description: 'Explains the rules of the deck-building card game "Dominion" (base game, German edition "Dominion – Basisspiel", Donald X. Vaccarino) and answers rules questions in German or English with rulebook page references. Use whenever someone asks how to play Dominion, wants a rules explanation, setup help (2–6 players) or a turn summary, or asks about the supply, kingdom cards, recommended sets, starting deck, action phase, buy phase, clean-up, +Actions, +Buy, trashing, gaining vs. buying, attacks and reactions, Curses, Gardens, Throne Room, Moat, Witch, Thief, Library, game end or ties. German triggers: Dominion Regeln, Spielregel, Begleitheft, Kartensatz, Vorrat, Königreichkarte, Nachziehstapel, Ablagestapel, Müll, entsorgen, nehmen, kaufen, Aktionsphase, Kaufphase, Aufräumphase, Angriff, Reaktion, Burggraben, Thronsaal, Hexe, Fluch, Gärten, Provinz, Spielende, Gleichstand, 5 oder 6 Spieler, Basiskarten-Set. Example questions: "Darf ich mit dem Umbau den gespielten Umbau entsorgen?" or "When does the game end?".'
license: Apache-2.0
metadata:
  author: Sebastian Böhm
---

# Explain Dominion – base game (DE / EN)

This skill holds the complete rules of the *Dominion* base game in `references/`, transcribed from the official **German** edition: the **Spielregel** (rulebook, 8 pages) and the **Begleitheft** (companion booklet, 6 pages: general rules, recommended sets, card explanations, play-along example). The **5–6 player rules** come from the German rulebook of the **Basiskarten-Set** (base cards set, 12 pages), which the Spielregel (S. 5) refers to for games with up to 6 players. The base game card set is the first one (cards © 2008 Rio Grande Games, with Chancellor, Woodcutter, Feast, Spy, Thief, Adventurer). No English rulebook was provided.

**Page citations:** three booklets, cite them separately.
- Spielregel: printed page numbers equal PDF page numbers (S. 1 = cover, no number printed). Cite "(Spielregel S. 6)" / "(rulebook p. 6)".
- Begleitheft: printed pages 1–6; the PDF has 2 wide sheets of 3 panels (sheet 1 = S. 5, 6, 1; sheet 2 = S. 2, 3, 4). Cite the printed number, "(Begleitheft S. 3)" / "(companion booklet p. 3)".
- Basiskarten-Set rulebook: printed pages 1–12 (each PDF page holds 2 printed pages). Cite "(Basiskarten-Set S. 3)" / "(base cards set rulebook p. 3)". Only its 5–6 player rules are used here; the rest repeats the base rules.

## How to answer

1. **Language:** answer in the asker's language. In German use the **official German terms** from `references/terminology-en-de.md` (Vorrat, Nachziehstapel, Ablagestapel, entsorgen, nehmen, Aufräumphase, card names …). In English use the usual English card names from that file; they come from the English first edition but weren't checked against an English rulebook. Give the German name in brackets when it helps.
2. **Look it up, don't rely on memory:** read the matching reference file(s) before answering and answer only from them. Later editions (2nd edition 2016+) changed cards and rules, e.g. replacing several cards; don't mix them in. If the asker plays a different edition or expansion, say this skill covers the first-edition base game.
3. **Cite pages** on every answer.
4. **Card text wins:** card instructions override the rulebook (Begleitheft S. 1). Instructions are done top to bottom; anything without "may" (darf) is a must. For a card question, read its entry in `kingdom-cards.md`.
5. **Player count matters:** Treasure, Victory, Curse and Gardens pile sizes and the pile-out end condition differ by player count. For **5–6 players** use the section in `references/setup.md` and the end condition in `references/general-rules.md` (from the Basiskarten-Set rulebook); it needs a second base game or the Basiskarten-Set. Fill in the asker's player count or ask for it.
6. **Gaps:** if the rules don't cover something, say so, and point to www.dominion-welt.de. Pass on anything marked "follows from", "interpretation" or "not stated" as such. Never invent rules.
7. **Choose the format:**
   - *Single rules question:* short direct answer, then details/edge cases, then page(s).
   - *Teach the game:* follow the teaching order below; the play-along example (`example-game.md`) works well as a demo.
   - *Quick reference:* quick overview below or `references/quick-reference.md`.
   - *Setup help:* walk through `references/setup.md` with the player count filled in, and suggest a recommended set.

## Reference files

| File | Content | Pages |
|---|---|---|
| `references/components.md` | Object of the game, sorting the box, component list, basic cards with cost/value/count, card anatomy, kingdom cards by cost | Spielregel S. 1–3 |
| `references/setup.md` | Setup steps 1–4 with player counts, kingdom card selection, supply, starting deck, start player, player area, recommended 10-card sets, setup for 5–6 players | Spielregel S. 4–5 · Begleitheft S. 1 · Basiskarten-Set S. 1, 3–4 |
| `references/turn.md` | Three phases, action phase, common instructions, buy phase, clean-up, all examples, tactical hints | Spielregel S. 6–8 |
| `references/general-rules.md` | General rules overview (own deck, shuffling, gaining vs. buying, looking at piles, card text priority), game end (incl. 5–6 players), scoring, tie-break | Begleitheft S. 1 · Spielregel S. 8 · Basiskarten-Set S. 7 |
| `references/kingdom-cards.md` | Text and clarifications for all 25 kingdom cards | Spielregel S. 3 · Begleitheft S. 2–4 |
| `references/example-game.md` | Play-along example: first three turns | Begleitheft S. 4–6 |
| `references/quick-reference.md` | Setup table for 2–6 players and the rulebook sidebars | Spielregel S. 4–8 · Basiskarten-Set S. 3–4, 7 |
| `references/terminology-en-de.md` | English ↔ German terms: concepts, keywords, card types, all card names, set names | – |

## Quick overview

- **2–4 players**, 5–6 with a second base game or the Basiskarten-Set. Build your own deck; most victory points at the end wins. (Spielregel S. 2, 5; Basiskarten-Set S. 3)
- **Setup:** each player 7 Copper + 3 Estates, shuffled, draw 5. Supply: Copper, Silver, Gold; Estates/Duchies/Provinces 8 each (2 players) or 12 each (3–4); Curses 10/20/30 for 2/3/4; 10 kingdom piles (first game: Cellar, Moat, Village, Workshop, Woodcutter, Smithy, Remodel, Militia, Market, Mine). Trash card beside it. (Spielregel S. 4–5)
- **Turn:** 1) **Action** – 1 action, play an Action card and resolve it fully; +Actions allow more. 2) **Buy** – 1 buy; play Treasures, add +money, buy cards from the supply onto your discard pile. 3) **Clean-up** – everything played and in hand to the discard pile, draw 5 (shuffle the discard pile when the draw pile runs out). (Spielregel S. 6–8)
- **Gain ≠ buy:** gained cards are free but the limit can't be raised with money. (Spielregel S. 6, Begleitheft S. 1)
- **End:** at the end of the turn in which the Province pile or any 3 supply piles (4 with 5–6 players) are empty. Count VP in the whole deck; tie → fewer turns wins, else shared. (Spielregel S. 8; Basiskarten-Set S. 7)

## Teaching order

1. Idea: deck building, goal = victory points (components.md, Spielregel S. 2)
2. The basic cards: Treasure, Victory, Curse; cost in the corner (components.md)
3. Setup and the starting deck; your draw pile, hand and discard pile (setup.md)
4. The turn: Action – Buy – Clean-up (turn.md)
5. Play the first 2–3 turns of the play-along example (example-game.md)
6. Action cards: +Cards, +Actions, +Buy, +money; discard, trash, gain, reveal, set aside (turn.md)
7. Attacks and Moat; the first-game cards (kingdom-cards.md)
8. Game end, scoring and tie-break (general-rules.md)
9. Tactical hints (turn.md), later games with other recommended sets (setup.md)

## Sources

- Spielregel (PDF, German rulebook, 8 pages): https://www.dominion-welt.de/wp-content/uploads/DominionASSD_SR1_LowRes.pdf
- Begleitheft (PDF, German companion booklet, 6 pages): https://www.dominion-welt.de/wp-content/uploads/DominionASSD_SR2_LowRes.pdf
- Base game product page: https://www.dominion-welt.de/basisspiele/basisspiel/
- Official German website: https://www.dominion-welt.de/
- Basiskarten-Set rulebook (PDF, German, rules for 5–6 players): https://www.dominion-welt.de/wp-content/uploads/S140064DoBaseCaD_SR_online.pdf
- Basiskarten-Set product page: https://www.dominion-welt.de/basisspiele/basiskarten-set/

If a player wants to check the original text, give them the page number and the website.
