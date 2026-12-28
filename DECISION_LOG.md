# Decision log

This log lists the design decisions of the study introduced in the [README](README.md), with the reason for each. The numbers are those used in [HISTORY.md](HISTORY.md) and in the notebooks. Decisions that belong together, or that replaced each other, share a row. D34, D37 and D50 are left out, because they concerned the layout, the upload and the wording of the files, not the study. All dates are in December 2026.

The main runs finished on 23 December. Part 1 gives the decisions made before them, and Part 2 those made after their results were known. The decisions of the earlier version are in [its README](november_2026_version/README.md).

## Part 1. Before the main runs (21 to 23 December)

### Questions and networks

| No. | Decision | Reason | Date |
|---|---|---|---|
| D01 | The main question is what the accuracy of published networks costs in energy. The order of events becomes a supporting question. | To focus on energy and accuracy, with published networks as benchmarks and less run time. | 21 |
| D02 | Each dataset has one published network as its benchmark: RadLIF 2×1,024 (Bittar and Garner, 2022) on SHD, and LSTM 128 (Cramer et al., 2022) on SSC. | All comparisons on a dataset then follow one benchmark. One benchmark is spiking, the other conventional. | 21 |
| D03, D04 | Each dataset has one input setting, following its benchmark: 100 windows of 14 ms on SHD, and 100 windows of 10 ms on SSC. | A second setting on SHD, as in the November version, would double the work and give two answers. | 21 |
| D06, D09 | Each benchmark is compared with a network of the other kind and the same size: LSTM 695 on SHD, and RadLIF 2×274 on SSC. | A difference then cannot simply come from one network being bigger. The published LSTM (128 cells) is about nine times smaller than RadLIF 2×1,024. | 21 |
| D07, D24 | Each benchmark is also compared with an order-blind network of the same size: OB 2×1,024 on SHD, and OB 2×274 on SSC. | It is a reference for what can be recognised without using order, not an attempt at the best possible accuracy. | 21 |
| D08 | Reliance on order (Q3) is tested by shuffling the time windows of the test recordings, without training again. The study claims only that a trained network relies on order, not that accuracy needs it. | Order is a supporting question. The stronger claim would need networks trained on shuffled windows, and more controls. | 21 |
| D10 | No other network of the November version is trained again. | To keep the study focused. | 21 |
| D11, D27, D29 | A non-spiking network with RadLIF's layout, the RNN twin, is used for energy only, to test the estimate of "roughly 320 times less energy". | It learned poorly with RadLIF's settings in both pilots (51.2% and 55.3%), although its code passed a check (D27). Its energy follows from its layout and the input, without training. | 21, 22 |
| D12 | Two small order-blind networks (2×128, with and without dropout) are trained on each dataset as well. | As supporting networks, chosen by their design and not by earlier test results. See D45. | 21 |
| D30, D40 | The questions are accuracy (Q1), energy (Q2), what is left of the "320 times" estimate (Q2b), and reliance on order (Q3). | They continue from the COSMOS project, and test the published estimate with memory counted. | 22, 23 |
| D33 | The literature was searched before the main runs. The README makes no claim to be the first study of its kind. | Spiking and conventional networks had already been compared on these datasets by counting operations. | 22 |

### Training and testing

| No. | Decision | Reason | Date |
|---|---|---|---|
| D05, D15, D16 | In the main runs, choices are made on validation recordings only, and the test recordings are used only after training. | The published SHD result chose its epoch on the test recordings, which makes the test accuracy too optimistic. On SSC nothing is chosen: the last epoch is kept. | 21 |
| D13 | All networks on a dataset share one training procedure. It follows the benchmark where its authors describe it, and the rest was fixed before the runs. No search is made for settings that raise accuracy. | Differences then come from the networks, not from their settings. The shared procedure can favour the benchmark. | 21 |
| D14, D26 | On SHD, which has no validation set, a random 10% of each class is set aside as one. | The first rule (D14) set aside whole speakers. In the first pilot it gave unsteady validation results, and OB 2×1,024 kept epoch 8 of 60. | 21, 22 |
| D17 | Five random starts on SHD and three on SSC. An accuracy difference counts only if its mean is more than twice its standard deviation. | The rule is fixed in advance. Five starts on SSC would have added an estimated 5 to 8.5 GPU hours. | 21 |
| D18 | LSTM 128 is trained as planned, and the gap to its published accuracy is reported. | In November it had reached 67.3%, against a published 75.0%. A possible remedy, a smaller batch size, would have taken an estimated 30 to 50 hours. | 21 |
| D19 | The numbers of SHD recordings are those counted in the files: 8,156 for training and 2,264 for testing. | The dataset's description gives 8,332 and 2,088. The cause of the difference was not found. | 21, 22 |
| D21 | PyTorch's compiling, which speeds up training, is used for a network only if it gives the same scores and is faster. | To save time without changing results. It was used for LSTM 128 and not for RadLIF 2×274. | 21 |
| D23 | The plan is fixed after two pilots on SHD, and before the main runs. | The pilots could then correct the plan. They led to D26 and D29. | 21 |
| D25, D28, D36 | LSTM 695 is trained with input dropout 0, 0.2, 0.5 and 0.7. All four are reported, and the main comparison uses 0.2. | 0.2 is the value in the LSTM of Cramer et al. No result can change which level is the main one. | 21, 22 |

### Energy

| No. | Decision | Reason | Date |
|---|---|---|---|
| D20 | Energy is counted in four ways, side by side: operations only, worst case, best case within a window, and best case across windows. | The answer can change with the way of counting, so no single one is made the headline. | 21 |
| D31 | An energy ratio between 0.9 and 1.1 counts as "about equal". | The rule is fixed in advance, so that a ratio is not judged after it is seen. | 22 |
| D32, D39 | In both best cases, a zero input costs nothing per connection, not even the reading of its weight. Zeros inside the order-blind networks are counted as well. | Dampfhoffer's best case skips zeros, and a silent spiking neuron already costs nothing. This replaced a first rule (D32) after the November results were known, and it changed the direction of one comparison on SHD ([HISTORY.md](HISTORY.md), section 3). | 22, 23 |
| D35 | Costs are those of 8-bit numbers, also when the "320 times" estimate is tested. | One set of costs for the whole study. The estimate used 32-bit costs, which do not apply to an 8-bit chip. | 22 |

### Rules for reporting (D22, D38; 22 December)

- Every planned run is reported, whatever its result.
- A network that does not learn its own training recordings well enough is reported but not interpreted ([METHODS.md](METHODS.md), section 5).
- If RadLIF 2×274 averages below 73.25% on SSC, one extra run uses the settings of its authors. It averaged 72.13%, so the extra run was made.
- The accuracy of LSTM 128 is shown next to its published values, 75.0% and 73.0%.
- Pilot results are never mixed with the main runs.
- The number of random starts is not reduced after results are seen.

## Part 2. After the main results were known (24 to 27 December)

These decisions did not change any measured result of the main runs.

### Added experiments and checks

| No. | Decision | Reason | Date |
|---|---|---|---|
| D42, D43, D51 | A test with three joined words, in which the network names the middle one, is run on SHD. It is left out of the README and RESULTS.md. | It adds little to the word-sequence test (D44) and agrees with it: RadLIF 2×1,024 reached 87.32%, LSTM 695 58.35% and OB 2×1,024 22.80%, and RadLIF used less energy than the LSTM in all four ways of counting. | 24, 26 |
| D44 | A word-sequence test on SHD: three spoken words are joined, and the network must name their sequence. | To check whether the comparison with an order-blind network is still sound when order decides the answer. | 24 |
| D46 | A network of simpler spiking neurons (plain integrate-and-fire), of RadLIF's size, is tested on SHD. | To see whether simpler neurons lower the energy spent on memory, and what that costs in accuracy. | 24 |
| D47 | The word-sequence test is repeated on SSC, with LSTM 128 and RadLIF 2×274. | On SHD, only the spiking network was a published design. On SSC, the published design is the LSTM. | 25 |
| D52 | 8-bit costs are kept for every result. 32-bit costs appear only with the "320 times" estimate and in one check. | One set of costs, as in Dampfhoffer's model. With 32-bit costs, one of the four comparisons would change direction ([RESULTS.md](RESULTS.md), section 6). | 26 |
| D53 | The networks of the main comparisons are trained again, and tested with weights and stored values rounded to 8 bits. The rules were fixed before these runs. | Accuracy had been measured with 32-bit numbers, but energy is calculated for 8-bit ones. The check changed the direction of one energy comparison on SHD ([RESULTS.md](RESULTS.md), section 5). | 26, 27 |

### Analysis and report

| No. | Decision | Reason | Date |
|---|---|---|---|
| D40 | Q3 asks how much a network relies on order, instead of whether it does. | The test gives the size of a fall in accuracy, not a yes or no. What is measured did not change. | 27 |
| D41 | Zeros are skipped also when only operations are counted. The table for the "320 times" estimate keeps an extra row without skipping. | The same treatment as in the best cases. The extra row follows the authors' own way of counting. No answer changes. | 25 |
| D45 | The two small order-blind networks (D12) are left out of the analysis. Their accuracies are in [METHODS.md](METHODS.md), section 9, and their 16 runs stay in the saved results. | The questions compare networks of the same size. This was decided after the results were known, and it replaced a rule of 22 December to report them beside the same-size network. On SSC, the LSTM's lead over the better one is 5.39 points, against 11.22 over OB 2×274. | 24 |
| D48, D55 | The README and its linked files are the report. The supporting experiments are marked as added after the main results. | One report, in the same place as the code. Planned and added work can be told apart. | 25, 27 |
| D49 | In every figure, each kind of network has its own shape as well as its own colour. | The kinds are easier to tell apart, also for colour-blind readers. | 25 |
| D54 | Conclusions are stated as broad directions, each with how far it carries. The numbers are in the figures and in RESULTS.md. | The chip is imagined, and one energy answer had changed at 8 bits. | 27 |
| D56 | Costs are given relative to one multiply-add. The prices in picojoules are given once, as their source. | Every comparison is a ratio, so none changes. The cost of a memory access becomes visible and can be varied. | 27 |

---

*Summarized by Claude (Anthropic), an AI assistant, from the project's chat records; see [Attributions and AI use](README.md#10-attributions-and-ai-use).*
