# How this project came about, and how it changed

This file gives the background to the study introduced in the [README](README.md): where the question came from, which practices I carried over from UCLA COSMOS, and how the study took its present form.

## 1. Where the question comes from

At UCLA COSMOS 2026 (Cluster 1, Brain-Inspired Computing; mentor Prof. H. Tad Blair), I compared a single spiking neuron with a one-layer conventional network of the same size, 85 trainable numbers each. The task was small: deciding whether a handwritten digit is a 3, from 84 features of each image. My energy model followed Dampfhoffer et al. (2023) and included memory accesses. In units of one multiply-add, a connection cost 22.6 and a spike reaching the neuron 16.33, which is the worst case of the present study. With this model, the spiking neuron used 2.19 times the energy of the conventional network when it saw all 30 time steps. It used less energy only when it decided faster: after 13 of the 30 steps it used 0.95 times the energy and was 0.53 points less accurate. The saving was small, and it came with a loss of accuracy.

I wanted to go deeper into the energy advantage of spiking networks with full-size published networks, on datasets made for them. At COSMOS I had considered SHD, but it did not allow a comparison with the same number of inputs as my 784-input baseline. This project takes the question to published networks on SHD and SSC.

## 2. Practices I carried over from COSMOS

| At COSMOS | In this project |
|---|---|
| A control group and an experimental group, matched in inputs, size, data splits and training | Each published network is compared with networks of the same size, trained on the same recordings with the same training procedure |
| Several random starts for each setting, reported as mean and standard deviation | Five on SHD and three on SSC, with a fixed rule for when a difference counts |
| A research question with a stated target | Rules for accuracy, energy and reporting, fixed before the runs |
| An energy model that includes memory accesses, in relative units, applied to measured activity | The same idea for full networks, in three memory scenarios and an operation count |
| Checking that the data did not make the comparison easy for one side | Checking that the energy counting does not favour one side: zeros are treated alike, every network is charged on the same chip, and the main comparisons are repeated at 8 bits |
| Varying one setting to see where the trade-off changes | Four ways of counting energy, a range of memory costs, and four dropout levels for LSTM 695 |
| Limitations stated; energy described as modelled, not measured; AI use stated | The same |

## 3. The earlier version, and why it was replaced

An earlier, wider version of this project (November 2026, 428 training runs) asked a different question: *to what extent do networks use the order of events, and what does the extra accuracy cost in energy?* It compared each network with the best of seven or eight order-blind designs and trained every order-using network a second time on shuffled windows. It was hard to follow, and energy came second. I also realized that so many order-blind networks were cluttering the project and were not central to the energy question.

In December I narrowed the study to accuracy and energy, built around published networks. The earlier version is kept in the folder [`november_2026_version`](november_2026_version). Its files are unchanged, except for a note and four corrected links in its README.

The last column of the two tables points to the [decision log](DECISION_LOG.md).

### What changed in the design

| | Earlier version (November 2026) | This version | Why (decision log) |
|---|---|---|---|
| Main question | How much networks use the order of events | What each published network's accuracy costs in energy; order is a supporting question | To focus on energy and accuracy, with published networks as benchmarks and less run time (D01, D08) |
| Reference | The best order-blind design | One published network per dataset | Everything on a dataset follows one benchmark (D02) |
| Networks | Many sizes and designs | Two networks of the same size per benchmark, plus the RNN twin for energy only | To see what the extra accuracy costs at equal size (D06, D07, D09) |
| Input | SHD in two time settings | One time setting per dataset, the published network's | One setting per dataset (D03, D04) |
| Test of order | Every network trained again on shuffled windows | Trained networks tested on shuffled windows | Order became a supporting question (D08) |
| Size | 428 runs, about 19 GPU hours | 56 main runs, about 14 GPU hours, plus supporting experiments and the 8-bit check | Less run time for the main question (D01) |

### What changed in the energy counting

| | Earlier version | This version | Why (decision log) |
|---|---|---|---|
| Ways of counting | Worst case, best case within a window, best case across windows | The same three, plus operations only | To test the "roughly 320 times" estimate, which counts operations only (D20, D35) |
| Zeros in the best cases | An empty input cell still paid for reading its weight; values inside a network counted as non-zero | A zero input costs nothing per connection; zeros inside order-blind networks are counted | Dampfhoffer's own best case skips zeros, and a silent spiking neuron already costs nothing (D39) |
| A non-spiking network with RadLIF's layout | none | The RNN twin, for energy only | It is the kind of network in Bittar and Garner's estimate (D29) |
| When an energy difference counts | not fixed in advance | A ratio from 0.9 to 1.1 is "about equal" | So that a ratio is not judged after it is seen (D31) |

The rule for zeros matters for one comparison. With the earlier rule, RadLIF would use 0.64 times the energy of OB 2×1,024 within a window and 1.14 times across windows. With the rule used here it uses 1.30 and 1.83 times. I chose the rule after the earlier version's results were known but before this version's runs. Every other main answer is the same under both rules. Because of this change, energies from the two versions should not be compared with each other. These numbers were calculated from the formulas in [ENERGY_MODEL.md](ENERGY_MODEL.md) and the measured counts; they are not in the notebooks.

## 4. What was added after the main runs

The main runs finished on 23 December 2026. After that, four questions led to further work:

| Question | What was added | Decision log |
|---|---|---|
| Do the answers hold when the task needs order, or when the spiking neurons are simpler? | Three supporting experiments | D42 to D48 |
| The networks were tested at 32 bits, but the energy is for an 8-bit chip. Do the answers hold at 8 bits? | The 8-bit check on both datasets | D52, D53 |
| How should conclusions be stated when the chip is imagined? | Broad directions, each with how far it carries, instead of one headline number | D54 |
| Should costs be given in the prices of one chip, or relative to each other? | Costs in multiply-adds, and a test of other memory costs | D56 |

Each of these was added after the main results were known, and [RESULTS.md](RESULTS.md) labels them so. The wording of Q3 also changed then: from whether each network relies on order to how much. What was measured stayed the same. The 8-bit check turned one energy answer on SHD, and the range of memory costs showed how far each answer carries.

---

*Initially drafted by Claude (Anthropic), an AI assistant, using Student's inputs, project's notebook and the decision log; Student checked all sections, edited and finalized. see [Attributions and AI use](README.md#10-attributions-and-ai-use).*
