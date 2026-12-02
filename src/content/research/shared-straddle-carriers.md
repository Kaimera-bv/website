---
title: "Fixed gangs or shared straddle carriers?"
finding: "Letting straddle carriers work for any crane adds 7–10% crane moves on quays of 1.6 to 3 km, with the same fleet. On a small terminal it changes nothing."
summary: "A simulation of terminals from 0.3 to 3.5 km of quay, comparing straddle carriers in fixed gangs with carriers shared between all cranes. Sharing gains nothing on a small quay, 7–10% on quays of 1.6 to 3 km and about 6% on the 3.5 km quay; a small penalty for changing crane keeps the gain with fewer crane changes."
date: 2026-12-02
topic: "Terminal simulation"
tags: ["Container terminal", "Straddle carriers", "Dispatching", "Pooling", "Discrete-event simulation"]
keyNumbers:
  - value: "+0.1%"
    label: "Moves from sharing carriers on a 0.3 km quay with 4 cranes"
  - value: "+7 to +10%"
    label: "Moves from sharing carriers on quays of 1.6 to 3.1 km, same fleet"
  - value: "50% → 37%"
    label: "Share of driving done empty, fixed gangs against shared carriers, 3.5 km quay"
  - value: "53 → 32"
    label: "Crane changes per carrier per shift on the 1.6 km quay, with a 60 s penalty for changing"
figure:
  src: "/research/shared-straddle-carriers/gcr-shared-carriers.png"
  alt: "Line chart of gross crane rate against terminal size, from 4 cranes on a 0.3 km quay to 44 cranes on 3.5 km, for three ways of dispatching the same fleet. All start near 31 moves per crane per hour. The two shared rules lie on top of each other and pull away from fixed gangs from 1.1 km of quay: on the 2.1 km quay 28.3 against 25.9, on the 3.5 km quay 21.9 and 21.7 against 20.6."
  caption: "Gross crane rate in an 8-hour shift, mean of 20 runs per point, 3.5 carriers per crane on average (gangs of 3 and 4 in turn). Idle carriers wait in a row beside a crane."
setup:
  - label: "Model"
    value: "terminal-sim, a discrete-event simulation of quay cranes, straddle carriers, buffer lanes and a stacked yard, with traffic between carriers"
  - label: "Shift"
    value: "8 hours, no breaks, more work on the vessel than fits, so no crane runs out of work"
  - label: "Terminal sizes"
    value: "A crane every 80 m: 0.3 km / 4 cranes, 0.7 / 8, 1.1 / 14, 1.6 / 20, 2.1 / 26, 2.6 / 32, 3.1 / 38, 3.5 km / 44 cranes"
  - label: "Yard"
    value: "3 blocks deep, widening with the quay. Export boxes stacked near their crane, discharged boxes near their next vessel's berth"
  - label: "Fleet"
    value: "3.5 straddle carriers per crane on average (gangs of 3 and 4 in turn); 4 buffer lanes under each crane. Idle carriers wait in a row beside a crane"
  - label: "Dispatching"
    value: "Fixed gangs; shared, any crane (all free carriers and open jobs matched for the least empty driving); shared with a home crane and a 60 s penalty for a job at another crane, at least 2 carriers per crane"
  - label: "Cranes"
    value: "Average cycle 110 s (about 32 moves per hour when never waiting); each crane works bay by bay, discharging first, then loading"
  - label: "Runs"
    value: "20 runs per case, each with its own random vessel and yard, the same 20 for every rule; 480 runs. Penalties of 120 and 300 s, and fleets of 3 and 4 per crane: 10 runs per case"
limitations:
  - "The model is not calibrated against a real terminal. Compare the cases with each other, not with your own GCR."
  - "Changing crane costs nothing in the model beyond the drive. Radio calls, driver familiarity with a crane's work and planning effort are left out, so the gain is an upper limit."
  - "The shared rules match carriers to jobs on empty driving only; they don't look at which crane is about to wait. A rule that does might gain more."
  - "On the longest quays the results vary a lot between runs: on the 3.5 km quay, sharing lost moves in 1 to 3 of the 20 runs, and traffic hold-ups between carriers rose by half to three quarters."
  - "No breaks, gate or landside traffic, crane moves between bays or breakdowns. Cranes are spread evenly and work one continuous vessel."
draft: false
---

## The question

In the [quay length study](/research/quay-length-dispatching), every straddle carrier belonged to one crane, and smarter dispatching changed nothing: a carrier with one crane has hardly any choice. The [extra carriers study](/research/more-straddle-carriers) found that more carriers help on a long quay, but each extra carrier helps less than the one before. This study tries the other lever: **keep the fleet, but let carriers work for any crane.**

I compared three ways of dispatching the same fleet of 3.5 carriers per crane:

- **Fixed gangs.** Every carrier works for one crane all shift, gangs of 3 and 4 in turn along the quay.
- **Shared, any crane.** Whenever a carrier is free, all free carriers and all open jobs are matched so that the total empty driving is as short as possible. Any carrier can take any crane's job.
- **Shared, with a home crane.** The same matching, but each carrier has a home crane, and a job at another crane counts 60 s extra. If it takes that job, the other crane becomes its home. A crane always keeps at least 2 carriers.

## What we found

**On a small terminal, sharing changes nothing. On quays of 1.6 to 3 km it adds 7–10% moves.**

| Quay | Cranes | Fixed gangs (GCR) | Shared, any crane | Shared, 60 s penalty |
|---|---|---|---|---|
| 0.3 km | 4 | 31.2 | +0.1% | +0.1% |
| 0.7 km | 8 | 30.8 | +0.5% | +0.4% |
| 1.1 km | 14 | 29.6 | +2.6% | +3.0% |
| 1.6 km | 20 | 27.8 | +6.9% | +6.9% |
| 2.1 km | 26 | 25.9 | +9.5% | +9.5% |
| 2.6 km | 32 | 24.0 | +10.1% | +9.4% |
| 3.1 km | 38 | 22.2 | +8.5% | +8.9% |
| 3.5 km | 44 | 20.6 | +5.9% | +6.6% |

*Extra moves against fixed gangs, mean over the same 20 runs. Up to 2.1 km the 95% margin is at most ±1.1 points; from 2.6 km it is up to ±3.4 points.*

**The gain is about as large as an extra carrier per crane**, which added about 10% from 2 km of quay in the [extra carriers study](/research/more-straddle-carriers). Here it comes from the fleet you already have. The studies start from different fleets (3 and 3.5 per crane), so treat this as a rough comparison.

**A small penalty for changing crane keeps the gain.** Without a penalty, a shared carrier changes crane about 50 times a shift on the larger quays, roughly every 10 minutes. A 60 s penalty brings that down by 20–40% (53 to 32 on the 1.6 km quay) for the same gain. In 10-run checks, a 120 s penalty still kept most of the gain. A 300 s penalty lost most of it, and with 3 carriers per crane on quays from 2.6 km it ended 5–7% below fixed gangs.

**On the 3.5 km quay the gain gets smaller and less certain.** Sharing still added about 6%, but it lost moves in 1 to 3 of the 20 runs, and carriers held each other up in traffic about 50–75% more often.

## Why it happens

**Shared carriers drive less empty.** A carrier in a gang that drops a box at the far end of the yard drives all the way back to its own crane. A shared carrier can take the job of whichever crane is nearest. On the 3.5 km quay, the empty share of all driving falls from 50% with fixed gangs to 37–38% with sharing.

**Shorter drives free the cranes.** On the 2.1 km quay, cranes stood blocked behind full buffer lanes 14% of their time with fixed gangs and 7% with sharing.

**On a small quay there is nothing to save.** Every crane is close to every stack, so the nearest job is usually at the carrier's own crane anyway. The 4-crane terminal with a 60 s penalty changed crane once per carrier per shift.

**On the longest quay, traffic eats into the gain.** Shared carriers cross over to other cranes more often, so more carriers use the quay road at the same time. On the 3.5 km quay the cranes still gain, but less than on the 2–3 km quays.

## What it means for your operation

- On a quay of a kilometre and a half or more, pooling straddle carriers across cranes can be worth as much as an extra carrier per crane, without buying one.
- Pooling doesn't have to mean carriers hopping between cranes all shift. A small penalty for changing crane keeps most changes local and still gets the gain. Too large a penalty throws it away.
- On a small terminal, keep fixed gangs: they are simpler to run and lose nothing.
