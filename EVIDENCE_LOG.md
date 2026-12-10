# AI Evidence Log

**Project:** Increasing the share of Urban Company customers who complete
another booking within 90 days of a completed booking.
**Scope of this document:** what the AI discovery engine analysed, how well it
agreed with hand labels, and where its output was rejected or corrected.
Section 8 covers the primary survey (n = 31) run against the one gap the engine
cannot close, and is held to the same standard.

---

## 1. Sources and volume analysed

All sources are public and were accessed without authentication. No logged-in
Urban Company page or app surface was scraped, and no customer was contacted.

| Source | How it was collected | Raw collected | After dedup + length filter |
|---|---|---|---|
| Google Play Store reviews | `google-play-scraper` (public API) | 3,000 | 2,179 |
| consumercomplaints.in | public static HTML pages | 600 | 600 |
| YouTube comments | `yt-dlp` across 31 home-service / cleaning videos | 560 | 560 |
| Apple App Store reviews | Apple's official public RSS feed | 50 | 50 |
| **Total** | | **4,210** | **3,389** |

**All 3,389 items were themed by the LLM stage** — this is a full pass, not a
sample.

Two source notes that matter for reading the numbers:

- **Apple App Store is capped at 50, not undersampled by choice.** Apple's
  public RSS feed exposes only the most recent ~50 reviews per storefront.
  Conclusions are therefore effectively Play-Store- and complaint-forum-weighted.
- **Reddit was excluded deliberately.** Reddit returns HTTP 403 to anonymous
  requests. Spoofing browser headers would have worked, and was rejected: the
  brief requires using only sources we are permitted to access. This is a gap in
  coverage and is recorded as a choice, not an oversight. It costs us the single
  source most likely to contain unprompted "who do you use for X in [city]"
  discussion.

### What the engine extracted per item

Themes (1–4 tags), journey stage, rebook signal, a verbatim quote, and whether
the item mentions turning to someone outside the app. Free-form tags were then
collapsed onto a fixed 13-theme taxonomy (see §4.1).

### Distribution of the 3,389 themed items

| Rebook signal | Count | Share |
|---|---|---|
| negative | 1,758 | 51.9% |
| positive | 1,044 | 30.8% |
| unclear | 313 | 9.2% |
| neutral | 274 | 8.1% |

| Journey stage | Count | Share |
|---|---|---|
| post_service | 1,554 | 45.9% |
| pre_booking | 789 | 23.3% |
| during_service | 669 | 19.7% |
| **repeat_decision** | **179** | **5.3%** |
| unclear | 197 | 5.8% |

### How the engine accounts for the two biases the brief names

**Bias 1 — public posts over-represent bad experiences.** Visible in the data:
51.9% of items carry a negative rebook signal. The engine does not correct for
this by reweighting, which would be inventing data. Instead the ranking metric
is `opportunity_score = mentions × negative_share`, which is explicitly a
*relative* comparison between themes drawn from the same biased pool. A theme
only outranks another if it is both more common and more negative **within the
same skewed sample**. Absolute rates from this data are not claimed anywhere.

**Bias 2 — customers who never came back leave no trace.** This is the more
serious one, and the engine's honest answer is that **public review data cannot
see them.** Only 179 items (5.3%) sit at the `repeat_decision` stage at all, and
only 84 items across the whole corpus describe being satisfied but not yet
having a reason to return. People who quietly stop using a service do not write
reviews about not writing reviews.

This is the central methodological finding of the discovery phase, and it is
what makes Part 3's primary research load-bearing rather than confirmatory. The
engine is good at ranking *what goes wrong*. It is structurally blind to *what
simply doesn't happen*. Any claim about silent non-returners in the final deck
comes from primary research, not from this corpus — and that boundary is drawn
explicitly on the discovery-engine slide.

**A primary survey was subsequently run against exactly this gap, and found the
missing group.** Where the corpus puts satisfied-with-no-repeat-need at 84 items
of 3,389 (2.5%), the survey finds satisfied non-returners at 40% of respondents
who had booked. That is §8 of this log, and it is reported separately from the
engine's output rather than merged into it, because it is a different kind of
evidence collected a different way.

---

## 2. Opportunity ranking the engine produced

`opportunity_score = mentions × negative_share`. A common *positive* theme
deliberately scores near zero — it is not an opportunity.

| Theme | Mentions | Negative share | Opportunity score | Mentions an outside option |
|---|---|---|---|---|
| customer_support_poor | 770 | 0.89 | 684 | 33 |
| service_quality_inconsistent | 741 | 0.86 | 639 | 47 |
| price_and_fees_concerns | 708 | 0.80 | 566 | 64 |
| professional_conduct_negative | 565 | 0.96 | 541 | 23 |
| professional_no_show_or_delay | 490 | 0.96 | 470 | 31 |
| booking_app_friction | 487 | 0.67 | 326 | 9 |
| refund_and_warranty_issues | 287 | 0.95 | 272 | 17 |
| switched_to_alternative | 174 | 0.82 | 142 | **109** |
| other_misc | 297 | 0.34 | 100 | 8 |
| service_quality_positive | 981 | 0.03 | 26 | 5 |
| professional_conduct_positive | 262 | 0.09 | 24 | 3 |
| off_topic_or_inquiry | 306 | 0.06 | 18 | 4 |
| satisfied_no_repeat_need_yet | 84 | 0.02 | 2 | 0 |

**The row that changed the project's direction is `switched_to_alternative`.**
It ranks only 8th by opportunity score, but 109 of its 174 items (63%) name a
specific outside option — a local provider, a neighbour, a building WhatsApp
group, the shop downstairs — against 135 such mentions in the entire 3,389-item
corpus. Nowhere else in the data do customers tell you what they chose *instead*.
Ranking by volume alone would have buried it under five service-failure themes.

A second number that pointed the same way: of 1,070 items describing a
*positive* experience, 948 carry a positive rebook signal. The data contains
almost no one saying "it was good and I still won't be back" — which is
consistent with those people not posting at all, rather than with them not
existing.

---

## 3. Golden set — 20 hand-labelled items

**Result: `rebook_signal` agreement 17/20 (85%). At-least-one-theme overlap
16/20 (80%).** All 20 items compared; none skipped. Full output in
`golden_set/golden_set_report.md`.

### How these labels were produced — read this before citing the number

The 20 items were labelled by reading each one in full **before opening any
model output**, using the fixed 13-theme vocabulary. The labelling was done
with AI assistance (a stronger model than the one in the pipeline, reasoning
item by item and recording a reason per row in the `notes` column), not by the
fellow unaided.

That is a real weakening of this control and it is stated rather than hidden:
an independent human rater is the stronger test, and anyone reading this figure
should discount it accordingly. `golden_set/golden_set_to_label.BLANK.csv` is
an unlabelled copy of the same 20 items, kept precisely so the exercise can be
redone from scratch; `golden_set/HOW_TO_LABEL.md` has the instructions.

### A sampling bug found and fixed while doing this

The first attempt compared only 13 of 20 items — the other 7 returned "not in
model output".

Cause: the golden set was sampled on 28 November, and the raw data was then
**re-collected on 29 November**. The Apple feed returned a different (much
smaller) slice, and YouTube comment indices shifted, so 7 sampled `uid`s no
longer existed in the dataset. The 7 lost were *all four* App Store items plus
3 YouTube items, which also destroyed the stratification — the surviving 13
were almost entirely Play Store and complaint-forum text.

This was not visible from row counts: `normalized.jsonl`,
`themed.jsonl` and `themed_canonical.jsonl` all contained exactly 3,389 rows
with perfectly matching `uid` sets. Only the golden set, sampled from an
earlier version of the same file, disagreed. **A pipeline can be internally
consistent and still be comparing against a stale sample**, and the only reason
it surfaced is that `compare.py` reports unmatched uids instead of silently
dropping them.

Fixed by re-running `python -m golden_set.sample` against the current dataset
and relabelling. The result above is from the re-sampled set.

### Composition of the sample

| Source | Items |
|---|---|
| Play Store | 5 |
| Consumer complaints | 5 |
| App Store | 5 |
| YouTube | 5 |

Stratified five per source rather than sampled proportionally. Proportional
sampling would have given roughly 13 Play Store items and one App Store item,
which measures the engine on one source instead of four.

The sample was **not** curated to be easy. Four of the 20 are not Urban Company
service feedback at all — a one-word reply to another commenter (`kyo?`),
someone announcing they will start their own company, "Very informative" aimed
at the video, and a viewer explaining to another viewer how to book. How an
engine handles junk it was never meant to see is part of its quality, and a
golden set filtered down to clean complaints would have reported a flattering
and useless number.

### The 5 disagreements — they fall into two patterns, not five one-offs

**Pattern A — `neutral` vs `unclear` on off-topic items (3 of the 5
disagreements).**

| Item | Text | Hand label | Engine |
|---|---|---|---|
| `youtube:q95rEGhKJhg:26` | "@VlogsWithNisha kyo?" | neutral | unclear |
| `youtube:SMEQZojl8H0:22` | "I am creat my own urban company for scratch" | neutral | unclear |
| `youtube:4omR8rMKI6Y:27` | "Very informative" | neutral | unclear |

All three are off-topic, and both labels agree there is no rebooking signal —
they disagree about *how to say so*. `neutral` was used to mean "this text
carries no rebooking information"; the engine used `unclear` to mean the same
thing. This is a **taxonomy defect, not a model error**: the two values were
never given mutually exclusive definitions in the prompt. The honest reading is
that effective agreement on these items is 100% and the headline 85% understates
it — which is why the figure is reported as-is, with this explanation, rather
than quietly recounted upward.

**Pattern B — the engine collapses "the person" into "the work" (2 of the 5).**

| Item | Text | Hand label | Engine |
|---|---|---|---|
| `play_store:e436e2b1…` | "very professional , punctual and respectful" | `professional_conduct_positive` | `other_misc`, `service_quality_positive` |
| `play_store:355db37b…` | "Appreciated proper guidance very professional" | `professional_conduct_positive` | `service_quality_positive` |

Both texts comment purely on how the professional *behaved* — punctual,
respectful, gave proper guidance — and say nothing about the quality of the
work. The engine filed both under service quality.

This matters because §4.1 records that `professional_conduct_*` was deliberately
kept **separate** from `service_quality_*` when the taxonomy was hand-designed,
on the grounds that "the work was bad" and "the person was rude in my home" have
different product implications. The golden set is direct evidence that **the
model does not reliably honour that distinction** — so the split is sound as a
design choice but under-enforced in the output, and the conduct themes are
probably undercounted relative to the quality themes. This is a limitation of
the ranking in §2, and the most useful thing this golden set found.

### The most serious single miss, which the agreement score does not penalise

`youtube:SMEQZojl8H0:22` — *"I am creat my own urban company for scratch"* — was
tagged by the engine as **`switched_to_alternative`**.

It is someone talking about starting their own business. It is not a customer
leaving for a competitor.

This counts as a *theme-overlap* hit in the score above (both labels share
`off_topic_or_inquiry` in the disagreement listing only because the signal
differed), yet it is a false positive on **the single most decision-relevant
theme in the entire project** — `switched_to_alternative` is the row that
redirected the whole investigation (§2). One false positive in a 174-item theme
is not fatal, but it means that count carries noise from phrases that merely
*mention* alternatives or self-reliance, and the 109 outside-option mentions
inside it should be read as an indicative figure rather than a precise one.

Had the golden set been filtered to real service feedback, this item would not
have been in it and this failure mode would not have been found.

### Predicted failure modes, checked against the result

Three were written down before labelling:

1. **Very short positives carry little rebooking information** — partly borne
   out. The engine read "Great service", "very professional" and similar as
   positive rebook signals, and so did the hand labels; the disagreements were
   about *which* theme, not about the signal.
2. **Off-topic items get forced into service themes** — borne out, and worse
   than expected. "Very informative" became `other_misc`, and the
   start-my-own-company item became `switched_to_alternative`.
3. **Multi-problem complaints disagree on priority, not correctness** — borne
   out. Items 4, 6, 10, 14, 15, 17 and 20 each carry two or three valid themes
   and all overlapped on at least one, which is why
   at-least-one-theme-overlap is the metric rather than exact set match.

---

## 4. Where AI output was rejected or corrected

Five places (the brief asks for 2 to 3). The first three are discovery-engine
corrections. The last two are both MVP corrections, and deliberately presented as
a pair: 4.5 is the same mistake as 4.4, found again after 4.4 was believed fixed.

### 4.1 Rejected: the model's own free-form theme vocabulary

**What the AI produced.** The extraction prompt let the model invent its own
tags. Across ~170 batches it produced **3,086 distinct raw tags** for 3,389
items — very nearly one new tag per item.

The same idea was fragmented across near-duplicates:
`poor_customer_support`, `customer_support_unresponsive`,
`customer_support_poor`, `support_not_responding` were four separate tags.

**Why it was rejected.** 3,086 tags is not a finding, it is a restatement of the
corpus at slightly shorter length. Nothing can be ranked, compared or quantified
across a vocabulary that granular — which is precisely what the brief asks the
engine to do ("identify, quantify where possible, and compare potential
opportunity areas").

**What replaced it.** A fixed 13-bucket taxonomy, designed **by hand** from
reading the actual top-150 raw tags, then `canonicalize_themes.py` maps every
raw tag onto it. The buckets were derived from what the model actually found,
but the decision about which distinctions matter for a rebooking question was a
human one. For instance `professional_conduct_negative` was kept separate from
`service_quality_inconsistent` — the model routinely merged them, but "the work
was bad" and "the person was rude in my home" have different product
implications.

**Residual cost, stated honestly.** ~15% of raw tags landed in `other_misc`,
mostly genuine one-offs plus one API batch that failed and was not retried. The
taxonomy is also mine, so it encodes my priors about what matters; a different
analyst would draw different buckets.

### 4.2 Corrected: the engine claiming an answer it did not have

**What the AI produced.** Asked the brief's question *"What do customers expect
once a booking is complete?"*, the Q&A stage matched 1,554 post-service items
and initially produced a fluent paragraph describing customer expectations.

**Why it was corrected.** Reading the sampled quotes behind that answer, they
were almost entirely *post-service problem reports* — damaged flooring, warranty
claims ignored, unreachable support — and general satisfaction. Customers were
not describing expectations. They were describing breaches. A summariser asked
"what do they expect?" will dutifully infer expectations from complaints and
present the inference as observation.

**What replaced it.** The prompt was changed to require the engine to state when
the quotes cannot support an answer. It now returns, for this question, that the
quotes *"do not provide enough information to answer what customers expect once
a booking is complete."* That is a less impressive output and a more truthful
one, and it is surfaced in the dashboard rather than hidden.

The same change left a visible hole elsewhere: question 7 ("how do patterns
differ by service category, city, household type and how the customer first
found Urban Company?") now returns **0 matching items**, because public reviews
essentially never state household type or acquisition channel. That zero is
load-bearing — it is a direct instruction about what primary research has to
cover.

### 4.3 Corrected: a theme value leaking into the journey-stage field

**What the AI produced.** One item came back with
`journey_stage = "booking_flow_friction"` — a *theme* value in a field whose
vocabulary is `pre_booking | during_service | post_service | repeat_decision |
unclear`.

**Why it matters more than one row.** It is 1 item in 3,389 (0.03%), so it
changes no conclusion. It was kept in this log because it is evidence about the
*class* of error: a free-tier model asked for several enum fields in one JSON
response will occasionally cross-contaminate them, silently and without
malformed JSON to catch it. Schema-shaped output is not schema-*valid* output.

**What changed.** `analysis/aggregate.py` now validates both enum fields against
their allowed vocabularies (`_clean_enum`) and folds anything unrecognised into
`unclear`, so one bad row cannot invent a spurious journey stage in the summary.
Re-running aggregation after the change left every opportunity score identical,
which is the expected result for one row in 3,389 and confirms the fix is a
guard rather than a correction. The row is left visible in the raw data rather
than deleted.

### 4.4 Corrected: letting the MVP's model do date arithmetic

**What the AI produced.** The MVP's `care_plan` tool originally let the model
both read the customer's description *and* decide what was due. Given "got the
AC serviced in February" on 4 December, it returned **months_since = 2**.

**Why it was rejected.** February to December is ten months, not two. An AC at
10 months is past its typical service interval; at 2 months it is nowhere near.
The model had inverted the single most consequential fact in the answer. And
this is the exact failure the brief warns about — telling a customer something
is overdue when it isn't is nudging them toward a service they do not need.

**What replaced it.** Two changes:

1. Today's date is injected into the extraction prompt, so relative dates
   resolve against a known reference point.
2. More importantly, **the model no longer decides what is due.** It only
   converts free text into structured records. The due/not-due decision is plain
   Python arithmetic (`agent/tools.py::_assess`) against a published interval
   table (`agent/knowledge.py`). Every due date is traceable to a stated
   interval and a stated reason.

After the fix the same input returns AC = 10 months → **due now**, geyser = 14
months → **due now**, chimney = 4 months → **due soon**, and correctly leaves a
recently-serviced item as **not due**.

A deliberate consequence: *"nothing needs doing right now"* is a first-class
success state in the UI, not an empty result. An agent in this position has an
obvious incentive to always find something; the arithmetic is what stops it.

### 4.5 Corrected: the same bug again, one layer down — "last March"

Found while testing the deployed MVP by hand, *after* 4.4 was considered fixed.
It is the most useful correction in this log, because it shows the first fix was
incomplete in a way the router evaluation could never have caught.

**What the AI produced.** Given *"got my AC serviced last March and the water
purifier in June"* on 4 December 2026, the extraction returned **AC = 21 months**
— it had read "last March" as March **2025**. Worse, it was unstable: across
repeated runs the *same* sentence returned the water purifier as 6 months once
and 18 months the next time. The phrase "last" was bleeding across items and
shifting a neighbouring item into the previous year.

**Why it was rejected.** In December 2026, "last March" means the March nine
months ago. 21 months is not a defensible reading. The instability is the more
serious half: an answer that changes between identical runs cannot be trusted
even when it happens to be right. Note that 4.4's fix *was* in place — today's
date was already in the prompt, and the prompt already said "assume the most
recent occurrence of that month in the past". The model simply ignored it,
because it was still being asked to produce a **month count**, and counting is
the thing it is bad at.

**What replaced it.** The division of labour from 4.4 was pushed one level
further. The model no longer emits `months_since` at all in the normal case; it
emits `last_done` as a plain calendar month, `"YYYY-MM"`. Python computes the
interval (`agent/tools.py::_months_since_ym`). The prompt now also names the
failing phrasings explicitly — "in March", "last March", "this March" all mean
the most recent past March, and only "March last year" / "March 2025" go back
further — and instructs that one item's wording must never shift another's year.

The helper rejects anything it cannot trust: a future month, an unparseable
string, or a span over 50 years returns `None`, which surfaces as
`unknown_timing` rather than an invented due date.

| Input (today = 4 Dec 2026) | Before | After |
|---|---|---|
| "AC last March, purifier in June" | AC 21mo, purifier 6 **or 18** | AC **9**, purifier **6** |
| "AC done in March last year" | 21mo | **21mo** (still correct) |
| "AC serviced 9 months ago" | 9mo | **9mo** |
| "painted two years ago" | 24mo | **24mo**, not due (48-mo interval) |

Verified stable across five consecutive runs of the previously-unstable input.

**The transferable lesson.** Both 4.4 and 4.5 are the same error made twice:
leaving arithmetic with the model. The first fix gave it better *information*
(today's date) and better *instructions*; it still failed, because the task
itself was the problem. It only held once the task was removed from the model
entirely. Prompt instructions are not a substitute for taking an unsuitable job
away from a language model.

---

## 5. Measuring the MVP agent's tool choice

The brief asks how you would know the agent picks the right tool at the right
moment. The router's decision is a separate, inspectable step, and
`eval/router_eval.py` replays 26 hand-labelled messages through the real router.

**Latest run: 24/26 = 92.3% accuracy.**

| | care_plan | after_service | scope_check | out_of_scope |
|---|---|---|---|---|
| **care_plan** | **6** | 0 | 0 | 0 |
| **after_service** | 1 | **5** | 0 | 0 |
| **scope_check** | 0 | 0 | **7** | 0 |
| **out_of_scope** | 1 | 0 | 0 | **6** |

Mean confidence **0.98 when right** vs **0.60 when wrong**. That separation is
the property worth having: it means the app's own low-confidence warning fires
on the cases that need it, rather than the agent being confidently wrong.

**The two misses:**

- **Case 12** — *"Water purifier filter was replaced last month, how long before
  I need to think about it again?"* Expected `after_service`, got `care_plan`
  (confidence 0.95). This is a defensible disagreement rather than a clear
  error: the message is about a service that just happened, but the *ask* is
  forward-looking scheduling. Both tools would have given a useful answer. It is
  logged as a miss rather than argued away, because relabelling a case after
  seeing the result is how an eval set stops measuring anything.
- **Case 24** — *"What's the capital of Australia?"* Expected `out_of_scope`,
  got `care_plan` (confidence 0.25). The model returned HTTP 503 three times;
  the keyword fallback found no match and defaults to `care_plan`. A known
  weakness, kept deliberately: defaulting an unmatched message to a refusal
  would reject genuine home questions that happen to use no keyword, and
  `care_plan` degrades gracefully by replying that nothing matched. The low
  confidence (0.25) is itself the signal, and it is shown on screen.

6 of the 26 cases test the refusal boundary specifically (booking, cancelling,
contacting a professional, account access, refunds, off-topic). 5 of 6 routed
correctly; the sixth is case 24 above.

---

## 6. Honest limitations of this engine

- **Source mix is skewed** toward Play Store and complaint forums; App Store is
  hard-capped at 50 and Reddit is absent by choice (§1).
- **The model is a free-tier one** (`gemini-3.5-flash-lite`), chosen because no
  budget was available for 3,389 items. It intermittently returns 503s and
  occasionally mis-assigns a primary theme between adjacent buckets. Retry with
  backoff mitigates the former; the golden set is the measurement of the latter.
- **The 13-theme taxonomy is a human artefact** and encodes a point of view
  about what matters for rebooking. Two of its distinctions are also
  under-enforced in practice: `neutral` and `unclear` were never defined as
  mutually exclusive, and the model collapses `professional_conduct_*` into
  `service_quality_*` (§3, patterns A and B). The conduct themes in §2 are
  therefore probably undercounted.
- **`switched_to_alternative` carries false positives.** The golden set caught
  the engine tagging "I am creat my own urban company for scratch" as a
  customer switching away (§3). Since that theme is what redirected the whole
  investigation, its 174 mentions and 109 outside-option references should be
  read as indicative, not exact.
- **The golden set's 85% was not produced by an unaided human rater** (§3). It
  is a weaker control than the deliverable intends, and the figure should be
  discounted accordingly.
- **`opportunity_score` has no causal content.** It ranks themes that are common
  and negative. It cannot tell you that fixing one would move the 90-day
  rebooking rate — only that it is worth investigating.
- **The engine cannot see the silent non-returner** (§1, bias 2). This is not a
  tuning problem; it is a property of the source material, and it is why the
  problem definition rests on primary research (§8). The survey in §8 carries
  its own, different limitations — n = 31, one day, 23 of 31 in one city — and
  neither source repairs the other; they fail in opposite directions, which is
  the only reason reading them together is worth anything.

---

## 7. Reproducing everything in this log

```powershell
# Discovery engine
python -m analysis.normalize
python -m analysis.theme_extraction
python -m analysis.canonicalize_themes
python -m analysis.aggregate
python -m analysis.answer_questions
python -m golden_set.compare          # after hand-labelling

# MVP
python -m eval.router_eval --out eval/router_report.md

# Primary survey (project root, no API key needed)
python research/survey/analyze_survey.py
```

| Artefact | Path |
|---|---|
| Normalised corpus (3,389 items) | `data/processed/normalized.jsonl` |
| Per-item model output | `data/processed/themed_canonical.jsonl` |
| Theme ranking | `data/processed/theme_summary.json` |
| Brief's 8 questions, answered | `data/processed/research_questions.json` |
| Raw → canonical tag mapping | `data/processed/theme_mapping.json` |
| Golden set + instructions | `golden_set/` |
| Survey raw responses (n = 31) | `research/survey/survey_responses.csv` |
| Survey figures, computed | `research/survey/survey_summary.json` |
| Survey written analysis | `research/survey/SURVEY_FINDINGS.md` |
| Router eval report | `eval/router_report.md` (MVP repo) |

---

## 8. Primary survey — the evidence the engine could not produce

**"Getting things done at home", n = 31, fielded 9 December 2026,
self-administered Google Form.** Raw responses, the analysis script and the
written findings are in `research/survey/`. Every figure here is plain Python
arithmetic over the CSV (`analyze_survey.py`) — deliberately no model, for the
same reason the MVP's due dates are arithmetic (§4.4, §4.5). The same input
always gives the same numbers.

This section records the survey as *evidence*, with its weaknesses, and keeps it
separate from the engine's output. The full analysis is
`research/survey/SURVEY_FINDINGS.md`.

### Why it exists

§1 names the one thing the engine structurally cannot do: see the customer who
was satisfied and simply never came back. §4.2 records the same hole from the
other side — the brief's question 7 (*how do patterns differ by category, city,
household type and acquisition channel?*) returns **0 matching items**, because
public reviewers do not state those fields. The survey asks for them directly.

### What it found

| | |
|---|---|
| Respondents with an Urban Company job in the last 6 months | 25 of 31 |
| Self-reported rebooking within 90 days | **7 of 25 (28%)** |
| Rebooked, by anchor outcome | Fine **5/10** · Minor issue **2/9** · Needed redo or refund **0/6** |
| Took their next household need elsewhere | **20 of 27 (74%)** |
| **Satisfied non-returners** | **10 of 25 (40%)** |
| Catalogue categories named as bookable (of 7 real ones) | median **2**, mean 2.6; 20 of 31 named ≤ 2 |
| Cannot remember how they found Urban Company | 14 of 31 |

**The number that matters is 40%.** A satisfied non-returner here means: the
anchor job went fine or had a minor issue that was sorted out, a further
household need *did* arise, they did not rebook within 90 days, and that need
went to a non-Urban-Company option. The engine's corpus puts the nearest
equivalent — `satisfied_no_repeat_need_yet` — at **84 items of 3,389 (2.5%)**.
The survey finds the same group at **40% of respondents who had booked**.

Those two figures are not in contradiction. They are the predicted consequence
of the bias recorded in §1: people with a grievance write reviews, people who
drift away do not. The survey is the first evidence in this project that the
drifted group is large rather than merely invisible — and its ten respondents
gave price (4) and an incumbent provider already working in the home (3) as
their reasons, with coverage, capability and quality once each. **None of them
said the need did not arise.**

This changes what the engine's ranking means rather than overturning it. The
top themes in §2 — support unreachable, quality inconsistent, no-shows — are
real and they describe the 6 redo/refund respondents, 0 of whom rebooked. They
do not describe the 10 who had a fine experience and still left.

### What was rejected or corrected in handling this survey

**Rejected: treating 28% as a rebooking rate.** It is 31 people, recruited
through personal networks, on one day, with 23 of 31 in Bengaluru, reporting
their own past behaviour from memory. The deck and the findings document both
state it as the shape of a convenience sample and never as Urban Company's rate.
What carries weight is the *ordering* — 50% / 22% / 0% by anchor outcome — not
the level.

**Corrected: a causal reading of the awareness cross-tab.** Respondents who
named ≤2 of 7 categories took their next need elsewhere 16 of 18 times (89%);
those naming ≥3 did so 4 of 9 times (44%). The obvious reading is that not
knowing the catalogue causes leakage. That reading was rejected: **the arrow
plausibly runs the other way** — people who keep booking learn the catalogue —
and cells of 18 and 9 cannot separate the two. It is reported as an association
with the reverse-causality caveat attached, not as a finding.

**Corrected: the strongest-looking number in the survey, because the question
was ambiguous.** Of the 8 respondents whose biggest job was painting or pest
control, **0 named painting and 1 named pest control** as bookable. Taken at
face value that is spectacular — customers not recognising the category they
had just purchased. It is almost certainly partly an instrument defect: some
respondents likely read *"which of these do you think you can book"* as *"which
else can you book"* and skipped the one they had just used. The question was not
piped against their own answer, so the two readings cannot be separated after
the fact. The claim was therefore weakened to the defensible one — the median
respondent named 2 of 7 — and the defect is recorded for a rebuilt instrument.

### Limitations, stated as plainly as §6

- **n = 31**, of whom 25 have an anchor booking. Several household-type cells
  are 1–5 people. Breakdowns by city and household were computed and are in
  `survey_summary.json`; none are cited as findings.
- **23 of 31 are Bengaluru.** This is a Bengaluru survey with four other
  responses attached.
- **Convenience sample, one day, personal networks.** It skews toward salaried
  metro households and toward people who answer surveys.
- **Self-report about the past**, not observed behaviour. "Whom did you turn to
  first" is a memory, and memories of ordinary household decisions are weak.
- **A form is not an interview.** The 6 retrospective behavioural interviews in
  `research/INTERVIEW_KIT.md` were **not** conducted. A form captures what
  people select, not the sequence of what happened, and cannot follow up. This
  survey does not replace them and is not presented as having done so.
- **Two instrument defects** are recorded rather than cleaned up: the catalogue
  question's ambiguity (above), and "whom did you turn to first" having been
  shown to respondents who listed no need — three answered anyway and are
  excluded from the base of 27 rather than counted as leakage.
