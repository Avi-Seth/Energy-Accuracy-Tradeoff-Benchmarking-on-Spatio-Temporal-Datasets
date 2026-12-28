# References

The sources of the study introduced in the [README](README.md), and what the project takes from each. Every title is a link to its source.

## 1. Main sources

| Source | What this project takes from it |
|---|---|
| Cramer et al. (2022). [The Heidelberg spiking data sets for the systematic evaluation of spiking neural networks](https://doi.org/10.1109/TNNLS.2020.3044364) | The SHD and SSC datasets; the published LSTM for SSC, with its settings and accuracy (75.0% in the text; 73.0% in Table 1, trained with a different loss); the main dropout level of LSTM 695. SSC is made from the recordings of [Speech Commands](https://arxiv.org/abs/1804.03209) (Warden, 2018) |
| IEEE DataPort. [Heidelberg Spiking Datasets](https://doi.org/10.21227/51gn-m114) | The split sizes in the datasets' description, and their licence |
| Bittar and Garner (2022). [A surrogate gradient spiking baseline for speech command recognition](https://doi.org/10.3389/fnins.2022.865897) | RadLIF, its equations and settings; its 94.62% on SHD; 73.25% on SSC with a smaller RadLIF, used in one of the rules; the "roughly 320 times less energy" estimate tested in Q2b |
| Idiap Research Institute. [SpArch](https://github.com/idiap/sparch) | The authors' code for RadLIF, adapted in the notebooks (BSD-3-Clause licence), and its default batch size |
| Dampfhoffer (2023), PhD thesis, chapters 3 and 4. [Models and algorithms for implementing energy-efficient spiking neural networks on neuromorphic hardware at the edge](https://theses.hal.science/tel-04331152) | The point that most of the energy goes to memory accesses; one imagined chip for all networks; three of the four ways of counting energy, including a best case that skips zero inputs; the voltage kept in memory; the cost of a register access (Table 3.1); an earlier comparison on SHD and SSC by counting operations |
| Dampfhoffer et al. (2023). [Are SNNs really more energy-efficient than ANNs? An in-depth hardware-aware study](https://doi.org/10.1109/TETCI.2022.3214509) | The published article on chapter 3 of the thesis. My COSMOS project already used its energy approach |
| Horowitz (2014). [Computing's energy problem (and what we can do about it)](https://doi.org/10.1109/ISSCC.2014.6757323) | The 45 nm prices of arithmetic and memory behind the relative costs (Figure 1.1.9), and the much higher cost of external memory |
| Jouppi et al. (2021). [Ten lessons from three generations shaped Google's TPUv4i](https://doi.org/10.1109/ISCA52012.2021.00010) | 7 nm prices (Table 2), used to test how the answers depend on the cost of memory (README sections 5 and 6.4) |
| Zaheer et al. (2017). [Deep Sets](https://arxiv.org/abs/1703.06114) | The idea behind the order-blind networks: the time windows are treated as a set, without an order |
| Seth (2026). [UCLA-COSMOS-SNN-Energy-efficiency](https://github.com/Avi-Seth/UCLA-COSMOS-SNN-Energy-efficiency) | My COSMOS project, from which the question and the energy approach come |

## 2. Chips and designs named in the README

The first five show that the memory scenarios are reasonable; I did not study them in detail. The last one points to a direction for further work.

| Source | What it shows |
|---|---|
| **Eyeriss.** Chen et al. (2017). [Eyeriss: an energy-efficient reconfigurable accelerator for deep convolutional neural networks](https://doi.org/10.1109/JSSC.2016.2616357) | A built chip that switches off its weight read and multiplier for zero inputs |
| **EIE.** Han et al. (2016). [EIE: efficient inference engine on compressed deep neural network](https://arxiv.org/abs/1602.01528) | A design, not manufactured, that skips the weights of zero inputs |
| **NorthPole.** Modha et al. (2023). [Neural inference at the frontier of energy, space, and time](https://doi.org/10.1126/science.adh1174) | A chip that keeps all weights on the chip |
| **Loihi 2.** Mészáros et al. (2025). [A complete pipeline for deploying SNNs with synaptic delays on Loihi 2](https://arxiv.org/abs/2510.13757) | Spiking networks with 8-bit weights run on Intel's chip, on SHD and SSC |
| **ReckOn.** Frenkel and Indiveri (2022). [ReckOn: a 28nm sub-mm² task-agnostic spiking recurrent neural network processor enabling on-chip learning over second-long timescales](https://doi.org/10.1109/ISSCC42614.2022.9731734) | A built spiking processor, with a measured energy per synaptic operation of the same order as the model's |
| Xu et al. (2024). [Optimizing event-based neural networks on digital neuromorphic architecture: a comprehensive design space exploration](https://doi.org/10.3389/fnins.2024.1335422) | Handling several spikes together lowers the cost of reading and writing the voltage (in simulation) |

---


