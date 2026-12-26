# Two Clocks

EDIT: Wow. Claude went a bit far. Perhaps a good idea to not do animal tests based on AI work as of now.

### A hypothesis about what memory keeps: the intervals between events, their order, or both

**Antti Luode (PerceptionLab, Helsinki) with Claude (Opus 5.5), 26 December 2026.**

Imagine remembering a walk as a series of landmarks. You might remember that the bridge came after the bend without remembering how many seconds separated them. When you replay the walk in your head, what sets the pace?

**The Two Clocks hypothesis** distinguishes the clock that shapes a memory during learning from the clock that sets its pace during recall. If memory stores intervals relative to the first clock, its speed can leave a trace in later recall. If memory stores only the order of events, the second clock can set the pace independently.

We suspect that songbird syllable timing is closer to the first case and hippocampal route replay to the second. The comparison is theoretical. The hippocampal prediction remains open.

## 1. Why birdsong and route memory?

**Birdsong.** The timing of a temperature change matters in two studies of HVC, a brain region involved in song.

- Cooling HVC **while singing** slows the song across all timescales, by up to 45%. Cooling the downstream nucleus RA does not change timing (Long & Fee 2008, [doi:10.1038/nature07448](https://doi.org/10.1038/nature07448)). Syllables slow by about −2.88 %/°C.
- Cooling HVC **during tutoring only** made the later imitation faster: motifs by 2.34 ± 0.63 %/°C (17 birds), syllables by 2.65 ± 0.51 %/°C. The gaps between syllables showed no significant effect (0.58 ± 2.42 %/°C, 28 gaps in 23 birds). The fine structure within syllables compressed by about the same amount, roughly uniformly (Bahle, Fiete & Fee, bioRxiv 2026, [doi:10.64898/2026.12.10.772944](https://doi.org/10.64898/2026.12.10.772944)).

One interpretation is that the bird learns the tutor’s intervals in units of its own internal clock. A slower clock counts fewer units during a given syllable. At the usual rate, those fewer units occupy less time. The uncertain result for gaps leaves open whether the same account applies between syllables.

**Hippocampal sequences.** Several observations motivate a different possibility.

- Cooling CA1 locally (−2.8 °C) lowered ripple frequency by about 1.7 Hz, and heating (+3.7 °C) raised it by about 1.5 Hz. Ripple rate and duration were not consistently affected. The authors suggest that upstream mechanisms may help set these features (Petersen, Vöröslakos & Buzsáki 2022, [doi:10.1152/jn.00047.2022](https://doi.org/10.1152/jn.00047.2022)). Brain temperature swings about 3 °C naturally between active waking and sleep.
- Cooling the **medial septum** slowed theta and reduced *distance-time* compression, but **preserved distance-phase compression** of place-cell sequences within the theta cycle (Petersen & Buzsáki 2020, [doi:10.1016/j.neuron.2020.05.023](https://doi.org/10.1016/j.neuron.2020.05.023)).
- Replay during sharp-wave ripples runs 10 to 20 times faster than the behaviour. It is only about 1.3 times faster than theta sequences (Diba & Buzsáki 2007, [doi:10.1038/nn1961](https://doi.org/10.1038/nn1961); reviewed in Buzsáki 2015, Hippocampus 25:1073).
- Replay moves in **discrete steps locked to slow gamma (25–50 Hz)**: each location sharpens for a few milliseconds, then the reactivation jumps (Pfeiffer & Foster 2015, [doi:10.1126/science.aaa9633](https://doi.org/10.1126/science.aaa9633)).

A rhythm can change speed while preserving the relative phases of events within it. These findings make a replay clock plausible, but they do not tell us whether the original experience also left a timing trace. Ripple frequency, the duration of a ripple event and the speed of a decoded route are distinct measurements.

## 2. A simple model of mixed timing

Suppose an experienced interval **T** contains a fixed delay **L** and a part that scales with the clock. In a delay-learning model the recalled interval is

**recalled interval = (T − L) / s + L**

Here **s** is the duration of a clock tick during learning divided by its duration during recall. The model assumes T ≥ L and the same fixed delay at both stages. For example, with T = 15 ticks, L = 5 and s = 2, the recalled interval is 10 ticks. Only the adjustable part halves.

An order-only memory is a separate limiting idea. It stores which event follows which, and a replay process supplies the interval. A slow-gamma cycle is one candidate for that pacing process. Whether it serves this role remains uncertain.

## 3. Predictions that distinguish the accounts

The two columns describe differences in clock rate at one stage while the other stage stays comparable.

| System | Slower clock during learning | Slower clock during recall or performance |
|---|---|---|
| Songbird syllables, reported observations | Later imitation is faster | Song is slower |
| Hippocampal replay, order-only hypothesis | Later replay speed and sequence order stay the same | Replay slows while order is preserved. Step duration follows the slow-gamma period if that rhythm sets the pace. |

**What would change our minds?** A reliable association between a slower learning clock and faster later replay, at comparable recall rates, would challenge the strict order-only account. A smaller shift could reflect a mixture of stored intervals and fixed delays. It would not uniquely determine the mechanism. An apparent absence of change is informative only if the measurements are precise enough to exclude a meaningful effect.

## 4. Questions for existing recordings

- **Which clock predicts replay?** In recordings spanning exploration and sleep, the order-only account predicts that replay speed follows the pacing rhythm at recall, with little additional dependence on temperature during the original experience. Sleep stage, movement speed, the spatial representation and temperature can vary together, complicating interpretation.
- **Does a faster journey replay faster?** When the route and recall conditions are comparable, an interval code predicts shorter replay after a faster journey. An order-only code predicts similar replay times. Running speed can also change the sequence of observations, so this comparison alone would be inconclusive.
- **Do syllables and gaps behave alike?** Different timing mechanisms could explain unequal changes in syllables and gaps. The uncertainty of the published gap estimate also allows a common mechanism.

## 5. Further predictions

**The clock boundary hypothesis.** A system that stores only ratios between events on the same clock may be insensitive to a uniform change in speed. A lasting timing difference becomes possible where two clocks meet, as when a bird hears a tutor whose tempo is independent of its own.

**Practice and a remembered song.** If the same clock times both a juvenile bird’s song and the internal template used to judge it, both can slow together during practice without leaving a lasting tempo change. If the template keeps its own pace, the mismatch could lead to a faster adult song. Motor and auditory delays could create a smaller mismatch even with a shared clock.

**Night replay.** If sleep replay follows the same temperature dependence as daytime song, the day–night temperature difference discussed by Bahle and colleagues would imply roughly 11% slower replay at night. This is an extrapolation. A [daily pattern in song tempo](https://doi.org/10.1371/journal.pone.0037616) alone cannot identify its cause. Two rhythms with different temperature sensitivities might also drift in relative phase.

**Grid cells and interference.** In [oscillatory interference models](https://doi.org/10.1523/JNEUROSCI.4724-06.2007), spatial patterns can depend on the difference between two frequencies. A small differential drift can produce a large fractional change in that difference. A shared shift that preserves the relevant frequency difference per unit distance would leave grid scale stable. A connectivity-based attractor model with stable spatial coupling could also predict little change. The distinction depends on the assumptions of each model. See also [Barry, Heys and Hasselmo](https://doi.org/10.3389/fncir.2012.00005).

## 6. What the simulations show

These artificial systems illustrate different ways to store timing. Their internal mechanisms are accessible, which makes them useful for checking the reasoning.

- **[ReturnToGeometricNeuron](https://github.com/anttiluode/ReturnToGeometricNeuron), rounds 6 and 7.** Round 6 is the order regime: a colony of oscillating units that learns order and replays at its own pace of 5 ticks per hop, whatever was taught. Round 7 adds delay lines that compete to arrive on time. It then stores intervals, and cooling during teaching follows (gap − 5)/s + 5, with 0.31 ticks average error, against 0.65 for a clean gap/s. Gaps at or below the fixed cost of 5 ticks cannot be stored at all.
- **[Return2Deerskin](https://github.com/anttiluode/Return2Deerskin)** (built by ChatGPT/Codex). Timing is stored as *where to listen* on an excitable wave sheet. Slowing the wave during teaching compressed recall of 8 → 16 → 10 to 6 → 10 → 7 in 32 of 32 trials. Cooling one region during teaching changed only the interval whose wave crossed it (8 → 15 → 10).
- **[CoolingProbe](https://github.com/anttiluode/CoolingProbe).** The same law in trained artificial networks. In a small transformer, slowing the position rotation during training compressed a clock task by exactly 1/s, while a task keyed to content did not move.
- **[The Spiral Memory](https://github.com/anttiluode/ArtificialCortex/tree/main/the_spiral_memory).** A wave turning around a hole holds a rhythm as *angle*, a phase code. Teaching it cold compresses replay while each beat keeps its place in the cycle.

**A related result in [ClockToContent](https://github.com/anttiluode/ClockToContent).** On a repeated-token task in Qwen3-1.7B, halving rotary speed reduced accuracy from 96.9% to 14.7%. Restoring six previous-token heads’ outputs brought accuracy back to 95.7%. Slowing the groups containing induction heads alone caused no measured loss. This illustrates how one stage can read position and pass the result to another as content. The biological analogy remains speculative.

## 7. A caution from human sleep data

In [SpindleTemperature](https://github.com/anttiluode/SpindleTemperature), eight Sleep-EDF nights initially suggested that sleep spindles ran 4.1% faster per degree Celsius of rectal temperature. The association largely disappeared after accounting for the mixture of slow and fast spindles and the curved trend across the night. Temperature follows a similar curve, so the adjustment could also absorb a genuine effect.

This analysis concerns a rhythm measured while it runs. It cannot tell us what a memory stored earlier. It also illustrates why a partial change in a mean can be misleading when the mixture of events changes.

## 8. What remains open

Delay learning, oscillatory timing and sequence models all have precedents in the literature below. The question here is whether the timing of an experience survives a change of clock between learning and recall. Different kinds of memory may give different answers.

References to existing datasets, contrary findings and alternative models are welcome in the repository issues.

---

### References
- Bahle AH, Fiete I, Fee MS (2026). A neural clock underlying an auditory memory. bioRxiv [doi:10.64898/2026.12.10.772944](https://doi.org/10.64898/2026.12.10.772944).
- Long MA, Fee MS (2008). Using temperature to analyse temporal dynamics in the songbird motor pathway. *Nature* 456:189–194. [doi:10.1038/nature07448](https://doi.org/10.1038/nature07448)
- Petersen PC, Vöröslakos M, Buzsáki G (2022). Brain temperature affects quantitative features of hippocampal sharp wave ripples. *J Neurophysiol* 127:1417–1425. [doi:10.1152/jn.00047.2022](https://doi.org/10.1152/jn.00047.2022)
- Petersen PC, Buzsáki G (2020). Cooling of medial septum reveals theta phase lag coordination of hippocampal cell assemblies. *Neuron* 107:731–744. [doi:10.1016/j.neuron.2020.05.023](https://doi.org/10.1016/j.neuron.2020.05.023)
- Pfeiffer BE, Foster DJ (2015). Autoassociative dynamics in the generation of sequences of hippocampal place cells. *Science* 349:180–183. [doi:10.1126/science.aaa9633](https://doi.org/10.1126/science.aaa9633)
- Diba K, Buzsáki G (2007). Forward and reverse hippocampal place-cell sequences during ripples. *Nat Neurosci* 10:1241–1242. [doi:10.1038/nn1961](https://doi.org/10.1038/nn1961)
- Buzsáki G (2015). Hippocampal sharp wave-ripple: a cognitive biomarker for episodic memory and planning. *Hippocampus* 25:1073–1188.
- Izhikevich EM (2006). Polychronization: computation with spikes. *Neural Computation* 18:245–282.

MIT License (text and any code), see LICENSE.
