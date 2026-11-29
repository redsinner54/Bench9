<div align="center">
  <img src="docs/submission/hero.svg" alt="Bench 9 — the practical, before the practical" width="100%" />
</div>

<div align="center">

<a href="https://bench9-deploy-v09302.freebuff.site"><img alt="Play Bench 9" src="https://img.shields.io/badge/%E2%96%B6_PLAY_THE_RUN-bench9--deploy--v09302-a3231c?style=for-the-badge&labelColor=171310" /></a>
<img alt="Browser, no install" src="https://img.shields.io/badge/BROWSER-NO_INSTALL-2c5b5f?style=for-the-badge&labelColor=171310" />
<img alt="Fifteen steps, eight marks" src="https://img.shields.io/badge/15_STEPS-8_MARKS-ecb75c?style=for-the-badge&labelColor=171310" />

</div>

<br />

## · About

**Bench 9** is a playable CBSE Class XII chemistry practical. Not a quiz about a
practical — the practical itself, compressed into one sitting.

You are handed a bench, a shelf of apparatus and a question: *standardise the
given KMnO₄ solution against a standard oxalic acid solution.* Then you do it:
choose what to carry, rinse the right glass in the right liquid, fill a burette
until the meniscus sits on the mark, run a rough titre, then two concordant
ones, and write down what you actually saw.

There is **one bench, fifteen decisions, more than one way to get through it**,
and an examiner — a Lab Director who watches the run and speaks in the margins —
who only notices what he can see.

Fail a step and the run keeps going: you just carry the mistake forward, the way
you would in a real exam hall. The verdict card at the end is not a score, it is
a remark sheet.

<br />

<div align="center"><img src="docs/submission/dot-rule.svg" width="86%" alt="" /></div>

<br />

## · Inside the room

<div align="center">
<table>
<tr>
<td><img src="https://bench9-deploy-v09302.freebuff.site/art/title.jpg" width="280" alt="The lab window at night, lamp lit" /></td>
<td><img src="https://bench9-deploy-v09302.freebuff.site/art/bench2.jpg" width="280" alt="The bench, drawn in ink" /></td>
<td><img src="https://bench9-deploy-v09302.freebuff.site/art/shelf.jpg" width="280" alt="The reagent shelf" /></td>
</tr>
<tr>
<td align="center"><sub>THE WINDOW</sub></td>
<td align="center"><sub>THE BENCH</sub></td>
<td align="center"><sub>THE SHELF</sub></td>
</tr>
</table>
</div>

Everything above is drawn for this project — no stock plates. The bench is
where the run happens; the shelf is where a wrong choice costs you a mark.

<br />

## · The run, in fifteen steps

| # | Step | What it asks of you |
|:--:|:--|:--|
| 01 | **Shelf** | Pick the apparatus you'll actually need. Carrying the wrong thing is a mark. |
| 02 | **Spell** | Write the titre value the way the record wants it. |
| 03 | **Rinse** | Burette, pipette, flask — each one wants a different liquid. |
| 04 | **Fill** | Fill the burette and hold the gauge steady at the mark. |
| 05 | **Zero** | Read the meniscus, not the top of the liquid. |
| 06 | **Route** | Choose how the solution reaches the flask. |
| 07 | **Pipette** | Deliver exactly 20.00 mL — the hold gauge decides. |
| 08 | **Rinse flask** | The one rinse that changes the answer. |
| 09 | **Medium** | Acid, base or water in the conical flask. |
| 10 | **Warm** | Heat the flask through the reaction's own window. |
| 11 | **Rough** | The trial run — end point, not accuracy. |
| 12 | **Trial 1** | First concordant reading. |
| 13 | **Trial 2** | Second concordant reading. |
| 14 | **Precautions** | What you'd tell the next candidate. |
| 15 | **Record** | Strike the odd titre, average the concordant ones, write the mean. |

<br />

<div align="center"><img src="docs/submission/dot-rule.svg" width="86%" alt="" /></div>

<br />

## · What it's marked on

Eight marks, handed out the way a real examiner hands them out — silently, on
what was visible.

| Marks | Head |
|:--:|:--|
| **3** | Setup & apparatus |
| **2** | Reading & meniscus |
| **2** | Titration & concordance |
| **1** | Precautions |
| **—** | Viva, if the Director gets that far |

The outcome lands on a verdict card — *ruined*, *saved*, or *distinction* — with
the room drawn behind it and the remark written in the Director's hand.

<br />

<div align="center"><img src="docs/submission/bench.svg" width="100%" alt="Plate I — one bench: burette, flask, beaker, tubes, wash bottle" /></div>

<br />

<div align="center"><img src="docs/submission/dot-rule.svg" width="86%" alt="" /></div>

<br />

## · Prompts used

Bench 9 was built in a single continuous conversation with an AI coding agent
(Freebuff). Below is the prompt log, in the order the game was built.

**01 · The premise**

```text
Build a playable browser game of a CBSE Class 12 chemistry practical — the
volumetric analysis titration. Not a quiz: the student should actually do the
steps on the bench, carry their own mistakes forward, and be marked on what an
examiner could see.
```

**02 · The bench, physically**

```text
Give the bench real apparatus art — burette on a stand, conical flask, beaker,
pipette, wash bottle, reagent shelf — and make every step a physical gesture:
drag, hold, pour, read the meniscus.
```

**03 · Impossible-to-miss feedback**

```text
Use hold gauges instead of timers. A band shows the acceptable window, the fill
lets you release inside it, and the grader reacts to where you actually let go —
too early, in the band, too late — with the consequence in the glass, not a
tooltip.
```

**04 · The examiner**

```text
Add a Lab Director: an AI voice that reads the run and speaks in the margins —
a line before the step, a remark after it. If the model is unavailable, fall
back to a local briefing deck instead of breaking the run.
```

**05 · Art direction**

```text
Print palette on screen: ink, aged paper, oxide red, brass. Serif for the game,
mono for instruments, grain over everything. Dotted rules and registration
marks like a lab plate. It should feel like a paper practical exam that learned
to move.
```

**06 · The ending**

```md
End on a verdict card, not a scoreboard: outcome, eight marks broken into heads,
the remark, the room behind it — and the option to run it again differently.
```

<br />

<div align="center"><img src="docs/submission/dot-rule.svg" width="86%" alt="" /></div>

<br />

## · Credits

<table>
<tr><td width="34%"><b>Design & direction</b></td><td><a href="https://github.com/redsinner54">redsinner54</a> — premise, art direction, step design, playtesting</td></tr>
<tr><td><b>Built with</b></td><td><a href="https://freebuff.com">Freebuff</a> — the coding agent that wrote, drew and shipped it</td></tr>
<tr><td><b>Runtime</b></td><td>TypeScript · Bun · Zod · Cloudflare Workers (Freebuff Sites)</td></tr>
<tr><td><b>Scene art</b></td><td>Bench, shelf and bath plates; glassware; examiner and candidate portraits — made for this project</td></tr>
<tr><td><b>Type</b></td><td>System serif (Iowan / Palatino / Georgia) and system mono, so nothing loads late</td></tr>
<tr><td><b>Audio</b></td><td>In-game cues in <code>public/assets/music/</code> — third-party tracks; licensing/attribution to be confirmed before redistribution</td></tr>
<tr><td><b>Reference</b></td><td>CBSE Class XII Chemistry (043) practical syllabus, volumetric analysis</td></tr>
</table>

<br />

## · Demo video

<div align="center">

<!-- DEMO VIDEO — paste the link below, then delete this comment -->
<a href="#"><img src="https://img.shields.io/badge/%F0%9F%8E%AC_DEMO_VIDEO-coming_soon-8d7f6a?style=for-the-badge&labelColor=171310" alt="Demo video — link coming soon" /></a>

*Sixty seconds, one run: sign in → the bench → a hold gauge → the verdict card.*

</div>

<br />

<div align="center"><img src="docs/submission/dot-rule.svg" width="86%" alt="" /></div>

<br />

## · Run it locally

```bash
bun install
bun run build
BENCH9_PORT=3012 bun server.ts      # http://127.0.0.1:3012
```

Copy `.env.example` to `.env` and fill in:

| Variable | Purpose |
|:--|:--|
| `GEMINI_API_KEY` | The Lab Director's model key (server-side only) |
| `GEMINI_MODEL` | Model id, e.g. `gemini-3.5-flash` |
| `SESSION_SECRET` | ≥ 32 chars; signs the HttpOnly session cookie |

Without a key the Director runs on the local briefing deck — the game is fully
playable, he is just quieter.

<br />

<div align="center">
  <sub>· · ·</sub><br />
  <sub>Bench 9 · Chemistry 043 · <a href="https://bench9-deploy-v09302.freebuff.site">play the run</a></sub>
</div>
