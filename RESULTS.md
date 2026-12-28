# Results

This file holds the numbers of the study introduced in the [README](README.md). The figures and the discussion are in its [section 6](README.md#6-results). The method is in [METHODS.md](METHODS.md), and the energy formulas are in [ENERGY_MODEL.md](ENERGY_MODEL.md).

## The answers in brief

- **Q1, accuracy.** On SHD, the published spiking network was more accurate than the LSTM of its size (by 6.65 points) and the order-blind network (by 10.02). On SSC, the published LSTM was more accurate than the order-blind network (by 11.22 points), but less accurate than the spiking network (by 4.75). Every difference keeps its direction at 8 bits.
- **Q2, energy.** Counting memory shrinks the energy lead of the spiking networks. On SHD the lead is lost in both best cases: against the order-blind network at both precisions, and against the LSTM at 8 bits. On SSC the spiking network uses less energy than the LSTM in every way of counting.
- **Q2b, the published estimate.** Of "roughly 320 times less energy", 2.4 to 8.7 times are left on an 8-bit chip once memory is counted.
- **Q3, order.** Shuffling the time windows costs every trained recurrent network 60 to 78 points.

## 1. How to read the numbers

- **Accuracy:** test accuracy in percent, averaged over five random starts (seeds) on SHD and three on SSC, ± the standard deviation (SD). A difference, in points, counts only if it is more than twice its SD.
- **Energy:** calculated per test recording, in millions of multiply-adds. One million cost 0.23 µJ, the unit printed by the notebooks. [README section 5](README.md#5-the-imagined-chip-how-energy-is-counted) defines the four ways of counting.
- **Energy ratio:** published ÷ other network, averaged over the seeds. Below 1 the published network uses less energy; 0.9 to 1.1 counts as about equal.
- **Networks:** as trained, with 32-bit numbers, unless the text says "at 8 bits". OB means order-blind. The notebooks call LSTM 128 "Cramer LSTM 128".

## 2. Q1: accuracy

*How much more, or less, accurate is each published network than a same-size network that cannot use order (Q1a), and one of the other kind (Q1b)?*

| Comparison | Published network (%) | Other network (%) | Difference (points) | Counts? |
|---|---|---|---|---|
| SHD, Q1a | RadLIF 2×1,024: 92.05 ± 0.97 | OB 2×1,024: 82.03 ± 1.45 | +10.02 (SD 1.51) | yes |
| SHD, Q1b | RadLIF 2×1,024: 92.05 ± 0.97 | LSTM 695: 85.40 ± 1.24 | +6.65 (SD 1.68) | yes |
| SSC, Q1a | LSTM 128: 67.37 ± 0.04 | OB 2×274: 56.15 ± 0.84 | +11.22 (SD 0.86) | yes |
| SSC, Q1b | LSTM 128: 67.37 ± 0.04 | RadLIF 2×274: 72.13 ± 0.18 | −4.75 (SD 0.17) | yes |

- **Published accuracy.** Both published networks scored lower here than their authors report, and the causes were not tested. RadLIF reached 92.05% against 94.62%. LSTM 128 reached 67.37% against 75.0% in the text of Cramer et al. and 73.0% in their Table 1. At its published accuracy, it would lead RadLIF 2×274 by 0.87 to 2.87 points.
- **Training settings.** With the settings of its own authors, RadLIF 2×274 scored 73.18% on SSC, against 71.94% with the shared ones: a gain of 1.24 points (one seed).
- **Dropout.** RadLIF leads LSTM 695 at every level of input dropout. The main comparison uses 0.2, as fixed before the runs:

| Input dropout of LSTM 695 | 0 | 0.2 (main) | 0.5 | 0.7 |
|---|---|---|---|---|
| Test accuracy (%) | 84.15 | 85.40 | 87.32 | 88.33 |
| RadLIF's lead (points) | 7.90 | 6.65 | 4.73 | 3.72 |
| Validation accuracy (%) | 94.68 | 95.81 | 95.81 | 94.07 |

## 3. Q2: energy, next to accuracy

*What does each accuracy difference cost, or save, in energy, in the four ways of counting?*

| Energy per test recording, millions of multiply-adds (µJ) | Operations only | Worst case | Best case within a window | Best case across windows |
|---|---|---|---|---|
| SHD: RadLIF 2×1,024 | 8.5 (1.95) | 1,020 (234.61) | 943 (216.88) | 679 (156.19) |
| SHD: LSTM 695 | 210.2 (48.34) | 8,850 (2,035.52) | 2,200 (506.09) | 1,079 (248.23) |
| SHD: OB 2×1,024 | 69.4 (15.96) | 4,062 (934.37) | 727 (167.29) | 371 (85.39) |
| SSC: LSTM 128 | 10.0 (2.29) | 964 (221.74) | 106 (24.30) | 54 (12.36) |
| SSC: RadLIF 2×274 | 0.7 (0.17) | 78 (17.92) | 60 (13.69) | 40 (9.26) |
| SSC: OB 2×274 | 5.5 (1.26) | 610 (140.41) | 58 (13.45) | 31 (7.12) |

The next table gives the energy ratio, published ÷ other, and what accuracy and energy say together about the published network. "Trade-off" means more accurate for more energy.

| Comparison (accuracy difference) | Operations only | Worst case | Best case within a window | Best case across windows |
|---|---|---|---|---|
| SHD: RadLIF ÷ OB (+10.02) | 0.12: better on both | 0.25: better on both | 1.30: trade-off | 1.83: trade-off |
| SHD: RadLIF ÷ LSTM 695 (+6.65) | 0.04: better on both | 0.12: better on both | 0.43: better on both | 0.63: better on both |
| SSC: LSTM 128 ÷ OB (+11.22) | 1.81: trade-off | 1.58: trade-off | 1.81: trade-off | 1.74: trade-off |
| SSC: LSTM 128 ÷ RadLIF (−4.75) | 13.86: worse on both | 12.40: worse on both | 1.78: worse on both | 1.34: worse on both |

- **SHD.** RadLIF causes 61.8 million spike events per recording (one spike reaching one neuron). LSTM 695 uses 210.2 million connections with a non-zero input (3.4 times as many), and OB 2×1,024 uses 69.4 million (1.1 times as many). In the two best cases, a spike costs 1.58 and 2.40 times as much as a connection. RadLIF's lead is large enough for that against the LSTM, but not against the order-blind network.
- **SSC.** RadLIF 2×274 causes 4.7 million spike events, against 10.0 million such connections in LSTM 128 (2.1 times as many). In the best cases the chip also handles half of these events, those of the input, in the cheaper conventional way.

## 4. Q2b: what is left of "roughly 320 times"

*How much of the estimate is left on an 8-bit chip once memory is counted?*

Bittar and Garner (2022) multiplied about 10 times fewer operations by 32, the cost of a 32-bit multiply-add over a 32-bit addition. Here the comparison is repeated with RadLIF's measured activity and the RNN twin, which has RadLIF's layout with conventional neurons:

| Step | Twin's energy ÷ RadLIF's (range over the seeds) |
|---|---|
| Published estimate, 32-bit prices | 320 |
| Measured activity, same 32-bit prices, operations only | 166.0 (143.2 to 181.0) |
| 8-bit prices, operations only | 46.0 (38.8 to 50.8) |
| The same, with the twin's empty inputs skipped | 38.1 (32.2 to 42.1) |
| Memory counted: worst case | 8.7 (7.3 to 9.6) |
| Memory counted: best case within a window | 3.6 (3.0 to 4.0) |
| Memory counted: best case across windows | 2.4 (2.0 to 2.7) |

- **Activity.** RadLIF causes 6.25 times fewer operations than the twin (61.8 against 386.3 million), not 10, and updating its neurons costs energy too.
- **Precision.** At 8 bits, a multiply-add costs about 7.7 times as much as an addition, not 32 times.
- **Caution.** The twin's outputs are taken as never exactly zero. If rounding turned some of them into zeros, as it did for the LSTM (section 5), the last two values would be smaller.

## 5. The same comparisons at 8 bits

*Do the answers to Q1 and Q2 hold at the precision for which the energy is calculated? This check was designed after the main results were known, with rules fixed before it ran ([METHODS.md, section 8](METHODS.md#8-the-8-bit-check)).*

### Accuracy

| Network | As trained (%) | 16 bits (%) | 8 bits (%) | Change at 8 bits (points) | Counts? |
|---|---|---|---|---|---|
| SHD: RadLIF 2×1,024 | 92.05 | 91.91 | 90.34 | −1.70 (SD 2.02) | no |
| SHD: LSTM 695 | 85.40 | 85.40 | 85.51 | +0.11 (SD 0.30) | no |
| SHD: OB 2×1,024 | 82.03 | 81.78 | 78.90 | −3.13 (SD 1.58) | no |
| SSC: LSTM 128 | 67.37 | 67.35 | 65.06 | −2.31 (SD 0.25) | yes |
| SSC: RadLIF 2×274 | 72.13 | 72.02 | 69.92 | −2.20 (SD 0.65) | yes |
| SSC: OB 2×274 | 56.15 | 55.77 | 55.71 | −0.44 (SD 0.10) | yes |

All four comparisons keep their direction and still count:

| Comparison | Difference as trained (points) | Difference at 8 bits (points) |
|---|---|---|
| SHD: RadLIF − OB | +10.02 (SD 1.51) | +11.44 (SD 1.40) |
| SHD: RadLIF − LSTM 695 | +6.65 (SD 1.68) | +4.83 (SD 2.17) |
| SSC: LSTM 128 − OB | +11.22 (SD 0.86) | +9.35 (SD 0.90) |
| SSC: LSTM 128 − RadLIF | −4.75 (SD 0.17) | −4.87 (SD 1.05) |

- **Uneven losses.** On SHD, RadLIF lost little in three runs, and 3.00 and 4.64 points in the other two. OB 2×1,024 lost accuracy in all five runs and just misses the rule.
- **Where the losses come from.** RadLIF and LSTM 128 lose accuracy because voltages and LSTM states are stored in 8 bits: with 8-bit weights but 16-bit stored values, they lost at most 0.25 points. OB 2×1,024 loses it through its weights, whose rounding alone cost 3.04 points.

### Energy

| Energy ratio, published ÷ other: as trained → at 8 bits | Operations only | Worst case | Best case within a window | Best case across windows |
|---|---|---|---|---|
| SHD: RadLIF ÷ OB | 0.12 → 0.12 | 0.25 → 0.25 | 1.30 → 1.32 | 1.83 → 1.86 |
| SHD: RadLIF ÷ LSTM 695 | 0.04 → 0.12 | 0.12 → 0.12 | **0.43 → 1.29** | **0.63 → 1.81** |
| SSC: LSTM 128 ÷ OB | 1.81 → 1.61 | 1.58 → 1.58 | 1.81 → 1.61 | 1.74 → 1.56 |
| SSC: LSTM 128 ÷ RadLIF | 13.86 → 12.42 | 12.40 → 12.59 | 1.78 → 1.61 | 1.34 → 1.22 |

One answer changes direction, in bold. At 8 bits, 72% of the outputs of LSTM 695 are exactly zero (1.9% as trained), and a chip that skips zeros saves the work behind them. For LSTM 128 the share is 18% (less than 0.01% as trained), too small to change an answer. The few zeros as trained are counted as work, which changes no ratio by more than 2%.

## 6. How the answers depend on the costs

*Added after the main results were known. All ratios in this section are spiking ÷ other.*

### The cost of a memory access

This study uses 5.4 multiply-adds. With all other costs unchanged, the spiking network uses more energy than the other network once a memory access costs more than this many multiply-adds:

| Spiking network against | Worst case | Best case within a window, as trained / at 8 bits | Best case across windows, as trained / at 8 bits |
|---|---|---|---|
| SHD: LSTM 695 | never | never / 3.2 | 9.3 / 2.5 |
| SHD: OB 2×1,024 | never | 3.2 / 3.1 | 2.5 / 2.4 |
| SSC: LSTM 128 | never | never / never | 8.4 / 7.4 |

At 7 nm, a memory access costs about 12 multiply-adds, calculated as for 45 nm from Jouppi et al. (2021, Table 2). Two answers then differ, unless the cost of a register access rises by the same factor:

| Spiking ÷ other, best case across windows | At 5.4: as trained / at 8 bits | At about 12: as trained / at 8 bits |
|---|---|---|
| SHD: RadLIF ÷ LSTM 695 | 0.63 / 1.81 | 1.26 / 3.42 |
| SSC: RadLIF ÷ LSTM 128 | 0.75 / 0.82 | 1.29 / 1.39 |

### Other conditions behind the best cases

| Condition | In this study | What would change |
|---|---|---|
| Cost of a register access | 1 multiply-add, an assumption at 8 bits ([ENERGY_MODEL.md, section 2](ENERGY_MODEL.md#2-the-cost-of-one-step)) | No answer reverses between about 0.7 and 1.8. Below, at 8 bits, the spiking network on SSC loses its lead across windows. Above, RadLIF on SHD no longer uses more energy within a window than OB 2×1,024 or, at 8 bits, the LSTM. |
| Price list | memory 5.4, register 1 | No answer reverses with Dampfhoffer's list for 16 bits (memory 6, register 1) or Gudaparthi's for 8 bits at 28 nm (memory 8.6, register 1.9 on average). |
| 32-bit prices | used only for the "320 times" estimate and this check | RadLIF would use less energy than OB 2×1,024: 0.64 times within a window and 0.72 across windows. The cause is the register price, almost two thirds of a memory access in that list. At one sixth, no answer reverses. |
| Zero inputs | skipped together with their weights | If the weights were still read, RadLIF would use the least energy on SHD within a window: about 0.8 times that of OB 2×1,024 and, at 8 bits, 0.4 times that of LSTM 695. |
| Voltages | read and written in memory for every spike | If four spikes for one neuron shared one read and one write, with two register accesses per spike in between, RadLIF would use up to about 35% less energy on SHD within a window and 48% less across windows. At 8 bits that is 0.84 to 0.96 times the energy of the other two networks. |

The values for 7 nm and in this table were calculated from the formulas and the measured counts. Of these, a notebook prints only the 0.64 and 0.72.

## 7. Q3: order

*How much does each trained network rely on the order in which the events arrive?*

| | In order (%) | Shuffled (%) | Fall (points) | Guessing (%) |
|---|---|---|---|---|
| SHD: RadLIF 2×1,024 | 92.05 | 14.32 | 77.73 | 5.0 |
| SHD: LSTM 695 | 85.40 | 24.07 | 61.33 | 5.0 |
| SHD: OB 2×1,024 | 82.03 | 82.03 | 0.00 | 5.0 |
| SSC: LSTM 128 | 67.37 | 7.33 | 60.05 | 2.9 |
| SSC: RadLIF 2×274 | 72.13 | 10.51 | 61.62 | 2.9 |
| SSC: OB 2×274 | 56.15 | 56.15 | 0.00 | 2.9 |

The fall shows how much these trained networks depend on order, not how much the task needs it. It is not an exact measure, because a shuffled recording is unlike anything seen in training. With its other levels of dropout, LSTM 695 fell by 60.97 to 67.20 points.

## 8. Supporting experiments

*Designed and run after the main results were known, to test whether the answers hold for another task or another kind of spiking neuron. They were not repeated at 8 bits.*

### Word sequences

Three recordings of the words "one", "two" and "three" are joined, and the network must recognise their sequence (27 possible sequences, three seeds). Each recording keeps 33 windows, of 42 ms on SHD and 30 ms on SSC. An order-blind network cannot tell different orders of the same recordings apart. This limits its accuracy, and the limit can be calculated from the test examples.

| Task | Guessing | Order-blind limit | Spiking network | LSTM | OB |
|---|---|---|---|---|---|
| SHD word sequence | 3.7% | 34.76% | RadLIF 2×1,024: 87.09 ± 4.10 | LSTM 695: 50.63 ± 4.21 | OB 2×1,024: 20.85 ± 2.39 |
| SSC word sequence | 3.7% | 37.59% | RadLIF 2×274: 54.83 ± 1.27 | LSTM 128: 69.76 ± 1.05 | not trained |

| Task | Spiking ÷ LSTM energy: operations only | Worst case | Best case within a window | Best case across windows | Accuracy, spiking minus LSTM (points) |
|---|---|---|---|---|---|
| SHD words | 0.040 | 0.115 | 0.429 | 0.629 | +6.65 |
| SSC words | 0.072 | 0.081 | 0.564 | 0.749 | +4.75 |
| SHD word sequence | 0.046 | 0.137 | 0.392 | 0.569 | +36.46 |
| SSC word sequence | 0.108 | 0.162 | 0.544 | 0.689 | −14.93 |

The spiking network used less energy than the LSTM in every way of counting, on every task. Its accuracy depends on the task: on the SSC sequences the LSTM was 14.93 points more accurate, the reverse of single words. The task, the window length and the amount of data changed together, so the cause is not known.

### Simpler spiking neurons

RadLIF's neurons were replaced with plain integrate-and-fire neurons, without connections inside the layers, in a network of the same size (2×1,645; 3,897,065 trainable numbers; five seeds on SHD).

| | RadLIF 2×1,024 | Plain integrate-and-fire 2×1,645 |
|---|---|---|
| Test accuracy (%) | 92.05 ± 0.97 | 77.55 ± 1.23 |
| Spike events per test recording | 61.8 million | 54.5 million |
| Energy, millions of multiply-adds: operations only / worst / within / across | 8.5 / 1,020 / 943 / 679 | 7.2 / 899 / 775 / 550 |

It used 12 to 19% less energy and was 14.50 points less accurate (SD 1.74). Each spike reached fewer neurons, but the layers fired 68% more spikes. In this model, energy follows how many neurons the spikes reach, not how complicated the neuron is.

---

The choices made after the results were known are listed in [DECISION_LOG.md](DECISION_LOG.md), Part 2. The saved runs behind these numbers are in [`results/`](results).

*Initially Drafted by Claude (Anthropic), an AI assistant, from the Student's specifications/inputs, project's notebooks, results and decision log; Student checked each section, edited contents and finalized this document. See [Attributions and AI use](README.md#10-attributions-and-ai-use).*
