---
title: "More straddle carriers on a long quay: how many, and where?"
finding: "On a big terminal, one extra straddle carrier per crane adds about 10% moves; half as many, sent to the cranes that wait longest, gets more than half of that."
summary: "A simulation of terminals from 0.3 to 3.5 km of quay with 3 straddle carriers per crane, plus extra carriers spread evenly, placed where cranes wait most, or piled onto the outer cranes. Extra carriers do nothing on a small terminal and pay off from about 1 km of quay."
date: 2026-12-02
topic: "Terminal simulation"
tags: ["Container terminal", "Straddle carriers", "Fleet size", "Discrete-event simulation"]
keyNumbers:
  - value: "+0.5% → +10%"
    label: "Moves from one extra carrier per crane, from 0.3 km to 2–3.5 km of quay"
  - value: "21 → 12"
    label: "Extra moves per shift from the first and the second extra carrier per crane, 2.1 km quay"
  - value: "55–65%"
    label: "Of that gain with half the carriers, placed at the cranes that wait longest"
  - value: "+11–13%"
    label: "Moves from letting idle carriers wait beside their crane instead of in the yard, from 1.6 km"
figure:
  src: "/research/more-straddle-carriers/gcr-with-extra-carriers.png"
  alt: "Line chart of gross crane rate against terminal size, from 4 cranes on a 0.3 km quay to 44 cranes on 3.5 km. All lines start near 31 moves per crane per hour. On the 3.5 km quay, 3 carriers per crane reach 19.6, one extra carrier on the half of the cranes that wait longest 20.8, one extra on every crane 21.5, and two extra on every crane 22.6. The lines spread apart from about 1 km of quay."
  caption: "Gross crane rate in an 8-hour shift, mean of 20 runs per point. Fixed gangs; idle carriers wait in a row beside their crane. Orange: one extra carrier per two cranes on average, given to the cranes with the most waiting time in separate calibration runs."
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
    value: "Base: 3 straddle carriers per crane in fixed gangs; 4 buffer lanes under each crane. Idle carriers wait in a row beside their crane"
  - label: "Extra carriers"
    value: "+1 or +2 on every crane; half a carrier, one or two per crane on average given to the cranes that wait longest; the same numbers given to the outer half of the cranes"
  - label: "Cranes"
    value: "Average cycle 110 s (about 32 moves per hour when never waiting); each crane works bay by bay, discharging first, then loading"
  - label: "Runs"
    value: "20 runs per case, each with its own random vessel and yard; 1,440 runs, the same again with idle carriers staying in the yard, and 10 runs per case on the 3.5 km quay with traffic switched off"
limitations:
  - "The model is not calibrated against a real terminal. Compare the cases with each other, not with your own GCR."
  - "Gangs are fixed for the whole shift, and extra carriers are placed once, from calibration runs. A dispatcher that moves carriers between cranes during the shift is the subject of a separate study."
  - "The cost of a carrier and its driver is not in the model. Weigh the extra moves against your own cost per carrier."
  - "No breaks, gate or landside traffic, crane moves between bays or breakdowns."
  - "Cranes are spread evenly along the quay and work one continuous vessel, rather than several vessels with gaps between berths."
draft: false
---

## The question

Crane productivity drops as a quay gets longer: straddle carriers drive further for every box, and the crane waits for them. The [quay length study](/research/quay-length-dispatching) showed that reordering the carriers' jobs doesn't help. The obvious next answer is more carriers. **How much do extra straddle carriers win back, and where should they go?**

Starting from 3 carriers per crane, I compared:

- **+1 or +2 on every crane.**
- **Extra carriers at the cranes that wait longest.** In separate calibration runs, I measured how long each crane waited for carriers, and gave the extra carriers to those cranes first.
- **Extra carriers on the outer cranes.** The cranes at the ends of the quay have the longest drives to most of the yard, so they are the intuitive place to add carriers.

## What we found

**On a small terminal, extra carriers do nothing. On a big one, they pay off.** One extra carrier per crane adds 0.5% moves on the 0.3 km quay and about 10% from 2 km of quay. Two extra add 15–17%.

| Quay | Cranes | +1 on the half that waits longest | +1 on every crane | +2 on every crane |
|---|---|---|---|---|
| 0.3 km | 4 | +0.2% | +0.5% | +0.7% |
| 1.1 km | 14 | +3.9% | +6.1% | +7.6% |
| 1.6 km | 20 | +5.2% | +9.2% | +13.4% |
| 2.1 km | 26 | +6.2% | +10.6% | +16.6% |
| 2.6 km | 32 | +6.2% | +11.3% | +16.2% |
| 3.5 km | 44 | +6.3% | +9.6% | +15.1% |

*Extra moves in an 8-hour shift against 3 carriers per crane, mean of 20 runs.*

**The second extra carrier is worth less than the first.** On the 2.1 km quay, the first extra carrier per crane adds 21 moves per shift, the second 12. On the 3.5 km quay it is 15 and 9.

**Placed where cranes wait, half the carriers get more than half the gain.** With one extra carrier per two cranes, sent to the cranes that wait longest, each extra carrier adds 20–24 moves per shift on quays from 1.6 km. That is 55–65% of the gain of one extra carrier everywhere, with half the carriers. In this model, the cranes that wait longest are mostly the outer ones.

**But don't pile them onto the outer cranes.** Giving the outer half of the cranes two extra carriers each, the same number of carriers as one extra everywhere, added 8.5% on the 3.5 km quay instead of 9.6%. With four extra each it was 11.1% instead of 15.1%. The outer cranes gained, but the other cranes lost 11 moves each. With traffic between carriers switched off in the model, that loss disappeared.

**Where idle carriers wait matters as much as how many there are.** In an earlier version of this study, a carrier without a job stayed where it had dropped its last box, usually somewhere in the yard. Letting it drive back and wait beside its crane instead added 11–13% moves on quays from 1.6 km, and 11% on the 1.1 km quay. That is as much as an extra carrier per crane, without the carrier.

| 3 carriers per crane | 0.3 km | 1.1 km | 2.1 km | 3.5 km |
|---|---|---|---|---|
| Idle carriers stay in the yard | 29.6 | 26.0 | 21.8 | 17.4 |
| Idle carriers wait beside their crane | 31.1 | 28.7 | 24.5 | 19.6 |

*GCR in moves per crane per hour, same quay layout in both rows, mean of 20 runs.*

## Why it happens

**On a small quay the crane rarely waits.** With 4 cranes on 316 m, the crane waits for a carrier less than 5% of its time. An extra carrier has nothing to fix.

**On a long quay, the crane waits for a free lane.** A crane discharging onto full buffer lanes stops until a carrier takes a box away. With 3 carriers per crane on the 3.5 km quay, that is 30% of crane time; one extra carrier per crane brings it to 24%. Every carrier is on a long round trip, so an extra one shortens the gap between pickups, but it can't shorten the drive.

**Each extra carrier has less to do.** The busy share of the fleet drops from 80% with 3 carriers per crane to 70% with 4 and 62% with 5. Once a crane has enough carriers for its cycle, more of them wait.

**Concentrated carriers clog the road.** The extra carriers of the outer cranes share the quay road with everyone else, so the carriers of the other cranes are held up more often. In the model, that is the whole loss: without traffic, the other cranes lose nothing.

**Waiting beside the crane moves the empty drive to idle time.** A carrier drives back to its crane either way. If it waits in the yard, it only starts that drive once the next box has landed, while the crane waits. If it drives back right after its drop, the drive happens while there is nothing to do, and it is ready at the crane when the box lands.

## What it means for your operation

- On a quay of a kilometre or more, check where idle straddle carriers wait before you buy more. Sending them back to their crane can be worth as much as a carrier per crane.
- If you add carriers, measure which cranes wait for carriers and start there. Half a carrier per crane in the right places gets more than half the gain.
- Don't load all extra carriers onto the cranes that look worst. Traffic takes the gain back from the cranes next to them.

## Next

Fixed gangs keep every carrier with one crane for the whole shift. The [shared carriers study](/research/shared-straddle-carriers) lets carriers work for any crane, so the fleet can follow the work.
