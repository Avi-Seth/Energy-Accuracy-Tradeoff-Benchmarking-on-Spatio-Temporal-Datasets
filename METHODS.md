# Methods

This file explains how the study introduced in the [README](README.md) was carried out, in enough detail to repeat it. It follows the order of the work: the data, the networks, the training, the rules set before the runs, the tests, and the energy calculation. The results are in [RESULTS.md](RESULTS.md) and the energy formulas in [ENERGY_MODEL.md](ENERGY_MODEL.md).

## 1. The design in one paragraph

Each dataset has one published network as its accuracy benchmark. Two other networks of the same size are compared with it: one of the other kind (spiking or conventional) and one that cannot use the order of events. All networks on a dataset share one training procedure, and each is trained several times. Their accuracy answers Q1, their activity on the test recordings feeds the energy calculation of Q2 and Q2b, and a test with shuffled time windows answers Q3. A final check repeats the main comparisons with numbers rounded to 8 bits, the precision for which the energy is calculated.

## 2. Data

Both datasets were built by Cramer et al. (2022) to test spiking networks. A model of the inner ear turns each recording of a spoken word into spikes on 700 input channels. Each recording is cut into 100 time windows, and the spikes of each channel are counted in each window. A spike after the last window is counted in the last one.

| | SHD (Spiking Heidelberg Digits) | SSC (Spiking Speech Commands) |
|---|---|---|
| Words | the digits zero to nine in English and German (20 classes) | 35 words from Speech Commands (Warden, 2018) |
| Recordings | 8,156 training, 2,264 test | 75,466 training, 9,981 validation, 20,382 test |
| Time windows | 100 of 14 ms | 100 of 10 ms |
| Input spikes per test recording | 8,229.4 | 8,468.6 |
| Input cells with at least one spike, out of 70,000 | 5,604.3 | 6,670.6 |

An input cell is one channel in one window. About 92% of the cells on SHD and 90% on SSC are empty. This matters for energy, because a chip can skip empty cells.

Two remarks on SHD. The files hold 8,156 training and 2,264 test recordings, not the 8,332 and 2,088 given in the dataset's description on IEEE DataPort (both pairs total 10,420); I did not find the cause. And 1,840 of the test recordings come from two speakers who are not in the training set.

## 3. Networks

The comparisons follow from the questions. Q1a needs a network that cannot use order, Q1b a network of the other kind, and both must match the benchmark in size. Size means the number of trainable numbers: weights and other learned parameters.

| Role | SHD | SSC |
|---|---|---|
| Published network (benchmark) | **RadLIF 2×1,024**, spiking: 3,895,356 | **LSTM 128**, conventional: 428,963 |
| Q1b: same size, the other kind | LSTM 695, conventional: 3,897,580 | RadLIF 2×274, spiking: 430,011 |
| Q1a: same size, order-blind | OB 2×1,024: 3,889,172 | OB 2×274: 428,297 |
| Q2b: energy only, trained only in pilots | RNN twin 2×1,024: 3,887,144 | none |

The largest difference in size is 0.24%. The benchmark is spiking on SHD and conventional on SSC. The notebooks and result files call the published LSTM "Cramer LSTM 128".

- **RadLIF** (Bittar and Garner, 2022) has two hidden layers of spiking neurons. Each neuron keeps a voltage and an adaptation variable, sends a spike when its voltage crosses a threshold, and is connected to the other neurons of its own layer. A readout without spikes adds up its outputs over the windows. "2×1,024" means two hidden layers of 1,024 neurons.
- **LSTM** is a conventional recurrent network that reads the windows in order. LSTM 128 gives its answer after the last window. LSTM 695 gives an answer in every window and adds the answers up.
- **OB (order-blind)** processes every window on its own with the same two layers, then combines the windows by their mean and their maximum, which do not depend on order. One more layer and a readout follow. The idea comes from networks for unordered sets (Zaheer et al., 2017). It is a reference of the same size, not an attempt at the best possible order-blind accuracy.
- **RNN twin** has RadLIF's layout with ordinary (sigmoid) neurons instead of spiking ones. It repeats Bittar and Garner's comparison for Q2b. In two pilot runs it learned poorly with RadLIF's settings (51.2% and 55.3% accuracy on the test recordings), so it was not trained in the main runs and no accuracy is compared. Its energy does not need training: its outputs are taken as never exactly zero, so the work follows from its layout and the input data.

## 4. Training

On each dataset, every network was trained with the same procedure: the same loss (cross-entropy), optimiser, learning rate, batch size and number of epochs. The procedure follows the published network where its authors describe it, and the rest was fixed before the runs. Each network kept its own internal design, including its normalisation and dropout. No search was made for settings that raise accuracy, so the accuracies are not the best that each network could reach. A shared procedure can favour the published network.

| | SHD, following RadLIF (Bittar and Garner, 2022) | SSC, following the LSTM (Cramer et al., 2022) |
|---|---|---|
| Optimiser and learning rate | Adam, 0.01, multiplied by 0.7 after 10 epochs without a better validation accuracy | Adamax, 0.002 (Keras 2.3.0's default) |
| Batch size | 128 (the default of SpArch, their code) | 128 |
| Epochs | 60; the epoch with the best validation accuracy is kept | 60; the last epoch is kept (this study's choice) |
| Random starts (seeds) | five: 13, 29, 43, 61, 73 | three: 13, 29, 43 |

Neither publication states the number of epochs for its network. Cramer et al. also do not state the batch size of their LSTM (Keras's default is 32) or which epoch they kept. These values were therefore chosen for this study.

**Scaling the inputs.** All networks receive the same counts. The LSTMs and the order-blind networks first scale each channel with its mean and standard deviation, measured on the recordings used for training. RadLIF uses the counts as they are, as in its authors' code. The scaling can be folded into the weights and biases of the first layer, so an empty cell is still a zero input in the energy calculation.

LSTM 695 was trained with input dropout 0, 0.2, 0.5 and 0.7. The main comparison uses 0.2, the value in Cramer et al.'s LSTM, and this was fixed before the runs.

**Validation recordings.** SHD has no validation set, so 816 training recordings, a random 10% of each class, were set aside as one (seed 2027; the notebooks call them held-out recordings). They decided which epoch to keep and when to lower the learning rate. SSC comes with a validation set, but nothing was chosen on it: the last epoch is kept, and the validation accuracy is reported as a check. The only exception is the extra run of section 5. In the main runs, the test recordings were used only after training, to measure the finished networks. This departs on purpose from the published RadLIF result, whose epoch was chosen on the test recordings.

## 5. Rules set before the runs

- **When an accuracy difference counts.** For each seed $`s`$, let $`d_s`$ be the benchmark's test accuracy minus the other network's, in points. Let $`\bar d`$ be the mean of these differences and $`s_d`$ their sample standard deviation. A difference counts only if $`\lvert \bar d \rvert > 2\,s_d`$.
- **When an energy difference counts.** The energy ratio is $`R = E_{\text{published}} / E_{\text{other}}`$, with $`E`$ the energy per test recording. It is worked out seed by seed and then averaged. A ratio between 0.9 and 1.1 counts as "about equal".
- **Competence.** A network is interpreted only if it gets at least halfway from guessing to perfect on its own training recordings (52.5% on SHD, 51.4% on SSC). Every run passed.
- **A check on the shared procedure.** If RadLIF 2×274 averaged below 73.25% on SSC, one extra run would use the settings of RadLIF's own authors. It averaged 72.13%, so the extra run was made; it is reported separately.
- **Reporting.** Every planned run is reported, whatever its result: 56 runs, including the extra one.

## 6. The test of order (Q3)

Each trained network is tested again with the 100 windows of every test recording in a random order, without further training. The more its accuracy falls, the more it was relying on order. The fall is not an exact measure, because a shuffled recording is unlike anything seen in training. The order-blind networks must not change, which also checks the code.

## 7. The energy calculation (Q2 and Q2b)

Energy is calculated, not measured. Every network is charged on the same imagined 8-bit chip. The calculation has three parts:

1. **Count the work.** On the test recordings, count the spikes of each spiking layer, or the non-zero values entering each conventional layer.
2. **Price the work.** Costs are relative to one multiply-add: a memory access costs 5.4, a register access 1 and an addition 0.13. The costs of memory and addition come from published prices for a 45 nm chip (Horowitz, 2014). The cost of a register follows Dampfhoffer (2023), who uses it for a 16-bit chip.
3. **Decide which accesses go to memory.** This gives the four ways of counting: operations only, worst case, best case within a window, and best case across windows.

[ENERGY_MODEL.md](ENERGY_MODEL.md) defines the four ways, derives every formula and works through examples.

## 8. The 8-bit check

The networks were trained and tested with 32-bit numbers, but the energy is calculated for a chip that stores 8-bit numbers. The check asks whether the answers to Q1 and Q2 hold at that precision. It was designed after the main results were known, and its rules were fixed before it ran.

**What was done.** The three networks of the main comparisons on each dataset were trained again with the same code, settings and seeds, because the first set had not been saved. They were then tested in six passes:

| Pass | Weights | Stored values (states) | Purpose |
|---|---|---|---|
| A | 32 bits | 32 bits | the network as trained; must repeat the reported accuracy |
| A2 | 32 bits | 32 bits | rebuilt without rounding; must give the same answers as A |
| B | 8 bits | 32 bits | effect of rounding the weights |
| C | 8 bits | 16 bits | adds rounding of the states, to 16 bits |
| **D** | **8 bits** | **8 bits** | **what the imagined chip stores: the main check** |
| E | 16 bits | 16 bits | tells the effect of 8-bit steps from the effect of clipping |

**How numbers were rounded.** Rounding was applied after training, with no further training. First, batch normalisation and the input scaling were folded into the weights and biases, which gives the same network. Each weight matrix has one step size: its largest weight divided by 127 at 8 bits, or by 32,767 at 16 bits. The states (voltages, adaptation, LSTM memory and outputs, layer outputs) are rounded each time they are stored. The range of each state covers 99.99% of its sizes on 512 training recordings, and values beyond it are clipped; this is one of the standard ways to choose a range ([Wu et al., 2020](https://arxiv.org/abs/2004.09602)). In the trained RadLIF networks, about half of the neurons have constants that let their voltage grow without limit below the threshold, so only the stable neurons set the range. The learned constants of RadLIF's neurons are rounded to 256 levels at 8 bits. Biases, running sums, activation functions and inputs were not rounded.

**Controls.** Pass A repeated the reported accuracy of all 24 runs exactly. Pass A2 gave the same answer as pass A on every test recording.

**What it can show.** Rounding after training is a harsh test. If accuracy holds, 8 bits is enough. If it falls, the fall is an upper limit on what a careful 8-bit design would lose.

## 9. Pilots, runs and software

Two pilots on SHD came before the main runs. They led to two changes: the SHD validation set became a random 10% of each class instead of whole speakers, and the RNN twin is used for energy only. The pilots also measured accuracy on the test recordings, in four runs after every epoch. Their results are not mixed with the main runs, and their notebooks are not included here.

| Notebook | Runs | Training time on an NVIDIA L4 GPU |
|---|---|---|
| Main runs, SHD | 40 | about 2.4 hours |
| Main runs, SSC | 16 | about 11.5 hours |
| 8-bit check, SHD | 15 | about 1.9 hours |
| 8-bit check, SSC | 9 | about 8 hours |

The 56 main runs include two small order-blind networks (OB 2×128, with and without input dropout; 16 runs). They are not of the benchmarks' size, so no comparison or figure uses them. Without dropout they scored 74.23% on SHD and 50.24% on SSC; with dropout, 76.70% and 61.98%. The last is 5.83 points above OB 2×274. Their runs are in the saved results.

All notebooks are written in Python, and those that train networks use PyTorch. They and the results notebook were run on Google Colab; `6_figures.ipynb` only draws figures from the saved results. Three supporting experiments, added after the main results, have their own notebooks; [RESULTS.md](RESULTS.md) describes them. The two 8-bit notebooks name the training notebooks as they were called while the project was running: `SHD_runs_2026-12-23_0121UTC.ipynb` is now `1_train_SHD.ipynb`, and `SSC_runs_2026-12-23_0121UTC.ipynb` is `2_train_SSC.ipynb`.

---

*Initially drafted by Claude (Anthropic), an AI assistant, using my inputs, the project's notebooks and the decision log. I checked all sections, edited and finalized them. See [Attributions and AI use](README.md#10-attributions-and-ai-use).*
