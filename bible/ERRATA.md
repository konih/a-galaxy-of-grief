# ERRATA: *A Galaxy of Grief*, Books One to Twelve

Compiled 2026-12-20 for a possible publication pass. It records what is wrong, how badly, and where to change it. It does not change any book.

**Evidence marks used throughout**

- **[V]**: verified in this pass by grepping `books/` (line numbers are for the current files).
- **[D]**: carried from a digest, `personas.md` §5 or `series-ledger.md`, and not re-grepped in this pass. Treat it as believed, not confirmed.
- **[I]**: my inference or a real-world estimate, not series canon.
- **[C]**: a claim about Warhammer 40,000 or Culture canon from memory. Check it against a source before relying on it.

Chapter references are given as "B9 c14" (Book Nine, Chapter 14). "l." is a line in the book file.

---

## 1. Status of fixes already made (Book Twelve)

| # | Fix | Status in `book-12-not-hungry.md` |
|---|---|---|
| F1 | Grain: 30 million tonnes burned, not 1.5 million | **Done [V].** c13 l.2089 "Forty million tonnes" in store; l.2219 "thirty million tonnes of grain still in the stores"; l.2239 Saar: "Thirty million tonnes… given to nobody"; c16 l.2645 and c20 l.3455 agree. No "million and a half" remains. |
| F2 | Por'la Vash'tel removed from the Notes | **Done [V].** No "Vash'tel" anywhere. The Notes (l.3528) list "Por'la Fen'ru and Por'la Shi'ren"; the text has Fen'ru (c17 l.2923) and Shi'ren (c18 l.3039). |
| F3 | The *Regrettable* no longer votes | **Done [V].** c17 l.2881: the *Arithmetic Is Not A Personality* votes and "had once stood with the *Regrettable*… before a woman in Cassen Hive pressed a switch and sent the *Regrettable* home". That is the only mention of the *Regrettable* in B12. |
| F4 | The Paternoval Envoy replaced | **Done [V].** c16 l.2679: "The Speaker for the Chartist Captains, for the merchant fleets". No "Paternoval" or "Navigator" anywhere in B12. |

**Other CRITIC items spot-checked as applied [V]:** Earth → Terra and Emerson as "a philosopher of old Terra" (c8 l.1363); the *Asked Nicely* carries 300,000, not four million (c17 l.2807); 1,104 dead → "eleven thousand and four" (c7 l.1257); Echoes' "nine thousand tonnes were running down" (c8 l.1437); the 91-day gap no longer appears.

**Still open in B12 [V]:** the typo "It would feed nobody now,." (c13 l.2251).

**Bible files now out of date.** They still list F1–F4 as open:
- `series-ledger.md` l.27 and l.105 (Paternoval Envoy) and l.123 (*Regrettable* "Votes in B12 c17").
- `personas.md` §5 items 1, 16 and 17.
- `book-12-digest.md` §8 items 1, 3, 4 and 9.

Mark them resolved so that a later writer does not "fix" them again.

---

## 2. Continuity contradictions

The sources were merged and deduplicated: `personas.md` §5 (37 items), the digests' contradiction sections (B1 16, B2 10, B3 10, B4 8, B5 12, B6–8 25, B9 24, B10–11 13, B12 18) and `series-ledger.md`. Items already fixed (§1) and items the sources themselves call consistent are left out. Two items are new from this pass: C46 and C64b.

**Severity:** **P** = breaks the plot or the logic of a scene; **N** = noticeable to an attentive reader; **T** = trivial.

### 2a. Books Ten to Twelve

| ID | Where | What the passages say | Sev | Fix (book to change) |
|---|---|---|---|---|
| C01 | B10 c8; B11 c5, c6, c12; B12 c16 | B10 c8 l.640–642: Wrenn is already giving orders on Grauss ("asked once, by a young staff officer on Grauss"), "had won three times. On Grauss he had burned the world", and wrote the order "on four worlds in forty years". B11 c5 l.597: "burned it on nineteen worlds"; B11 c6 l.705 and B12 c16 l.2735: "I was one at nineteen, at Grauss, for a month" (a clerk) [V] | **P** | Change **B10 c8**: "four worlds" → "nineteen worlds in fifty-four years", and make the staff-officer exchange "on Grauss, the second time". This is Wrenn's defining record, and B11–B12 build on the larger figure. |
| C02 | B12 c3, c16 | Penhallow (71): "I wrote that order myself, for the march. Nineteen worlds" (c16 l.2697), yet Wrenn's burnings span about 54 years [V] | N | **B12 c16**: "my office wrote that order… the last eleven of them in my own hand". |
| C03 | B10 c8; B11 c19; B12 c1 | Fask is "a broad, weathered woman of sixty" in Year 402 (B10 l.652) and again "of sixty" in Year 406 (B11 l.2151); "sixty-five" in Year 407 (B12 c1 l.109) [V] | N | **B11 c19** → "of sixty-four". |
| C04 | B10 c4; B11 c4, c10; B12 c6, c20 | Szeras is "nothing but a pair of eyes set in a plate, and a slot" (B10 c4 l.370), then "a face like a beautiful old knife" (B11 l.449 onward; B12 l.1029, l.3353) [V] | N | **B10 c4**: give him the knife face, or add one line in **B11 c4** saying he has rebuilt himself. |
| C05 | B9 c8; B12 c2 | The Sautekh herald has "a voice like a blade drawn slowly" (B9 l.881), but in B12 l.449 "it had no voice of its own and never had" [V] | T | **B12 c2**: "this herald had no voice of its own", which makes it a second herald. |
| C06 | B10 c1, c10, c19 | The patriarch "under Mars for six hundred years" (B10 l.43, l.915; c19 l.1750 [D]); B11's Notes correct this to about 410 years [V] | N | **B10**: three edits → "four hundred years". Leave the unrelated "six hundred years" lines alone (T'au drive c2, c12; the Tactica c8). |
| C07 | B10 c11; B12 c19 | B10 c11: Tawy went to Sekhemet as an adult, "because there were children there" [D, the phrase was not found by grep]; B12 c19 l.3219: "learned that before she was twenty, on Sekhemet" [V] | T | **B12 c19** → "on Echoes". |
| C08 | B10 c12; B12 c3, c4, c12, c17 | "sixty ships in this galaxy" (B10 l.1049; B12 l.625, l.695, l.2005 "all sixty") against "Fifty-six Minds" voting (B12 c17 l.2793) [V] | T | **B12 c17**: "fifty-six Minds, which was every ship in the galaxy that could spare the attention". |
| C09 | B12 c5, c9 | Yr'sha feels the deafener "for the first time in fifty years" (c5 l.1003), but found it "at fifty-two" (c9 l.1547) [V] | T | **B12 c5** → "for the first time since she was a girl". |
| C10 | B12 c15, c19 | The shard says it has been away "twenty-nine days" (c15 l.2509); c19 says "silent for thirty days" (l.3077, 3081, 3127) [V] | T | Probably consistent (spoken on day 29). If it reads as a slip, change **c19** to "nearly thirty days". |
| C11 | B10 c20; B11 c15 | Voke taught young Yelen (about 616) yet had a ten-year-old son about 400 years ago [D] | N | **B11 c15**: one clause on augmetic longevity ("she had been two hundred and six when Teo was born, which on Mars is young"). |
| C12 | B11 c13, c17, c19 | 400 calm seeds and "four hundred and four someones" (c17), yet "something over a hundred worlds" saved, and "two hundred and seventy still out there" (c13) [D] | N | **B11 c17**: state that most tendrils threatened no world, and give the starved and dead figure (about 129). Fixes C13 as well. |
| C13 | B11 c13, c19 | Whether Hythe is among the 270 (270 or 271) [D] | T | Fold into C12. |
| C14 | B11 c1 | Voke's count is "a little over a year" by spring 404, but began in late summer 402 [D] | T | **B11 c1** → "nearly two years". |
| C15 | B10; B11 c2 | Sennet Arrow is "about 70", then 72 two years later [D] | T | None needed. |
| C16 | B11 c8 | Corvina "for forty years, with the Answered", while the Schism is about 400 years old (she is 540) [D] | T | **B11 c8** → "for forty years as Fabricator-General". |
| C17 | B11 c10; B7 c11 | B7 c11 has the *Regrettable* trade flesh for the shard's recall; B11 c10 credits Polished (ledger l.521) [D] | N | **B11 c10**: credit the *Regrettable*. |
| C18 | B12 c13 | Typo "nobody now,." (l.2251) [V] | T | Delete the comma. |
| C19 | B12 c20 | Imotekh calls Tawy "the one who laughed at me in court", but in B10 c4 she laughed at Szeras [D; not found by grep, may already be revised] | T | Check the text; if present → "in my court". |

### 2b. Book Nine

| ID | Where | What the passages say | Sev | Fix |
|---|---|---|---|---|
| C20 | B9 c9, c10, c19 | The register is copied in Year ~63 (c9: "sixty-three years" since Day 2176), but c10 (Year 62) says it burned "twenty days ago", and c19 puts the burning in "the sixty-first" year [D, line refs in the B9 digest] | **P** | Move **B9 c9** to "the first year of the war" (Year 61). |
| C21 | B9 c1, c4, c19 | "for three years, since the night Valdis Kyn had been relieved" (c1 l.25 [V]); Day 1640 to 2129 is about 1.3 years. The Ecclesiarch's chair is empty "three years" (c4) and "four years" (c19), but really about two [D] | N | **B9 c1, c4, c19**: "a year and more", and "two years" for the chair. |
| C22 | B9 c10, c11, c19, c22 | Tam's descendants: Corwen is "great-grandson" but his cup came from "his grandmother… given to her by her grandfather"; Halla Vey's "old man" would be about 155; Dory Tam is the same degree 116 years later; Ada's "six generations back" counts seven [D] | N | **B9 c11**: Corwen → "great-great-grandson"; c10 Halla → "her mother's great-grandfather"; **c22** Ada → "seven generations back". |
| C23 | B9 c8, c15, c16, c19, c24 | Mereshti is Iset's "grandmother" (c8, c16) and "great-grandmother" (c15 l.1509 [V], c19, c24) [D for the rest] | N | **B9**: use "great-grandmother" throughout; keep "by Our choosing". |
| C24 | B9 c6, c7 and on | "They live forty years" (c6 l.599 [V]) against Ko'miro dying at 78 "very old for the Water", and La'vash 61 | N | **Contrary to the bible's advice:** canon T'au live about forty years, with Ethereals longer [C]. The cheaper and canonical fix is to keep "forty" and change **B9**: Ko'miro dies at 48, and La'vash's ages are scaled (C25). The bible's "use seventies" contradicts canon with no story gain. the reader decides. |
| C25 | B9 c6 | La'vash was an aide at nineteen in Year −2 and is 61 in Year 22; "aide for forty years" [D] | N | Follows from C24: make her 43 in Year 22, aide "for twenty-four years". |
| C26 | B8 c3; B9 c4 | Lisle is "Seventy-four" on Day 1810 (B8 l.242) and "eighty-one" about a year later (B9 l.483) [V] | N | **B9 c4** → "seventy-five". |
| C27 | B9 c19 | Kalveth: 31 found, "In three hundred years I found nine more" (l.1819), then "Forty-one… That is all of them" [V] | T | **B9 c19** → "ten more". |
| C28 | B8 c16; B9 c22 | 4,012 not-yet children = 1,712 turned + 2,300 clean; B9 c22 l.2000 rounds to "seventeen hundred… twenty-three hundred" [V] | T | Leave; the speaker rounds. |
| C29 | B9 c14 | *Warned* watches "from four light-minutes off" (l.1433); the lords go into "a General Contact Unit two light-minutes away" (l.1443, l.1457). *Warned* is an ROU [V for l.1443, l.1457] | N | **B9 c14**: "a Rapid Offensive Unit four light-minutes away" (both lines). |
| C30 | B9 c12, c13, c14 | The T'au reach Vael on war day 83 and are fired on; on day 84 they have only "dropped out of the deep warp at the system's edge"; later that day they are on the upper bridges [D] | N | **B9 c13**: make day 84's signal three hours old, about the second T'au squadron. |
| C31 | B9 c12, c20 | In Year 184 there are 11,000 T'au worlds, "more than half" human (l.1196); in Year 301, "Half the empire is human now. Twenty thousand worlds… In a hundred years they will be more than half" (l.1877) [V] | T | **B9 c12** → "nearly half". |
| C32 | B9 c4 | "the Twelve were eleven" when Halde dies (l.433 [V]); the Ecclesiarch's seat was already empty, so it should be "ten" | T | **B9 c4** → "the Twelve were ten". |
| C33 | B9 (whole) | Year of the Veil against the years since the guest left: a gap of two to four years (Ama's age, the trial year) [D] | T | **B9 c19**: Ama is 57 at the trial. |
| C34 | B9 c19, c20 | Churches at war "within twenty" years, yet already at war a year after the trial [D] | T | **B9 c19** → "within two". |
| C35 | B9 c12, c23 | T'au Stairs begin on helped worlds; "not one in a hundred of the Chosen Stairs" did [D] | T | One clause in **c23** saying these are two different sets. |
| C36 | B9 c22 | Lissa Dace at Margin, while B6's Lissa is Merrin's daughter [D] | T | **B9 c22**: "Lissa Dace, named for her great-great-aunt". |
| C37 | B9 c9; B10–B12 | The *Steady Hand*'s avatar is "a tall grave man, grey at the temples" (B9 l.905 [V]), then "an old man with a stick" (B10–B12) | T | One line in **B10** saying it has aged its avatar. |
| C38 | B7 c10; B9 c20 | The Enclaves' Ethereal is "him" (B7) and "she" (B9) [D, not rechecked] | T | Check B7; if confirmed, there are two Ethereals 300 years apart, which is fine. |
| C39 | B9 | Neshak's years slip by one to three; the hunger's ETA tightens from "four centuries" to "a few years" [D] | T | Leave. |
| C40 | B7 c12; B9 l.1635 | "bodies that the *Regrettable* had made from almost nothing", but the *Regrettable* left on Day 1615 [D] | N | **B9**: "that the *Regrettable* had begun and the *Steady Hand* finished". |

### 2c. Books Six to Eight

| ID | Where | What the passages say | Sev | Fix |
|---|---|---|---|---|
| C41 | B1 c55, c75; B2; B6 c1; B7 c1, c14 | Kyn has one arm (B1 l.1256, l.3108 "a Custodian with one arm" [V]); stabbed under the left ribs by Vayle (B2 [D]); "speared since by one of his own and could not walk without" a stick (B6 l.139 [V]); "speared in the hip… by something that came through the door", has "not stood for three years" (B7 l.37 [V]); then fights with "the spear coming round in both hands" (B7 c14 l.1470 [V]) | **P** | B7 c14 is his death scene, and a one-armed man swings with both hands. **B7 c14** → "in his one hand". **B6 c1**: drop "by one of his own" to match B7 c1. |
| C42 | B6 c13, c16; B8 c13 | Hanne has a Received sister on Morrow's Landing with sons; B8 l.1206: "Hanne had a sister, Ada… married a lift…" and went to Hollin's World [V] | N | **B8 c13**: "Hanne had another sister, Ada". |
| C43 | B6 c6; B8 | Merrin "lived thirty years" with Lissa's boots by the door, yet Lissa's daughter Wenna is 17 [D] | N | **B6 c6** → "lived eighteen years". |
| C44 | B7 c1–c9 | "a year ago" and "A year on" are used where the Day numbers give 130–200 days [D] | N | **B7 c1, c4, c6, c7**: "since the spring", "half a year on". |
| C45 | B7 c4 | The Aun'el answered "seven months ago", before the corridor that created the refugees [D] | T | → "four months ago". |
| C46 | B6 c18, B7 c21, B8 c21 (Received/Asking totals) **and** B8 c17 | Totals drift: 434k/178k, ~450k/160k, ~420k/180k [D]. **New [V]:** in a single speech in B8 c17 (l.1743), Halde governs "the four hundred and fifty thousand worlds that knelt to you" and then "Nobody can govern a quarter of a million worlds" | N | Freeze at **434,000 Received / 178,000 Asking** (B6 c18). **B8 c17**: "a quarter of a million" → "four hundred thousand". |
| C47 | B6 c10, B7 c2, B7 c21, B8 c5 | Metal nobles: "a few thousand" nobles, yet 31,000 in flesh "and more waiting"; then only three left in metal [D] | N | **B6 c10, B7 c2** → "some tens of thousands". |
| C48 | B8 c21 vs c17 | "the guest has not been asked since", yet Halde asked it on Day 1893 [D] | N | **B8 c21** → "has not been asked by anyone who meant it". |
| C49 | B8 c4, c12 | *Steadfast*: 28,000 souls with about 4,000 officers and armsmen (l.314), then "twenty-three thousand… pressed" (l.1122) and "five thousand armsmen" (l.1140) [V] | T | **B8 c4** → "perhaps five thousand were officers and armsmen". |
| C50 | B6 throughout; B7 c3 on | Mereshti is "phaeron" in B6, then "phaerakh" from B7 c3 [V for B7 l.310] | T | Use **phaeron** (the common canon term [C]), or add one line in B7 saying she took a new title. |
| C51 | B6 c2, c12 | *Conditions* has known about the hulks "for some weeks" (about Day 1261) vs "noticed the first one on Day 1326" [D] | T | **B6 c2** → "suspected". |
| C52 | B6 c12, c14, c7 | "Forty days" watching the *Regrettable* (really about 66); "hundred days before Sol" (really 69); the T'au "came on the third day" of what? [D] | T | Small number edits in **B6**. |
| C53 | B6 c15, B7 c16, B7 c17 | Neshak "will not tell anyone" the warden's word, but says "Stand the gate" aloud in crowds [D] | T | **B7 c17**: "the words are nothing without a warden's will". |
| C54 | B8 c6, c16 | The woman-voiced drone was "at the last gate" and then "at the 41st gate" [D] | T | **B8 c6** → "at the forty-first gate". |
| C55 | B8 c7, c8 | The Ninth and Fourteenth penal legions plus a "Third Penal Legion" from Ostrava; the scalp tattoo reads "III HOLLIN PENAL" [D] | T | **B8 c8** → "III OSTRAVA PENAL". |
| C56 | B8 c2, c9, c15 | Calder has known Corr "five years, nearly" and "six years" [D] | T | Use five. |
| C57 | B6 c8, c14; B7 c7 | Kheir on Black Ship duty "sixteen years", yet the chair came aboard "eighteen years ago" [D] | T | **B7 c7** → "sixteen". |
| C58 | B5–B7 c17 | Kheir's margin count stays at "four hundred and two" after three years of trying [D] | N | **B7 c17**: lower it (e.g. "three hundred and eighty"). This matters thematically. |
| C59 | B5–B12 | Polished's age: two (B5), three (B6 c21), nearly four (B8 c13), three (B8 c21), five (B9 c3); pronoun "she" or "it" [D] | N | Use "she", born about Year −3; fix **B8 c21** ("nearly four") and the stray "it"s in **B8 c13, c21**. |
| C60 | B6–B12 | Pronouns: Hoss "it" to B12 c4, then "he"; *Conditions* "it", then "he" from B6 c17; Neshak "it", with stray "he"/"she" (B11 c10, B12 c2, c11, c12) [D; CRITIC fixed B12 c2] | N | Pick one each, as `personas.md` §5.10 says: Hoss "he", *Conditions* "he", Neshak "it" (or "she": B12's POV now uses "she", so decide this first). |

### 2d. Books One to Five

| ID | Where | What the passages say | Sev | Fix |
|---|---|---|---|---|
| C61 | B2 c5; B5 c2 | Solace is "perhaps forty" (B2 l.330 [V]) and 61 a year later (B5 c2 [D]; "sixty-one" not found in B5 by grep, so this may already be fixed) | N | Check B5; if present, change **B2 c5** → "perhaps sixty". |
| C62 | B3 c2, c10, c16; B4 c8, c14, c15 | Holt: "She was nine" (B3 l.181) against "Ilse had been seven" (B3 l.928, l.1720; B4 "Aged seven" ×3) [V] | N | **B3 c2** → "She was seven". |
| C63 | B4 c2, c13; B5 c12 | Holt has been "a priest for forty years" (B5 l.1256 [V]) while he was nine at the dock forty years ago and is now 49 | N | **B4, B5** → "thirty years". |
| C64 | B2 c6, c12, c15; B3 c5, c9, c17; B4 c10, c17; B5 c5, c11, c14 | Dakkzog's Orks: 190,000 / 200,000 / 300,000 / 160,000 + 31,000 [D, state-of-play] | N | Pick one figure and use the scale advice in S21. "Lent by 300,000" can stay if it counts Orks beyond Dakkzog's. |
| C64b | B2 Notes; B3 c5; B6 c7; B11 c8 | The Completed: "eleven thousand adepts" (B2 l.1311, l.1490), "four thousand perfected adepts" (B3 l.427), "fifteen thousand" (B6 l.788; B11 l.895), with 14,788 remaining (B10–B11) [V] | N | **B3 c5** → "eleven thousand"; and make B2's figure "eleven thousand by the first night", growing to fifteen thousand (B6). |
| C65 | B2 c2, c3, c5, c10, c14; B3 c2, c8, c12, c18 | Time since the Emperor's death: one year, a year and a half, two years [D] | N | Fix B2 to "a year" and B3 to "two years" consistently; **B2 c3**'s GCU death → "a year ago". |
| C66 | B2 c11, c14 | Tithe: "a thousand a day" (365,000 a year) but "3,650,000 in each century" (should be 36.5 million) [D] | N | **B2 c14** → "thirty-six million five hundred thousand". |
| C67 | B2 c15; B3 | A picket of 40 tonnes at 9 m/s arrives in 60 days (about 47,000 km), yet sits in the "outer halo", "between the galaxies" [D] | N | **B2 c15**: make it 9 km/s, or "nine hundred days". This is also a setting error (§4). |
| C68 | B2 c10, c12, c14, c16 | Where Calder's book is (Mars, Delk's keeping, Sanctum) [D] | T | Single fix in **B2 c14**. |
| C69 | B2 c4, c9, c14 | Two Miras; Mira "off Luna" vs boarded at Veridion [D] | T | Rename Kheir's Mira (Olanne) in **B2 c14**. |
| C70 | B2 c13, c16; B3 c7 | Nulls: sixty vs fifty-eight; Custodians "stood their posts" while nine are in the Sanctum [D] | T | Edits in **B3 c7** and **B2 c16**. |
| C71 | B2 c4, c16; B3 c7, c18 | Joss is 13, 14, "nearly fifteen", 15 within about a year [D] | T | **B2 c4** → 14. |
| C72 | B3 c2, c7, c13 | Karsis crowd: "Six million people stood in the streets" (l.111) and "six million in the square" vs 200,000 in the square (l.644) [V] | T | **B3 c13** → "the six million of Karsis". |
| C73 | B3 c8, c12, c16; c11, c12; c5, c17 | Kyn at Karsis vs "on Terra"; *Fortune's Wager* in orbit vs "on Karsis"; Eph's whereabouts [D] | T | One-word fixes in **B3**. |
| C74 | B4 c4, c10, c13, c14, c17, Notes; c5 | Polished held "a year and a half" vs "a year" (c17 l.2201 [V]); the chain start; 43 deathbeds vs fifty years; the ten refusers in the Notes only; Ivo / Ivo-22 [D] | T | **B4 c17** → "a year and a half"; the others are one-line fixes. |
| C75 | B4 c18; B5 c9 | Calder detached Korveth "on my own authority"; Cassel says he was the authority [D] | N | **B5 c9**: Cassel says "I signed what he did", which keeps both. |
| C76 | B5 c10, c12, c16, c18; c2, c15 | Spring vs winter; Five's age; the ninth part leaves at once (c16) vs "eleven days ago" on Day 1242.6 (c18); "a year" vs about 300 days [D] | N | **B5 c18**: recalculate the dates. |
| C77 | B5 c14, c7 | Voke's report crosses "a hundred thousand light-years" from Mars; the conference spans 4,000 [D] | N | **B5 c14** → "ten thousand light-years". Mars to the Eye is a fraction of the galaxy [C]. |
| C78 | B5 c3, c6, c9; Notes; c4 | Thalric's ship; Vadesh's 11,000 are in the Notes but not the chapters; "sixty years of wishing" vs every morning of her life [D] | T | Small fixes in **B5**. |
| C79 | B1 c44 | Senne requisition restored to 4.56 but item 31 still reads 3.79 [D] | N | **B1 c44**: Delk notices that the restoration did not reach item 31. |
| C80 | B1 c54, c58; c60, c61; c66–c74 | Fragment "nine days" vs "nineteen days"; deaths 19 vs 8; the 1,892 count includes the departed Atal [D] | N | **B1 c58** → "nine days"; **c60** → "Eight have died"; **c66–74** → 1,891. |
| C81 | B1 c45, c58, c68 | The Goose has been in Atal's head "eleven years" vs about a year [D] | N | **B1 c68** → "for a year". |
| C82 | B1 c47, c57, c71 | Hull count: Conditions plus "seven more hulls" = nine, with Conditions not a shipyard hull [D] | T | **B1 c71** → "eight more hulls". |
| C83 | B1 c48, c56, c58 | The agent in the Imperium "fourteen months" for weeks running [D] | T | **B1 c58** → "fifteen months". |
| C84 | B1 c67, c69, c70; c74, c75 | Ninth bell timing; c75 sections out of order; Calder's book "would never write again" (c74) yet writes in gold (c75); "Dissonance" quote mismatch with c48 [D] | N | **B1 c74**: "would never write again in ink". Reorder c75's sections. |
| C85 | B1 c53, c66, c68 | Kyn carried the arm "three hundred and seventeen years" vs "three hundred years" [D] | T | **B1 c66, c68** → 317. |
| C86 | B1 c48, c53, c65 | "Eleven thousand" is used for both the purged tier (really 14,000) and the Tribune's clerks [D] | T | **B1 c53** → "fourteen thousand". |
| C87 | B1 c52, c57, c63, c74 | Illythia's crystal hand-off unexplained; camp 5,400 → 9,000 undated; Kelanthir's dates loose [D] | T | Optional. |
| C88 | Names | Cassel "Havran" (original summary) vs "Hadrian" (B5 on), and Dray is also a Hadrian; Pell ×3, Ada ×2, Vey ×3, Ostrava ×2, Aske ×2, Hollins/Hollin's World, Brannagh Coyle ×2 (B9, B12) [D; B12 names V] | N | Rename Dray (**B8**), the Lannith mountains (**B11–B12**: e.g. "the Harrows") and B12's Brannagh Coyle. Check every new name against `personas.md` §6. |

**Count:** 89 rows (C01–C88 plus C64b; several rows, such as C74 and C76, group related small items). 3 break the plot (C01, C20, C41), 41 are noticeable and 45 trivial.

---

## 3. SCALE errata

**The problem in one paragraph.** The series is usually right about *populations*: Hollin's World has 11 billion, Vael 4 billion, Kellmark 900 million, Mars 12 billion, the 1,140 unhelped worlds 900 billion, and the Imperium a million worlds [V]. It is usually wrong about the *machinery of the state and the army*: clerks, regiments, rifles, ship crews and riot deaths, which come out at the size of a 20th-century county. The WW2 benchmark is 70 million mobilised from 2.3 billion, about 3%. On that benchmark a world of 72 million in total war fields about 2 million. A hive world of 11 billion fields 300 million. The Administratum on Terra numbers in the billions. A Lunar-class cruiser carries tens of thousands. The fix is rarely the population: it is the apparatus around it.

**Load-bearing marks:** **L** means the figure recurs across chapters or books and the plot does sums with it; change it only together with its sums. **F** means free: it can change in one place.

### 3a. Undersized: change or reframe

| ID | Where | Passage and number | Why too small | Replacement or reframe | L/F |
|---|---|---|---|---|---|
| S01 | **B12 c3** l.569, l.639; **c16** l.2619–2621 | The Master of the Administratum: "I have forty thousand clerks"; "It was forty thousand clerks and a slow road two years long and four hundred worlds that did what they liked" [V] | The Administratum on Terra is billions. 40,000 is one department floor. "Four hundred worlds" is out by a factor of a thousand against the series' own 400,000+ Veiled worlds. This is the reader's named complaint. | c3: "I have forty thousand clerks on this table, and four hundred million more who have never heard of it". c16: "It was four hundred million clerks and a slow road two years long and four hundred thousand worlds that did what they liked…" | F |
| S02 | **B5** c1 l.94, c6 l.686, c18 l.2076; **B6** c1 l.99, c11 l.1347, c18 l.2249, l.2345, c21 l.2716; **B7** c1 l.29 | Hest's hall grows from 400 to 40,000 clerks ("Twenty-one thousand clerks, and nineteen thousand more"), and counts the answers of 612,000 worlds [V] | 40,000 people cannot tally 612,000 worlds. The *image* of a hall with known names is load-bearing (B6 c11: "when there were only four hundred clerks and he had known every name"). | Keep the hall and its numbers. Add one sentence in **B6 c18**: "It was the last of eleven thousand halls; the others, across the Palace and the Segmentum seats, had sent their sums here, as a river sends water." That turns Hest's 40,000 into the top of a pyramid of hundreds of millions. | L (keep) |
| S03 | **B1** c44 l.31, c48, c53 l.984, c65 l.2075 | A purged tier of 11,000 to 14,000; "Thirty thousand clerks" for the larger span [V] | These are fine as one tier. What is missing is the size of the whole. | Keep. Add to **B1 c44**: "the Administratum, which on Terra alone was more people than most worlds held". | F |
| S04 | **B7 c21** l.2221; **B8 c17** l.1743 | "nine thousand riots and some forty thousand dead in that hour and the days after", across about 600,000 worlds; riots "on nine thousand of them" [V] | That is 0.07 deaths per world. A single hive riot kills more. | "nine hundred thousand riots and some forty million dead"; B8 c17: "riots on ninety thousand of them". | F |
| S05 | **B6 c14** l.1693 | Cassen Hive, "where nine million people lived" [V] | A hive city holds hundreds of millions to billions [C]. B8 gives Hollin's World 9 billion in its hives. | "where nine billion people lived" (check Morrow's Landing's planetary total; B6 c18's 2.6 million Asking then reads as a sliver, which is the point). | F |
| S06 | **B6 c14** l.1689–1695 | The Lunar-class *Conviction*: "Eleven hundred souls. Kheir knew the number. She had signed the muster." [V] | Lunar-class crews run to tens of thousands [C, sources vary from about 20,000 upward]. B8's *Steadfast* already has 28,000. | "Twenty-six thousand souls. Kheir knew the number." | F |
| S07 | **B7 c7** l.690 | The *Constancy* and the *Hallowed Margin* "lost with all hands, one thousand nine hundred and forty souls" [V] | Two ships of the line. | "fifty-one thousand nine hundred and forty souls". This sharpens Kheir's court-martial. | F |
| S08 | **B8 c7** l.594–674; **c8** l.692, l.784 | Hollin's World (11 billion, 9 billion in the hives): the war council is the Cadian 412th, the Krieg 88th, a PDF major, penal legions "the Ninth and the Fourteenth, nine thousand men", and a "Third Penal Legion, three thousand men" [V] | At 3%, the PDF alone is about 300 million. A Lord General's command on a hive world is hundreds of regiments. | Keep the scenes, which are battalion-level and right. Reframe the council in **c7** with one line: "the colonels of the eleven regiments that held the Sump approaches, out of the four hundred on Hollin's World", and give the PDF a Marshal "of ninety million". Penal legions → "the Ninth and the Fourteenth, ninety thousand men". | F |
| S09 | **B8 c4** l.316 | Blockade: "eleven ships of the line and thirty escorts" [V] | Defensible for a quarantine cordon; borderline for an 11-billion system. | Optional: "forty ships of the line and two hundred escorts". | F |
| S10 | **B9 c11** l.1100 | Vael Tertius, a hive of four billion, against a Sautekh tomb: "four regiments of the Guard, a battlegroup of the Navy and a cardinal" [V] | A dynasty that has taken worlds for 120 years would draw an army group: dozens to hundreds of regiments. | "forty regiments of the Guard, with four hundred more on the slow road behind them, a battlegroup and a cardinal". Corwen's 7th remains one regiment among many. | F |
| S11 | **B9 c1** l.83 | The Navy "tried, at Sol, with a hundred and nine ships" [V] | Battlefleet Solar is the largest fleet in the Imperium [C]. 109 is one battlegroup. | "with eleven hundred ships". | F |
| S12 | **B10 c8** l.685 | Kellmark (900 million): Fask's "eight hundred thousand armed men and women" on the right flank [V] | At 3% that is 27 million. Wrenn's own Guard strength on Kellmark is never given. | "eight million armed men and women". Add Wrenn's force once: "sixty regiments and what the Ultima march could spare". | F |
| S13 | **B11 c5** l.531; **c12** l.1263; **c6** l.623; **c12** l.1287, l.1339 | Lannith's Sallow line: "four hundred kilometres of trench… held by fourteen regiments of the Guard and the Lannith militia"; "You've taken that from fourteen regiments"; "the four regiments that held the centre" [V] | A 400 km front in WW2 took 25–40 divisions, 0.5–1 million men [I]. Lannith's 72 million plus 12 million refugees put about 2 million in its militia. | "a hundred and forty regiments of the Guard and two million of the Lannith militia"; c12 Rourke: "a hundred and forty regiments"; the "four regiments of the centre" → "the forty regiments of the centre". The bunker scenes keep their intimacy. | F |
| S14 | **B11 c1** l.119, **c20** l.2193 (Karnak); **B12 c13** l.2193–2205, **c16** l.2767 and Penhallow's "Twenty-six thousand of forty" | Karnak sends "Forty thousand lasguns of the Lucius pattern"; in B12 the Telmarch forge is "short a third": 26,000 of 40,000 delivered, "fourteen thousand rifles missing… It cost fourteen thousand rifles" [V] | The reader's own example. A front of millions loses 14,000 rifles in a week of normal wastage; the guns-against-grain argument in B12 c13 and c16 has no weight at this size. | **Karnak (B11):** keep 40,000. They are hand-made by 14,000 Completed, which is the point, but add Wrenn's need: "against the four million a year the march had drawn from Mars before the word". **Telmarch (B12):** multiply by a hundred, keeping the ratio: "two million six hundred thousand of four million… one million four hundred thousand rifles missing". Penhallow's line becomes "It cost a million and a half rifles". | **L** within B12 c13 and c16 (change all together) |
| S15 | **B12 c3** l.625; **c4** l.697 | "four hundred million people who have forgotten how to be fed"; "the Imperium had four hundred million people in its sixth category" [V] | For a Segmentum table, 400 million is less than Kellmark alone. [I] If Category Six is the dependants of Asking-world and refugee food, it should run to tens or hundreds of billions. | "four hundred billion" in both places. | L (c3 and c4 together) |
| S16 | **B12 c7** l.1257 (after the CRITIC fix) | "eleven thousand and four killed" in 91 days at a third of a ration, among 12 million in camps [V] | Leningrad lost about 100,000 a month out of 2.5 million at a comparable ration [I, historical]. Twelve million at a third for three months would lose hundreds of thousands. B11's 4,180 in 41 days at four-fifths is plausible; this is not. | "three hundred and eleven thousand and four" (replace all, as CRITIC #14 did). Fask's "Keeping it quiet" then becomes impossible, which is a better scene. | L (B12 c7 ×4) |
| S17 | **B11 c6** l.647; **B12 c13** l.2089, **c16** l.2693 | Lannith "had been feeding four sectors"; its barges carried "Lannith's grain to four sectors for six thousand years"; 40 million tonnes in store [V] | 40 million tonnes feeds about 110 million people for a year [I]. Four sectors hold thousands of worlds. | Do not change the tonnage (B12 just fixed it). Reframe "four sectors" as "the armies and forges of four sectors" in B11 c6, B12 c13 and c16. That is what the Telmarch and Cayne yards thread already implies. | F |
| S18 | **B12 c14** l.2291, l.2335–2339; **c18** l.2985 | Hesk's Crossing: "Thirty-one thousand humans" in three Gue'vesa regiments; 2,100 Joined dead, 4,000 unJoined, 3,400 Fire caste [V] | This is the T'au's decisive river line, in an empire of 40,000 worlds (B10 c2). Small, but T'au field armies are leaner than the Guard [C]. | Optional ×10: "three hundred and ten thousand", with dead of 21,000, 40,000 and 34,000. "Two thousand of the Fire caste" (c14 l.2375, c18) → "thirty thousand". | L (c14 and c18) |
| S19 | **B2–B5** (see C64) | Dakkzog's Orks: 190,000–300,000; "Nine thousand Orks came down it. Four hundred other ships" (B5 c14 l.1494) [V] | A Waaagh! numbers millions [C]. Four hundred ships carrying an average of 500 Orks each is light. | Settle on "two million" for Dakkzog and "nine thousand on the first ship" (keep). This also resolves C64. | F |
| S20 | **B7 c11** l.1116 | Terra "and some thirty billion people" [V] | Canon gives no fixed figure; Terra is usually pictured as one world-hive of hundreds of billions [C, belief]. | Optional: "some three hundred billion". | F |
| S21 | **B2 c14** | The tithe per century (C66) | Arithmetic error, out by ten. | 36.5 million. | F |

### 3b. Checked and acceptable (no change)

The series gets these right, and they can be pointed to as the standard [V unless marked]:
- Populations: Hollin's World 11 bn (B8 c1); Vael 4 bn (B9 c13); Coronet Spire 30 million (B9 c13); Kellmark 900 million, with 260 + 220 million lifted (B10 c8, c18); Grauss 2 bn with 700 million lifted (B10 c8); Mars 12 bn and 370 million dead of hunger (B10 c10, B11 c1); Ausk 400 million dead (B6 c14); the 1,140 worlds with 900 bn and 211 bn dead (B9 c23); "a million worlds" (B1–B4).
- Ships: *Steadfast* 28,000 (B8 c4); 900 men in a lance battery and 2,000 in the starboard batteries (B9 c13).
- Crowds: a million on the Processional (B1 c70); four million on the road (B2); six million at Karsis (B3).
- Culture lift: the *Steady Hand* with 11.5 million (B12 c17); the nine barges for 3 million (B12 c13); 240 T'au ships lifting 2 million (B10 c17).
- Local actions: the 412th's second battalion of 800 men in the Sump (B8 c8); the Saltmarsh militia trench (B10 c14); Kesterway's 4,906 dead (B8 c14).

### 3c. The load-bearing figures: keep or change?

| Figure | Where it runs | Recommendation |
|---|---|---|
| **Lannith: 72 million people, 31 million dead, 21.5 million lifted, 20 million south** | B11 c5–c6, c12; B12 c3, c12–c14, c16–c17, c20, Notes (sum checked by CRITIC: 21.5 + 31 + 20 ≈ 72) | **Keep.** Agri-worlds are thinly peopled and machine-farmed in canon [C], so 72 million is credible, and 43% dead is atrocity-scale. Fix what surrounds it: the garrison (S13), the rifles (S14) and the camp deaths (S16). |
| **12 million refugees in the Lannith camps** | B11 c5, c6, c12; B12 c3 | Keep. It is consistent with S13 once the garrison is raised. |
| **Hest's 40,000 clerks** | B5–B7, and the B12 echo | Keep as one hall; add the pyramid line (S02). |
| **The 14,788 Completed** | B10–B11 | Keep. A cult, not an army, and the hand-made scale is the theme. |
| **Hollin's World battalion of 800** | B8 c8 | Keep (a local action). Raise only the council (S08). |
| **Telmarch rifles 40,000 / 14,000** | B12 c13, c16 | **Change** (S14). As written it undercuts Penhallow's case, which revision 7 wanted to be right. |
| **Category Six at 400 million** | B12 c3, c4 | **Change** (S15). |

**Count:** 21 undersized entries (S01–S21), 7 of them load-bearing, and 15 checked-and-acceptable figures.

---

## 4. Setting errors and thin rendering

| ID | Where | Problem | Suggested fix |
|---|---|---|---|
| E01 | **B10 c8, c14, c18** (Kellmark); **B11 c5–c6, c12**; **B12 c1, c13–c14** (Lannith) | **War without machines.** The two great Tyranid fronts are trench, wire, bunker, lasgun, "the artillery of the four regiments… firing promethium" (B11 c12 l.1287) and a Navy lance strike. Term counts across all twelve books [V]: Chimera 1 (B8), Leman Russ 2 (B9), Basilisk 1 (B11), aircraft or Valkyrie 2 (B5, B6), **Titans 2 mentions in total (B1 c64, B2 c1) and none on a battlefield**, Knights as war machines 0, cogitator 1, servitor 18 (11 of them in B8). A 40k Tyranid front has armour, air, orbital fire and usually a Titan maniple. This is the "Middle Ages with spaceships" feel. | One paragraph of hardware in each establishing passage, keeping the POV human. **B11 c5**: Leman Russ companies dug in hull-down along the Sallow, Basilisk batteries behind Holme, Valkyries on the evacuation, and a Reaver and two Warhounds of a named Legio at the Holme crossing, short of ammunition because Mars sends nothing (which ties into B10 c20's "Lasguns… none"). **B10 c14**: a Baneblade bogged in the Saltmarsh. **B12 c13**: the Titans walk out with the barges. |
| E02 | **B12 c1** (gleaning); **B11 c6** l.719 ("three hundred carts of the refugees' grain"); **B10 c14** (the Saltmarsh "drained… with their hands", "sluices of timber and iron"); **B10 c14** l.1340 ("in carts and on foot"); reapers, scythes and gleaning words in B6 (7) and B7 (4); harvester or combine terms **0** in all books [V] | **Agri-worlds drawn as pre-industrial.** Canon agri-worlds run on vast harvesters, servitor labour and orbital grain elevators [C]. Hand labour is right for refugees, wrong as the world's normal state. | Reframe the poverty as **industrial collapse**, not medievalism. B12 c1: refugees glean because "the Munitorum's crawler-harvesters took the fields in a week and left the stubble to the mice". B11 c6: carts become "three hundred ore-haulers stripped for grain". B10 c14: the Saltmarsh was drained by hand "because the Mechanicus would not send a dredge to a world of farmers", which keeps Fask's pride. |
| E03 | **B1** c44–c65; **B5–B7** (Hest's hall); **B12 c3, c16** | **The Administratum as quills and ink** (B1: 18 quill/ink hits; cogitator once in the whole series). Canon mixes the archaic with machines: cogitator banks, servo-skulls, auto-quills, servitor scribes, data-looms [C]. | Add machinery to the hall in **B6 c18** (cogitator banks running hot; servitor scribes copying the tallies) and to Penhallow's office in **B12 c3**. Pair with S01 and S02. |
| E04 | **B1 c49** l.582 | The ship drops "eleven light-hours out" and crawls in four days "at a speed a chemical rocket could have matched". 11 light-hours in 4 days is about 0.11 c [I]. | → "eleven light-*minutes* out" (or keep the hours and make it forty days). |
| E05 | **B2 c15**; **B3** | The picket: 40 t at 9 m/s, 60 days (about 47,000 km), yet "outer halo" and "between the galaxies" (C67). | Make it 9,000 km/s, or put the picket near Terra. |
| E06 | **B5 c14** | "a hundred thousand light-years" from Mars to the conference, which is the galaxy's diameter (C77). | "ten thousand light-years". |
| E07 | **B9 c14** | The ROU *Warned* is called a General Contact Unit (C29). Culture ship class names are canon-fixed [C]. | → "Rapid Offensive Unit". |
| E08 | **B9 c6** onward | **T'au lifespan.** Canon T'au live about 40 years (C24) [C]. The series overrides this with Ko'miro at 78. | Keep canon; change the ages (C24, C25). |
| E09 | **B6 c7** | The GSV *Regrettable But There It Is* is "eleven kilometres" with four million aboard. Canon GSVs mostly run to tens or hundreds of kilometres and billions of people [C]. | Optional: "a hundred and eleven kilometres… four hundred million aboard". Or call it a small, old GSV. |
| E10 | `series-ledger.md` (Never appear) vs **B9 c18** l.1725 | The ledger says Sisters of Battle never appear, but B9 c18 has "Three Frateris regiments and a crusade of the Order of the Bloody Rose" [V]. | Fix the **ledger**. The text is fine. |
| E11 | **B11–B12** | Warp and Chaos are almost absent ("Warp" 0 hits in B11, 1 in B12; Chaos gods 0 after B9) [V]. This is deliberate ("the shadow"), but a 40k reader will feel the Imperium without its main enemy. | One line in **B12 c3 or c16** placing the Warp's silence as a known, feared fact of the post-Astronomican Imperium. |
| E12 | **B6 → B7** | phaeron/phaerakh (C50). "Phaeron" is the common canon title [C]. | Standardise. |
| E13 | **B7–B12** | Orks have had no point of view since B7, and their scale is a warband (S19). | Not an error; a gap for Book Thirteen. |
| E14 | **B10 c20**; **B11 c20**; **B12 c16** | The two-year "slow road" to Terra is justified only implicitly (the Astronomican is out and the Navigator Houses are ended in B6 c19). Without that, it reads as medieval travel. | One clause where it first appears in **B11 c20**: "the slow road: short jumps on dead reckoning, since the light went out". |

**Count:** 14 entries.

---

## 5. Prose-tic hot spots by book

Raw counts from this pass's grep [V]. Book lengths are B1 50k words, B2 22k, B3 27k, B4 31k, B5 29k, B6 40k, B7 35k, B8 37k, B9 46k, B10 40k, B11 45k, B12 57k. The "was quiet" and "very" rows match `themes-and-rules.md` §5 within ±2.

| Tic | B1 | B2 | B3 | B4 | B5 | B6 | B7 | B8 | B9 | B10 | B11 | B12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| "was quiet" | 5 | 3 | 3 | 4 | 7 | 7 | 9 | 11 | 10 | 12 | **35** | **30** |
| " very " | 68 | 31 | 38 | 31 | 40 | 84 | 87 | 42 | **119** | 77 | **127** | **121** |
| "for a while" / "(for) a long time" | 20 | 13 | 13 | 16 | 10 | 13 | 15 | 15 | 34 | 27 | 37 | 38 |
| "the sum" | 3 | 1 | 1 | 2 | 11 | 6 | 0 | **21** | 7 | 0 | 0 | 17 |
| "I don't know" / "I do not know" | 37 | 17 | 17 | 22 | 12 | 32 | 32 | 21 | 20 | 29 | **57** | 39 |
| "I'm sorry" / "I am sorry" | 5 | 7 | 4 | 8 | 3 | 11 | 10 | 6 | 8 | 5 | 16 | 16 |
| "That's all." / "That is all." | 0 | 0 | 0 | 2 | 2 | 4 | 3 | 2 | 6 | 3 | 3 | 7 |
| "somebody" | 22 | 8 | 20 | 33 | 40 | 51 | 31 | 25 | 45 | 32 | 45 | 39 |
| "found that" | 20 | 10 | 9 | 18 | 14 | 11 | 9 | 5 | 11 | 8 | 17 | 18 |
| "as if" | 8 | 3 | 8 | 1 | 1 | 11 | 8 | 10 | 21 | 21 | 20 | 11 |
| "exactly" | 14 | 7 | 6 | 10 | 6 | 10 | 10 | 4 | 24 | 5 | 16 | 8 |
| **Catalogue lines** (paragraphs with 6 or more " and ") | 13 | 1 | 2 | 1 | 0 | 17 | **47** | **69** | **93** | 58 | 56 | **94** |

The last row is a proxy for the **list and roll-call tic** the reader named (catalogues of names, places and items joined by "and… and… and…"). It is a heuristic, not a precise count. It rises sevenfold from B6 to B9 and stays high.

**Per-book notes** (themes-and-rules §5, CRITIC §D, and the counts above):
- **B1–B5:** clean by comparison. B4–B5: "somebody" density. B5: "the sum" first spikes (11).
- **B6:** "very" doubles (84); closers that explain their image (c4); "did not mind" closer (c19).
- **B7:** catalogue lines take off (47); closers on a margin entry or name (c14, c17).
- **B8:** "the sum" 21 (the worst); catalogue lines 69; "Both." (c14).
- **B9:** "very" 119; "as if" 21; "exactly" 24 (Imotekh's word spreads to everyone); **12 of 24 chapters close on a margin entry or a spoken name**; "I know what that sounds like" ×3; catalogue lines 93.
- **B10:** "I want you to know that I know" in c1, c10, c15, c16, c17; the opponent-is-right beat ("She's not wrong", c10).
- **B11:** **"was quiet" 35** (worst in the series), "very" 127, "I don't know" 57; "I can't find the place where you stop being right" (c8); full-title speaker tags at every climax.
- **B12:** "was quiet" 30, "very" 121, catalogue lines 94, "the sum" 17 (CRITIC wants it kept to Fask, Yr'sha and Polished), the Culture apologises 15 times, "a great animal lying in the sun" ×7 (two cut), "nine days" ×16, and choral Notes roll-calls (c20 l.3455 "That on Lannith… that… that…").

**Editing rule of thumb [I]:** halve "very" in B6, B7 and B9–B12. Cap "was quiet" at 10 per book. Cut catalogue lines in B7–B12 to a third, keeping one roll-call per book where the litany *is* the point (the dead, the Notes). Rest the opponent-is-right beat and the name-closer entirely.

---

## 6. Rework priority list

The order is value to a reader per hour of editing. "Edit" means a sentence-level change listed above.

1. **Book Twelve: scale and the guns argument (S01, S14, S15, S16, S17; E01, E02, E03).** It is the newest book, the reader's complaint is sharpest here, and the edits are numeric with no plot change. Then the "very", "was quiet" and catalogue pass (§5). About 25 edits plus the tic pass.
2. **Book Eleven: the Sallow line (S13, S12 by echo, E01, E02, E14) and C12, C17.** This sets up B12's front; raise the garrison and put in the machinery. About 12 edits plus the tic pass ("was quiet" 35).
3. **Book Seven: Kyn's death scene (C41) and the Navy dead (S07, S04).** One word ("both" → "one") fixes the series' worst visible slip in a climactic scene. Then C44 (year compression) and C58.
4. **Book Eight: the Hollin's World command (S08, S09) and C42, C46, C48, C55.** Raising the war council's scale is two lines. The rest are one-word fixes.
5. **Book Ten: Wrenn's record (C01), the patriarch's years (C06), Szeras's face (C04), Kellmark's numbers (S12).** C01 is plot-breaking for the series' main human protagonist of B10–B12.
6. **Book Nine: the timeline and genealogy cluster (C20–C25, C29, C40) and the T'au lifespan decision (C24/E08).** This is the densest knot of contradictions. C20 is plot-breaking. Decide the T'au lifespan first, because it changes C24 and C25. Then S10 and S11.
7. **Book Six: Cassen Hive and the *Conviction* (S05, S06), Hest's pyramid line (S02, E03), C43, C47, C50–C53.**
8. **Books Two to Five: number drift (C61–C78), the tithe (C66/S21), Orks (C64/S19), the physics (E05, E06).** These are many small edits. They are early, so readers meet them first.
9. **Book One: C79–C87, E04 and S03's one sentence.** Book One is the longest and was revised least; the slips are small.
10. **The bible:** mark §1's resolved items, fix the ledger's "Sisters never appear" (E10), and record the scale standards of §3b as a rule for Book Thirteen.

**Top five single fixes, if only five are done:** (1) S14, the Telmarch rifles ×100, B12 c13 and c16; (2) S01, the Administratum's 40,000 clerks → hundreds of millions, B12 c3 and c16; (3) C41, Kyn's spear "in both hands", B7 c14; (4) S13 and E01, the Sallow line garrison and machinery, B11 c5; (5) C01, Wrenn's four worlds against nineteen, B10 c8.

---

**What I did not verify.** Items marked [D] were not re-grepped: about 55 of the 89 contradiction rows, mostly in B1–B8 and the B9 genealogy. Three items could not be found by grep and may already be fixed: C07 (B10 c11 Tawy), C19 (Imotekh "in court") and C61 (Solace's "sixty-one" in B5). Every [C] canon claim (Lunar-class crews, T'au lifespan, hive and Terra populations, GSV sizes, agri-world mechanisation, Waaagh! sizes) is from memory and should be checked against a source before an edit relies on it. The catalogue-line count is a heuristic. I did not read the books end to end; scale entries come from a keyword grep (327 hits read in full), so an undersized number phrased without those keywords may have been missed.

---

## Book Fourteen (added 2026-12-20, after the Book Fourteen digest)

Fixed in the text and artifact on 2026-12-20:
- c14: Penhallow's initials changed to "D. P.".
- c20: the duplicated docket sentence removed.
- c15 and c16: the raid dead now count the Kroot (339 Fire and Air caste plus 153 Kroot, 492 in all).
- c16: the teams now number four, one for each battery plus one held back.
- c3: eleven hundred floors, as in Book Thirteen; convoys on time for the 270th day running.
- c9: twenty thousand Orks, not thirty.
- c11: the *Litany*'s men had heard the Kin claim a factor's word could stop a gun; they had not seen one stopped.
- c15: two years of war across the gap, not forty.
- c17: the bypass takes nine minutes, as in Book Thirteen; the last courier came "that summer", without the crossing season.
- c4: Úlfa's key was grown eleven weeks before the Drift, which puts it in late spring.
- c18: Ashlar's third-hall visit moved to spring.
- c20: Thrain is the borrowed Arkanyst.

Still open:
- **B14-1.** Szeras leaves in summer and is home on "the fortieth day", yet the Null City sale comes after the Fane re-key news of about the 90th of summer. It is tight but not impossible. The fix is to have the sale postponed, or to have Szeras wait in Null City.
- **B14-2.** Signy's Fane seal reaches Kav'yen "at the end of summer", only days after the Fane vote. The fix is to say the seal was cut before the vote.

## Book Fifteen (added 2026-12-21, at drafting)

Fixed before release (from an early read and two draft critics):
- c01: the re-keying moved to the summer of 409; the feedstock payment to the autumn of 408; the slate bought before the commission; Úlfa's arm damaged, not lost; the commission now lets the factor take orders for the Kindred's work.
- c03: Book Fourteen's petition wording ("We ask for honest guns"); the strip falls before the bosun's word.
- c05: Navigator Houses ended by the Navis court ruling (B6 c19), not by the Warp going quiet.
- c07, c08, c15: dates aligned to a seven-day week with Fridays on days 4, 11, 18, 25, 32, 39; the Night (38th) is a Thursday.
- c11, c18, c20: auction total, refit advance (2.6 units plus 0.4 from the teeth), the chancery releasing custody of the contents.
- c14: the lifter carries the gun on welded skids (the box plates stay on the beach); the airlock geometry.
- c20: the Fane is the sphere at the *Fair Measure*'s heart, not a rock gallery.

Still open:
- **Bible.** `book-14-digest.md` says thirty thousand Orks at Cayne; Book Fourteen's text says twenty thousand. Book Fifteen follows the text. The digest should be corrected.
- **B15-1.** The weights of the vault (11 t 4 cwt at the start, 10 t 6 cwt sold at the end, about 806 kg pledged, and Wurt's three tonnes) are not reconciled item by item.
- **B15-2.** Crisp's decision to shut the lower door rests on one false report from the Market; a reader may still find her timing hard to believe.
- **B15-3.** The Night's crowd ("three million") would take many hours to climb the stairs at twenty abreast; side stairs joining from other districts are implied, not shown.
