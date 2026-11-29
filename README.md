# Xiangbei · 向背

> BaZi tells you what kind of person you are. Xiangbei tells you what tier you can reach.
> A four-pillars method that judges **level only** — with a two-ledger backtest and a failure archive.

[中文说明](README.zh-CN.md)

---

## What makes this different

| Typical BaZi project | This one |
|---|---|
| Chart, personality, six dimensions, all at once | One tier judgement |
| Fix the structure, then the Useful God, then the luck | Read the luck first, infer the structure, verify against the natal chart |
| The more detailed the claim, the more accurate it feels | Every claim carries a falsification condition |
| Keep only the cases that matched | Failures are filed separately; originals are never rewritten |
| "Drawing on many schools" | Eight books, one per section; divine-killers score 0 |
| Anecdotes about famous people | A synthetic control pair, open to being refuted with real charts |

In one line: this repository does not answer *what kind of person you are*. It answers *what tier you can reach*.

## The problem it addresses

Two charts, both `正官格` — Officer as the month command, Wealth revealed at the hour, clean structure, no clashes. Classical texts describe both the same way: upright, suited to public office.

And then one becomes a department head, the other spends a career as a clerk — same city, same system, same evaluation standards.

The reading is not wrong. It is just **incomplete**: it answers *what you are*, never *what tier you reach*.

There is a line in the tradition that handles exactly this, and it is rarely treated as a standalone method: **禄马向背, the facing-or-turning-away of the chart's first luck pillar.**

The distinction is stated plainly in *Caiguan Ziping*:

> Whether a chart lives or dies depends on whether the Useful God's structure succeeds.
> How high it climbs depends on Xiangbei.

Form determines *whether*. Facing determines *how far*.

This repository only does the second.

## Three lines

Xiangbei, translated into operational language, reduces to three tracks a chart can attach to:

| Track | Ten God | What it monetizes | Typical form |
|---|---|---|---|
| **Platform** | Officer (官) | Positions granted by an organization | Civil service, corporate management, institutional hierarchy |
| **Credential** | Resource (印) | Qualifications, degrees, professional standing | Education, law, medicine, research, technical authority |
| **Market** | Wealth (财) | Direct exchange with demand | Business, sales, content, independent practice |

Every chart has an intended track, written into its Useful God. Whether it actually gets there is decided by the **fenjin line**.

## Three steps to the fenjin line

1. **List the luck pillars** from the month pillar, forward or backward per the year stem's polarity and gender.
2. **Discard the same-direction opening.** The opening luck pillars that share the month command's direction (up to two of them) are merely an extension of the month — they involve no choice of direction.
3. **Fix the line.** The first *different* direction the sequence turns into is the fenjin line. Facing the Useful God's direction = **向 (facing)**. Turning against or draining it = **背 (turning away)**.

The criterion is positional, not intuitive:

- Strong day master using Wealth → Wealth direction is facing
- Weak day master using Resource → Resource direction is facing
- Heavy Officer/Seven-Killings → the controlling-transforming direction is facing
- Heavy control → the Killings direction, or the "control-of-control" direction, is facing

## Four tiers

| Tier | Condition | Real-world reading |
|---|---|---|
| **A** | Facing, structure intact, no breach | The ceiling of that configuration: platform, authority, market pricing |
| **B** | Facing but impure; flaw with remedy | Upper-middle of the same track; stands, but ceiling visible |
| **C** | Turning away; demoted to "using X as Useful God" | Mid-level execution, specialist role, stable but not steering |
| **D** | Turning away with hostile luck and no remedy | Repeated track-switching; capability permanently mismatched to position |

These are **path-efficiency ratings**, not verdicts. Same ability, wrong line, lower realization.

## Reverse use: read the luck first

Conventional order: fix the structure → choose the Useful God → read the luck pillars.
This method permits the reverse: **read where the first luck pillar attaches, infer which structure the chart should be read as, then verify against the natal chart.**

*Yongshen Jingyi* calls it 逆用心法. In practice it is faster and less self-deceiving — because the luck pillar is an event, and the structure is an interpretation. Constraining interpretation with events beats predicting events with interpretation.

## Two ledgers

The hardest thing about this field is that nothing can ever be wrong — everything can be rationalized after the fact. Two ledgers pin it down:

- **Tier ledger** — one falsifiable sentence about the chart's ceiling.
- **Event ledger** — year, domain, form: what actually verified or refuted it.

Plus a **failure archive**: refuted readings are appended, never rewritten. The original conclusion stays. The archive carries equal weight with the method text — the body says what to do, the archive says where it went wrong.

This accounting is adapted from the two-caliber statistics we use in trading review: declare the caliber before counting, so it cannot drift afterward; failed batches are filed separately and never folded into the hit rate.

## Eight books, one section each

The foundation is not "many schools consulted" — it is eight books from a private library: the six Ling Xueyi volumes (*Caiguan Ziping*, *Geju Zhenzhuan*, *Yongshen Jingyi*, *Liuqin Aojue*, *Shensha Zhiyao*, *Shuzao Fengping*), plus *Mingli Tanyuan* (Yuan Shushan) and *Bazi Yingyong Jingyanxue* (Qin Lunshi).

Each stage of the method is assigned to one book. Disagreements from other books are recorded, not scored. Divine-killers (神煞) carry **0 out of 100** in the tier weighting — because they cannot be verified.

The full division of labour, how disagreements are handled, and **which commonly-cited books are not in the library and are therefore never pretended to be read**, are in [`docs/07-典籍与取用.md`](docs/07-典籍与取用.md).

## Repository map

| Path | Content |
|---|---|
| [`docs/01-层次缺席.md`](docs/01-层次缺席.md) | Why conventional readings stop at *what*, never reach *how far* |
| [`docs/02-三条线.md`](docs/02-三条线.md) | Platform / Credential / Market: translating the Useful God into a decidable track |
| [`docs/03-分金三步.md`](docs/03-分金三步.md) | The three-step fenjin procedure, with direction-to-preference mapping |
| [`docs/04-逆用.md`](docs/04-逆用.md) | Reverse use: procedure and its risks |
| [`docs/05-双账与反例库.md`](docs/05-双账与反例库.md) | Tier ledger, event ledger, failure archive, tier criteria |
| [`docs/06-边界.md`](docs/06-边界.md) | What this does not do; privacy; restraint in claims |
| [`docs/07-典籍与取用.md`](docs/07-典籍与取用.md) | Division of labour across eight books; disagreements; books not held |
| [`prompts/01-层次判定.md`](prompts/01-层次判定.md) | Main prompt — tier judgement only, no eight-dimension spread |
| [`prompts/02-反例归档.md`](prompts/02-反例归档.md) | Attribution workflow after a reading is refuted |
| [`templates/输入表.md`](templates/输入表.md) | Minimum input required to cast a chart |
| [`templates/层次账.csv`](templates/层次账.csv) | Ledger format for tiers and events |
| [`examples/对照组.md`](examples/对照组.md) | Two Officer-structure charts side by side: one facing, one turning away |

## Quick start

1. Fill in [`templates/输入表.md`](templates/输入表.md). Longitude and time source are mandatory — both decide whether the fenjin line is right.
2. Copy [`prompts/01-层次判定.md`](prompts/01-层次判定.md) and append the input table.
3. Accept exactly one kind of output: **which track, which tier, where it gets stuck.** If the model starts describing personality, stop it.
4. Record it in [`templates/层次账.csv`](templates/层次账.csv) and backfill every few years.
5. If refuted, run [`prompts/02-反例归档.md`](prompts/02-反例归档.md). Do not rewrite the original.

## What this is not

- Not personality analysis. Personality is a by-product, never the deliverable.
- Not fate prediction. Tiers rate path efficiency, not outcomes.
- Not a substitute for career counselling, medical, legal, or investment advice.
- No "this year will bring X" pronouncements. Events verify tier judgements; they are never used to create expectation.

## Sources and citation boundary

The foundation is eight books from a private library, each assigned to one stage:

- Six Ling Xueyi volumes: *Caiguan Ziping* (facing/turning away, fenjin), *Geju Zhenzhuan* (structure formation and breach), *Yongshen Jingyi* (reverse use, Useful God selection), *Liuqin Aojue* (palace-star co-reading, boundary only), *Shensha Zhiyao* (corroboration, not scored), *Shuzao Fengping* (tier judgement for female charts)
- *Mingli Tanyuan* (Yuan Shushan, eight volumes) — base text for chart casting, strength, and suitability
- *Bazi Yingyong Jingyanxue* (Qin Lunshi) — operational criteria for rooting and strength

**Not held**: *Yuanhai Ziping*, *Ziping Zhenquan*, *Ditian Sui*, *Qiongtong Baojian*, *Sanming Tonghui*, *Shenfeng Tongkao*, *Qianli Minggao*, *Guolao Xingzong*, *Xieji Bianfang Shu*. They appear only as citations inside *Mingli Tanyuan*; this project does not quote them line by line and makes no "as the book says" claims. See [`docs/07-典籍与取用.md`](docs/07-典籍与取用.md).

## Disclaimer

Traditional-culture research and tooling. All output is inference inside a symbolic system. It is not a prediction promise, medical advice, investment advice, legal advice, or a basis for career decisions.

Astrology cannot foresee specific events and should not replace personal judgement.

## License

Docs and prompts: [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Commercial use requires separate permission.
