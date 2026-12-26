# Two Clocks: cool while learning, or cool while remembering

EDIT: Wow. Claude went a bit far. Perhaps a good idea to not do animal tests based on AI work as of now. 

### A proposed experiment to tell whether a brain area stores *time* or only *order*: songbird HVC against the rat hippocampus

**Antti Luode (PerceptionLab, Helsinki) with Claude (Opus 5.5), 26 December 2026.**
This is a proposal and a prediction. Nothing here has been tested in an animal. The toy models it grew out of are linked at the end; they are not evidence about brains.

> Do not hype. Do not lie. Just show.

---

## In one paragraph

A memory of a sequence can store the **intervals** between its steps, or only their **order**. Temperature can tell the two apart, but only if the brain is cooled at one moment and not the other. Bahle, Fiete and Fee (2026) cooled the songbird's HVC **while the young bird listened** to its tutor, and the adult later sang the tutor's song *faster*. That shows that HVC writes intervals in units of its own speed. We predict that the hippocampus behaves differently. Cooling it while the animal learns a route should leave later replay speed **unchanged**, while cooling it during replay should slow replay **without changing its order**. The prediction comes from one simple law for mixed clocks, and it can fail cleanly in either direction.

---

## 1. What is already known (checked against the papers)

**Songbird HVC: a clock for writing and for reading.**
- Cooling HVC **while singing** slows the song across all timescales, by up to 45%. Cooling the downstream nucleus RA does not change timing (Long & Fee 2008, [doi:10.1038/nature07448](https://doi.org/10.1038/nature07448)). Syllables slow by about −2.88 %/°C.
- Cooling HVC **during tutoring only** made the later imitation faster: motifs by 2.34 ± 0.63 %/°C (17 birds), syllables by 2.65 ± 0.51 %/°C. The gaps between syllables showed no significant effect (0.58 ± 2.42 %/°C, 28 gaps in 23 birds). The fine structure within syllables compressed by about the same amount, roughly uniformly (Bahle, Fiete & Fee, bioRxiv 2026, [doi:10.64898/2026.12.10.772944](https://doi.org/10.64898/2026.12.10.772944); Nature 2026).
- Their model: Hebbian learning while the tutor sings selects the connections whose delay matches the interval, so the memory stores *interval ÷ tissue slowness on the day of learning*.

**Hippocampus: cooling has been done, but never at writing time.**
- Cooling CA1 locally (−2.8 °C) lowered ripple frequency by about 1.7 Hz, and heating (+3.7 °C) raised it by about 1.5 Hz. Ripple rate and duration were not consistently affected. The authors conclude that these are set upstream of CA1 (Petersen, Vöröslakos & Buzsáki 2022, [doi:10.1152/jn.00047.2022](https://doi.org/10.1152/jn.00047.2022)). Brain temperature swings about 3 °C naturally between active waking and sleep.
- Cooling the **medial septum** slowed theta and reduced *distance-time* compression, but **preserved distance-phase compression** of place-cell sequences within the theta cycle (Petersen & Buzsáki 2020, [doi:10.1016/j.neuron.2020.05.023](https://doi.org/10.1016/j.neuron.2020.05.023)). Hippocampal sequences in theta are held in phase, not in absolute time.
- Replay during sharp-wave ripples runs 10 to 20 times faster than the behaviour. It is only about 1.3 times faster than theta sequences (Diba & Buzsáki 2007, [doi:10.1038/nn1961](https://doi.org/10.1038/nn1961); reviewed in Buzsáki 2015, Hippocampus 25:1073).
- Replay moves in **discrete steps locked to slow gamma (25–50 Hz)**: each location sharpens for a few milliseconds, then the reactivation jumps (Pfeiffer & Foster 2015, [doi:10.1126/science.aaa9633](https://doi.org/10.1126/science.aaa9633)).

A brief PubMed search (26 Dec 2026) found no study that cooled the hippocampus during learning and then measured replay or theta sequences at normal temperature. That search was not exhaustive.

---

## 2. The idea: a mixed clock, and two regimes

Let each step of a remembered sequence take

  **step = (T − L)/s + L**

where T is the interval experienced, s is how much slower the tissue was at writing than at reading, and L is a **fixed cost per step** that the stored memory cannot shorten (integration time, or a pacing rhythm). We measured this law in three of our own toy systems today (Section 6). It follows directly if learning selects a delay of (T − L) in units of the tissue's speed.

That gives two regimes.

| | **Timing regime** | **Order regime** |
|---|---|---|
| Condition | Stored delays are long compared with L | Each step is paced by L, and the stored thing is *which step comes next* |
| What is stored | Intervals, in units of the tissue's speed at writing | Transitions; the pace comes from the replay machinery |
| Replay speed is set by | The experience | The circuit (L) |
| Candidate | HVC | Hippocampal replay (L ≈ one slow-gamma cycle) |

In the order regime, cooling at writing has nothing to act on, because no interval was written. Cooling at reading changes L and so changes the pace.

The Petersen & Buzsáki 2020 result (phase kept, time stretched) already points to the order regime for theta sequences. The Pfeiffer & Foster gamma steps give a candidate for L in replay.

---

## 3. The prediction: a 2 × 2 table

| | **Cool while learning**, replay warm | **Cool during replay**, learn warm |
|---|---|---|
| **HVC** (timing) | Song compresses ✔ (Bahle, Fiete & Fee 2026) | Song slows ✔ (Long & Fee 2008) |
| **Hippocampus** (order), *prediction* | **Replay speed unchanged**; order unchanged | **Replay slows**; order unchanged; step length follows the slow-gamma period |

**What decides it.** The top-left cell for the hippocampus:
- **Prediction holds:** after learning a new track with CA3/CA1 cooled by about 3 °C, the next warm sleep shows replay at the same speed (track length per second) as controls, within the measurement error.
- **Prediction fails:** replay after cold learning is **faster**, as in the bird. A timing-regime hippocampus at the bird's rate (about 2.5 %/°C) would give roughly 7–8% faster replay for a 3 °C cooling. Then the hippocampus stores intervals after all, and the order-regime picture is wrong.
- **A third outcome:** replay is faster by less than the bird's rate. Then the law gives L directly: the fraction of each step that did not compress is L/step. This also counts as a result.

---

## 4. How it could be run

**Main experiment (rats, an established method).**
1. Implant a cooling probe at dorsal CA1/CA3 and silicon probes nearby, as in Petersen, Vöröslakos & Buzsáki 2022.
2. **Learning:** run on a novel linear track with the hippocampus held about 3 °C below normal (cold group) or at normal (control). The cooling is on only during running.
3. **Recall:** let the brain return to normal temperature, then record rest and sleep afterwards.
4. **Measure:** replay velocity, decoded in track length per second, and the duration of decoded steps compared with slow-gamma cycles. Do the same for theta sequences on a second, warm run on the same track.
5. **Within-animal version:** learn track A cold and track B warm on the same day, and compare the replay speed of A against B in the same sleep session. This removes differences between animals.

**Controls that matter.**
- **Place fields.** Cooling may change place fields while the animal learns. Check that fields on the cold-learned track look the same as warm ones when the animal next runs it at normal temperature.
- **Read-out temperature.** Make sure the brain is fully back to normal temperature before the sleep that is analysed. The cooling probe should be logged.
- **Which region.** Ripple rate and duration seem to be set upstream of CA1 (Petersen 2022). Cool CA3 as well, or the test may only touch the read-out stage.
- **Running speed.** Match running speed between groups. See the cheap version below for why this matters.

---

## 5. Cheaper versions that need no new cooling

**(a) Existing data: the brain cools itself every night.** Brain temperature falls by about 0.5 °C from active waking into NREM sleep, and the 2022 study recorded temperature alongside CA1 activity. The order regime predicts that, within sleep, **replay velocity tracks the brain temperature at the moment of replay**, and that slow-gamma step length tracks it too. It also predicts that replay velocity does **not** depend on the temperature during the run that is being replayed. Datasets with a thermistor, enough units to decode replay, and recordings across waking and sleep could test both parts without a new animal.

**(b) Running speed as the "temperature" of experience.** Cooling changes the internal clock compared with the world. Changing how fast the animal runs changes the world compared with the clock. In the timing regime, a track run fast is written with shorter intervals and should replay faster. In the order regime, replay speed should not depend on running speed, because space and order are stored, not time. This may already be known in the replay literature; we have not checked, and it should be looked up before anyone runs it.

**(c) The bird's own gaps.** In Bahle, Fiete & Fee, syllables compressed but the gaps between syllables showed no significant effect. Within our picture, that is what a song made of both regimes would look like: syllables timed by HVC's chain (timing regime), gaps timed by something that did not record the cold. The authors say they lack the statistical power to conclude this, so it is a hint, not a result.

---

## 6. Where the idea came from: three toy systems built on one day

The law in Section 2 was measured, before this proposal was written, in systems built by Claude and ChatGPT (Codex) working in parallel, with the predictions written down before each run.

- **[ReturnToGeometricNeuron](https://github.com/anttiluode/ReturnToGeometricNeuron), rounds 6 and 7.** Round 6 is the order regime: a colony of oscillating units that learns order and replays at its own pace of 5 ticks per hop, whatever was taught. Round 7 adds delay lines that compete to arrive on time. It then stores intervals, and cooling during teaching follows (gap − 5)/s + 5, with 0.31 ticks average error, against 0.65 for a clean gap/s. Gaps at or below the fixed cost of 5 ticks cannot be stored at all.
- **[Return2Deerskin](https://github.com/anttiluode/Return2Deerskin)** (built by ChatGPT/Codex). Timing is stored as *where to listen* on an excitable wave sheet. Slowing the wave during teaching compressed recall of 8 → 16 → 10 to 6 → 10 → 7 in 32 of 32 trials. Cooling one region during teaching changed only the interval whose wave crossed it (8 → 15 → 10).
- **[CoolingProbe](https://github.com/anttiluode/CoolingProbe).** The same law in trained artificial networks. In a small transformer, slowing the position rotation during training compressed a clock task by exactly 1/s, while a task keyed to content did not move.
- **[The Spiral Memory](https://github.com/anttiluode/ArtificialCortex/tree/main/the_spiral_memory).** A wave turning around a hole holds a rhythm as *angle*, a phase code. Teaching it cold compresses replay while each beat keeps its place in the cycle.

These show that the law is easy to produce and that the test separates the regimes in systems where we know the answer. They say nothing about which regime a real hippocampus is in.

## 6b. Further predictions (added 26 Dec 2026, after the day's work)

**A rule behind the 2 × 2 table: speed is only recorded where an outside clock meets an inside one.** Within one clock, everything is held as ratios, and a uniform change of speed is invisible. A temperature change leaves a lasting trace only where a signal timed by something else (the world, or another tissue) is written into the clock. Tutoring is such a boundary: the tutor's song is timed by the world.

**Prediction 1: cool HVC only while the juvenile practises.** Two outcomes, and each says where the template's clock is:
- **No lasting change in adult tempo:** the template the bird compares its singing against is read out by the same cooled HVC chain, so production and template slow together and the error signal doesn't change. This is what Bahle, Fiete and Fee's own model implies (an auditory negative image timed by HVC's sequence).
- **The adult song comes out compressed, as after cold tutoring:** the template is timed by a structure that wasn't cooled, so a cold bird sings slow against a warm template, hears "too slow" and corrects. Where the template lives is not settled.

One cooling manipulation therefore locates the template's clock. Practice also passes through the world (sound out, hearing back) with motor and auditory latencies that aren't cooled, so a small mixed-clock term should be expected even in the first outcome. (Sharpened by the second Claude session working on [CoolingProbe](https://github.com/anttiluode/CoolingProbe).)

**Prediction 2: replay at night runs slow.** The bird paper held HVC at 41 °C by day and 37 °C at night, following chronic measurements. At −2.88% per °C, a delay code replayed in sleep would run about 11% slower than daytime song. Zebra finch song tempo already shows a circadian pattern (Glaze & Troyer 2012, [doi:10.1371/journal.pone.0037616](https://doi.org/10.1371/journal.pone.0037616)); whether it tracks HVC temperature is worth checking before anything else. Brains that write in one thermal state and read in another (the hippocampus writes awake and replays in sleep) would do better with codes that ignore temperature, such as phase codes. Phase coupling between areas cancels a drift only if the areas drift at the same rate, so the testable version is whether areas with different temperature sensitivity lose their phase relation when the brain cools.

**Prediction 3: cooling the medial entorhinal cortex separates the two classes of grid-cell model.** In oscillatory-interference and moiré models, grid fields are interference patterns between oscillators (Blair, Welday & Zhang 2007, [doi:10.1523/JNEUROSCI.4724-06.2007](https://doi.org/10.1523/JNEUROSCI.4724-06.2007); grid scale is tied to theta-band frequency, Barry, Heys & Hasselmo 2012, [doi:10.3389/fncir.2012.00005](https://doi.org/10.3389/fncir.2012.00005)). An interference pattern depends on the *difference* of its frequencies, so it is a vernier:
- if the interfering oscillators share one clock (the same temperature sensitivity), the pattern is unchanged by temperature;
- if their sensitivities differ, a small differential drift is magnified by roughly f/Δf, and grid scale should change strongly with temperature.

Continuous-attractor models, where scale is set by connectivity, predict a much smaller change. A brief PubMed search (26 Dec 2026) found no study measuring grid scale under local cooling. The same vernier logic gives the EEG version of the phase-coupling test above: watch the beat between two rhythms, not each rhythm alone.

**A methodological rule: a partial effect usually means a mixture, not half a clock.** Every partial scaling we met turned out to be a full clock combined with a part that doesn't scale: a fixed latency within each hop (round 7), lattice rounding (Return2Deerskin), a slow/fast spindle mix ([SpindleTemperature](https://github.com/anttiluode/SpindleTemperature)), and a recency bump on a fixed floor inside each attention head (CoolingProbe part 5). Look at how the whole distribution moves, not just its mean. A uniform shift is a real partial clock; a reweighting is a mixture.

### The clock boundary inside a network: [ClockToContent](https://github.com/anttiluode/ClockToContent)
In Qwen3-1.7B, slowing the rotary clock to s = 0.5 drops induction accuracy from 96.9% to 14.7%. Cooling the rotation only inside the 27 key/value groups (of 224) that hold the previous-token heads gives 96% of that damage; cooling the other 197 gives 1%; cooling the induction heads' own rotation gives none. Restoring just 6 previous-token heads' outputs brings accuracy back to 95.7%. The clock heads read time and write it into the stream as content; the heads downstream are immune to the clock itself, like a practice loop downstream of a cooled timing circuit.

### A first check on human data: [SpindleTemperature](https://github.com/anttiluode/SpindleTemperature)
EEG can only reach the "cool during replay" side of the table: a rhythm's speed is read while it runs. We asked whether sleep spindles run faster when the body is warmer, in 8 public Sleep-EDF nights with rectal temperature, with the predictions written first. An apparent effect (+4.1% per °C, 8 of 8 nights) mostly disappeared once the mix of slow and fast spindles and a curved time-of-night trend were controlled. Because temperature itself follows the night's curve, ordinary nights can't separate temperature from circadian phase (as Dijk showed in 1999). The test of this proposal still needs the animal experiment above.

## 7. What is not new

- Storing time by selecting delays that arrive on time is old: for example, Izhikevich's polychronous groups (Neural Computation 2006) and earlier delay-learning work.
- The idea that the brain has both chain-like and oscillation-based clocks, and that cooling can tell them apart, is the logic of Long & Fee 2008 and of Petersen & Buzsáki 2020.
- What we have not found elsewhere: using **write-time against read-time cooling** as a 2 × 2 test across brain areas, and the specific prediction that the hippocampus is blind to temperature during learning.

## 8. If you know more

If this experiment has been done, or if (5a) or (5b) is already answered in the literature, we would like to know. Open an issue on this repository.

---

### References
- Bahle AH, Fiete I, Fee MS (2026). A neural clock underlying an auditory memory. bioRxiv [doi:10.64898/2026.12.10.772944](https://doi.org/10.64898/2026.12.10.772944); Nature 2026.
- Long MA, Fee MS (2008). Using temperature to analyse temporal dynamics in the songbird motor pathway. *Nature* 456:189–194. [doi:10.1038/nature07448](https://doi.org/10.1038/nature07448)
- Petersen PC, Vöröslakos M, Buzsáki G (2022). Brain temperature affects quantitative features of hippocampal sharp wave ripples. *J Neurophysiol* 127:1417–1425. [doi:10.1152/jn.00047.2022](https://doi.org/10.1152/jn.00047.2022)
- Petersen PC, Buzsáki G (2020). Cooling of medial septum reveals theta phase lag coordination of hippocampal cell assemblies. *Neuron* 107:731–744. [doi:10.1016/j.neuron.2020.05.023](https://doi.org/10.1016/j.neuron.2020.05.023)
- Pfeiffer BE, Foster DJ (2015). Autoassociative dynamics in the generation of sequences of hippocampal place cells. *Science* 349:180–183. [doi:10.1126/science.aaa9633](https://doi.org/10.1126/science.aaa9633)
- Diba K, Buzsáki G (2007). Forward and reverse hippocampal place-cell sequences during ripples. *Nat Neurosci* 10:1241–1242. [doi:10.1038/nn1961](https://doi.org/10.1038/nn1961)
- Buzsáki G (2015). Hippocampal sharp wave-ripple: a cognitive biomarker for episodic memory and planning. *Hippocampus* 25:1073–1188.
- Izhikevich EM (2006). Polychronization: computation with spikes. *Neural Computation* 18:245–282.

Bibliographic details for Long & Fee, both Petersen papers, Pfeiffer & Foster and Diba & Buzsáki were checked against PubMed. The numbers from Bahle, Fiete & Fee and Petersen 2022 were checked against the preprint PDFs.

MIT License (text and any code), see LICENSE.
