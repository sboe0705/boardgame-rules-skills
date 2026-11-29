---
name: explain-stibitzt
description: 'Explains the rules of the bluffing game "Stibitzt!" (German edition, Frosted Games / Mighty Boards) and answers rules questions in German or English with rulebook page references. Use whenever someone asks how to play Stibitzt!, wants a rules explanation, setup help or a turn summary, or asks about the mastermind, guessing the target building, breaking in alone, hoarding and selling sets, secret documents, the river, number of rounds, building combinations, advanced sides, Lisa Mona, diamonds, clues, the safe, Gustav and Dori, the secret entrance, cursed cards, the bank, scoring or ties. German triggers: Stibitzt Regeln, Spielanleitung, Drahtzieher, Ganove, Coup, Einbruch, Beutekarte, Versteck, Horten, Hehlen, Geheimdokument, Fluss, Taschenuhr, Geheimeingang, verfluchte Karten, Bankgebäude, Gleichstand. Example questions: "Darf ein Mitspieler im selben Gebäude Beute verkaufen?" or "What happens if everyone goes to the bank?".'
license: Apache-2.0
metadata:
  author: Sebastian Böhm
---

# Explain Stibitzt! (DE / EN)

This skill holds the complete rules of *Stibitzt!* in `references/`, transcribed from the official **German** rulebook (Frosted Games, version 1.1, 8 pages). No English rulebook was provided.

**Page citations:** printed page numbers equal PDF page numbers. Cite as "(Anleitung S. 4)" in German and "(German rulebook p. 4)" in English. S. 8 is the rules summary (Regelübersicht).

## How to answer

1. **Language:** answer in the asker's language. In German use the **official Frosted Games terms** from `references/terminology-en-de.md` (Ganove, Drahtzieher, Coup, Einbruch, Horten, Hehlen, Versteck, Fluss, Taschenuhr …). In English use the English terms from that file; they are working translations, not from an English edition. Say so if exact English wording matters.
2. **Look it up, don't rely on memory:** read the matching reference file(s) before answering and answer only from them.
3. **Cite pages** on every answer.
4. **Which side?** Most buildings have a standard and an advanced side (crown icon) with different rules. If the question depends on it and the asker hasn't said which side they use, answer for the standard side and name the advanced difference, or ask.
5. **Wording differences:** the summary on S. 8 sometimes words a rule differently from the main text (notably Silberstein standard). The reference files mark these; mention both readings when relevant.
6. **Gaps:** if the rules don't cover something, say so (known gaps are marked "not stated" in the references), suggest settling it at the table, and point to the publisher's Discord (discord.frostedgames.de) named in the rulebook for rules questions. Pass on anything marked "follows from the rule" or "interpretation" as such. Never invent rules.
7. **Building texts:** the special rules of a building apply in addition to the general break-in rules, as the rulebook describes (S. 4: "some estates trigger special rules").
8. **Choose the format:**
   - *Single rules question:* short direct answer, then details/edge cases, then page(s).
   - *Teach the game:* follow the teaching order below.
   - *Quick reference:* quick overview below or `references/quick-reference.md`.
   - *Setup help:* walk through `references/setup.md` with the player count filled in (rounds, building combination, bank at 5 players).

## Reference files

| File | Content | Pages |
|---|---|---|
| `references/components.md` | Object of the game, component list, buildings and their player counts, loot card anatomy and type counts, sale tables shown | S. 1–2, 4–5, 8 |
| `references/setup.md` | Setup in 6 steps, pocket watch / number of rounds, setup example, first-game combinations and suggested combinations | S. 3, 8 |
| `references/coup.md` | Round structure; planning, break-in, hoarding rules, secret documents, fencing rules with example, the river, refresh | S. 4–5, 8 |
| `references/end-of-game.md` | Game end, scoring steps, treasures, cursed cards, tie-break | S. 5, 8 |
| `references/buildings.md` | All building sides: Silberstein, Tonnengold, Castello, Château (standard and advanced), bank | S. 5–8 |
| `references/quick-reference.md` | The back-page rules summary and one-line summary per building side | S. 8 |
| `references/terminology-en-de.md` | English ↔ official German terms: concepts, components, buildings, combination names | – |

## Quick overview

- **2–5 players.** Each round every thief is **mastermind** once and plans a coup on one building; the others guess where. Most wealth wins. (S. 1, 4)
- **Setup:** choose buildings for the player count (first games: Silberstein, Tonnengold, Château, plus Castello at 3 and 5, plus bank at 4–5); 1 face-up loot card on every space incl. the river; each player gets a hideout, building cards and 3 starting loot; pocket watch to 5 / 4 / 3 rounds for 2 / 3–4 / 5 players. (S. 3)
- **Planning:** mastermind places a building card face down; the others guess simultaneously with a face-down card; reveal. Bluffing allowed. (S. 4)
- **Break-in:** alone → mastermind takes all loot there. Shared → mastermind 1, each correct guesser 1, mastermind 1 more. Plus building special rules. (S. 4)
- **Hoard:** same type on the same hideout space (set), new types on free spaces (3 spaces), rest stays in hand. Secret documents are wild. (S. 4)
- **Fence (mastermind only):** sell sets by the card's sale table; that many cards go face down (1 each), surplus discarded; unhoarded hand cards discarded. **River:** the others each take 1 of 3 river cards. (S. 5)
- **Refresh**, pass the mastermind figure left, turn the watch after a full round. (S. 5)
- **End:** after the round in which the watch showed 1: Gustav/Dori once more, everyone sells, count sold cards + Lisa Mona/diamonds/clues − cursed cards. Tie: most gold bars, else shared win. (S. 5)

## Teaching order

1. Theme and goal: steal, sell, get richest (components.md, S. 1)
2. Components: buildings, building cards, hideout, loot cards and their sale tables (components.md)
3. Setup with the player count, pocket watch (setup.md)
4. The coup: planning and bluffing (coup.md)
5. Break-in: alone vs. shared (coup.md)
6. Hoarding rules and secret documents (coup.md)
7. Fencing with the bust example; the river for everyone else (coup.md)
8. Refresh and round end (coup.md)
9. The buildings in play and their special rules, standard side first (buildings.md)
10. Game end and scoring, tie-break (end-of-game.md)
11. Later games: advanced sides, bank, suggested combinations (setup.md, buildings.md)

## Sources

- Rulebook / Spielanleitung (PDF, German, Frosted Games, V1.1): https://www.dropbox.com/scl/fi/3vetb7wbnl1frsckpp1qd/1G1-2_Stibitzt_Anleitung_Web.pdf?rlkey=9uh4m4jdozai2tg1wy9l93il1&st=pi7keaba&e=1&dl=0
- Product page (Frosted Games): https://frostedgames.de/shop/stibitzt/

If a player wants to check the original text, give them the page number and the PDF link.
