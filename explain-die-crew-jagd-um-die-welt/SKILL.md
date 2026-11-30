---
name: explain-die-crew-jagd-um-die-welt
description: 'Explains the rules of the cooperative trick-taking game "Die Crew – Jagd um die Welt" (KOSMOS, Thomas Sing; English product name "The Crew – Hunt Around the World") and answers rules questions in German or English with rulebook page references. Use whenever someone asks how to play it, wants a rules explanation, setup help or a round summary, or asks about following suit, helis as trump, the guide, communication, mission types, discarding missions, crew and time marker, delays, stage spaces, special stages, scoring or the 2-player game with Ghost. German triggers: Die Crew Jagd um die Welt Regeln, Spielanleitung, Stich, Bedienzwang, Heli, Trumpf, Guide, Kommunikationsplättchen, Auftrag, Sonderauftrag, Zufallsauftrag, Einzelauftrag, Aufträge ablegen, Crewmarker, Zeitmarker, Etappe, Etappenfeld, Unterbrechung, besondere Etappe, Wertung, Ghost, Scout. Example questions: "Was passiert auf dem Eisloch, wenn wir den Auftrag schaffen?" or "How is a stage scored if the time marker arrives first?".'
license: Apache-2.0
metadata:
  author: Sebastian Böhm
---

# Explain Die Crew – Jagd um die Welt (DE / EN)

This skill holds the complete rules of *Die Crew – Jagd um die Welt* in `references/`, transcribed from the official **German** rulebook (KOSMOS, © 2026, 24 pages). No English rulebook was provided; KOSMOS's English product page calls the game "The Crew – Hunt Around the World".

**Page citations:** printed page numbers equal PDF page numbers (S. 1 = cover). Cite as "(Anleitung S. 8)" in German and "(German rulebook p. 8)" in English. S. 24 is the quick reference (Schnellübersicht), S. 22–23 the stage-space overview.

## How to answer

1. **Language:** answer in the asker's language. In German use the **official KOSMOS terms** from `references/terminology-en-de.md` (Stich, Bedienzwang, Heli, Guide, Kommunikationsplättchen, Sonderauftrag, Crewmarker, Zeitmarker, Etappenfeld …). In English use the English terms from that file; they are working translations, not from an English edition. Say so if exact English wording matters.
2. **Look it up, don't rely on memory:** read the matching reference file(s) before answering and answer only from them. Don't fill gaps from other games of the *Crew* series – their rules differ.
3. **Cite pages** on every answer.
4. **Card and logbook text wins:** mission cards, special-stage tasks and stage spaces bring their own rules on top of the basics; the rulebook only shows a few mission cards as examples and doesn't print the logbook tasks. If the answer depends on a card or stage text the asker hasn't given, ask for it.
5. **Player count matters:** hand size, difficulty per mission, special-mission deductions, machete values and special-stage adjustments differ for 3, 4 and 5 players (and 2 players with Ghost). Fill in the asker's count or ask for it.
6. **Gaps:** if the rules don't cover something, say so. The rulebook itself says special cases can arise from the many combinations – discuss them and decide yourselves (S. 24). Point to KOSMOS's service (kosmos.de/servicecenter, named on S. 20) and the KOSMOS Erklär-App for the official explanation. Pass on anything marked "interpretation" or "not stated" as such. Never invent rules.
7. **Choose the format:**
   - *Single rules question:* short direct answer, then details/edge cases, then page(s).
   - *Teach the game:* follow the teaching order below.
   - *Quick reference:* quick overview below or `references/quick-reference.md`.
   - *Setup help:* walk through `references/setup.md` with the player count filled in (2 players: `references/two-player.md`).

## Reference files

| File | Content | Pages |
|---|---|---|
| `references/components.md` | Object of the game, component list, card types and colour symbols, mission-card anatomy and the example missions shown, logbook | S. 2–3, 8–10, 15 |
| `references/trick-taking.md` | Tricks, following suit, no obligation to win, helis as trump, tricks per player count, examples | S. 3–5 |
| `references/communication.md` | Talking rules, communication tokens, highest/only/lowest, reminder cards, example | S. 5–7 |
| `references/setup.md` | Mission stacks before stage 1, start of a stage, the 8 steps of a round, hand sizes, guide, special-stage adjustments for 3/5 players | S. 4, 7–8, 11, 16 |
| `references/playing-a-stage.md` | Flow of a stage, movement, time marker, delays (breaks in the path), which space applies, stage-1 example | S. 8–15 |
| `references/missions.md` | Standard, special, random and single missions, voting, deductions, discarding missions with example | S. 9–10, 14 |
| `references/scoring.md` | Stage scoring, final sum, special stages, both scoring tables | S. 13, 16–17, 21 |
| `references/stage-spaces.md` | All 16 stage-space special rules (train … ice hole) | S. 15, 22–23 |
| `references/two-player.md` | 2-player game with Ghost and scout, mission/space changes, difficult variant | S. 18–20 |
| `references/quick-reference.md` | The back-page quick reference | S. 24 |
| `references/terminology-en-de.md` | English ↔ official German terms | – |

## Quick overview

- **Cooperative trick-taking game for 3–5** (2 with Ghost) over **25 stages** from the logbook. Per stage, move the **crew marker** to the **plane** in as few missions as possible, ideally before the **time marker** (S. 3, 8).
- **Setup:** missions 1–6 aside, rest into two face-down stacks, 3 of missions 1–6 on top of each. Markers on the crew-marker and alarm-clock spaces of the stage (S. 8).
- **Each round:** read the current space's rule; optionally discard (1 per stack per stage); choose one of the two top missions by difficulty and reveal it; deal all 40 cards; 4-heli holder is **guide** and leads the 1st trick; assign single missions by green/red vote; lay out tokens; play all tricks; move markers (S. 7–8).
- **Tricks:** follow the led type (pink, blue, green, yellow, heli); highest card of the led type wins; **helis are trump**; no obligation to win; only the last trick may be viewed (S. 3–4).
- **Communication:** before a trick, show 1 colour card (never a heli) with a token at top/middle/bottom = highest/only/lowest of that colour; each token once per mission (S. 5–7).
- **Movement:** fulfilled → steps equal to difficulty (special missions: count minus deduction, 0 = failed); failed → stay. Time marker always +1. Stop before breaks in the path (S. 8–10, 15).
- **Scoring (stage 2+):** crew first → −(time-marker steps left); together → 0; time marker first → +(missions still needed). Special stages score by tasks/attempts. After stage 25 strike the highest score; lower sum is better, below 0 is the best ending (S. 13, 17).

## Teaching order

1. Theme and goal: cooperative, 25 stages, reach the plane before the time marker (components.md, S. 2–3, 8)
2. Cards and trick-taking: follow suit, helis as trump, no obligation to win (trick-taking.md)
3. Communication: no talking about hands, tokens and highest/only/lowest (communication.md)
4. Mission stacks, choosing by difficulty, the guide (setup.md, playing-a-stage.md)
5. Mission kinds: standard, special with deduction, single with voting (missions.md)
6. Movement and time marker; play stage 1 (playing-a-stage.md, S. 11–12)
7. After stage 1: scoring, discarding missions, delays, stage spaces (scoring.md, missions.md, stage-spaces.md)
8. Special stages when you reach stage 5 (scoring.md, setup.md)
9. For 2 players: Ghost and the scout (two-player.md)

## Sources

- Rulebook / Anleitung (PDF, German, KOSMOS, © 2026, file "DieCrew3_Anleitung_DE_web.pdf", Art.-Nr. 687250) – provided by the user; available via the KOSMOS product page.
- Product page (KOSMOS): https://www.kosmos.de/en/products/die-crew-jagd-um-die-welt

If a player wants to check the original text, give them the page number and point to the rulebook PDF.
