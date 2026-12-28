# How much energy do spiking neural networks really save?

An independent project, following my UCLA COSMOS 2026 work on spiking neural networks (SNNs). 
The earlier version (November 2026, 428 runs) is in [`november_2026_version`](november_2026_version).

## 1. Summary

**The problem.** Spiking neural networks are often said to use far less energy than conventional ones. One published estimate is "roughly 320 times less energy" (Bittar and Garner, 2022). Many of these claims count only arithmetic and leave out the energy of reading and writing memory. This project asks how much of the advantage is left once memory is counted, and what a network's accuracy costs in energy.

**What this project contributes.** It is a like-for-like comparison of accuracy and energy, with memory included. I took two published networks as accuracy benchmarks, each on a dataset of spoken words made for spiking networks: a spiking network, RadLIF, on SHD (Spiking Heidelberg Digits), and a conventional one, an LSTM, on SSC (Spiking Speech Commands). Each is compared with two networks of the same size: one of the other kind, and one that cannot use the order of events (order-blind). All networks on a dataset share one training procedure. Their energy is calculated from their measured activity, on the same model of an 8-bit chip: first without memory accesses, then in three memory scenarios that resemble variations in hardware design. Because the networks were trained with 32-bit numbers, I also tested them at 8 bits.

**What it found.**

- **Memory access has a significant energy cost, and should be counted.** With measured activity and 8-bit numbers, 46 of the "roughly 320 times" are left. With memory counted as well, 2.4 to 8.7 are left, depending on the memory scenario.
- **What matters is how often the chip has to go back to memory.** With the networks as trained, and every number fetched from memory each time, the spiking networks used 9 to 12 times less energy than LSTMs of the same size. When the chip keeps some numbers right next to the arithmetic units, this lead shrank to 1.3 to 2.3 times, and on SHD the order-blind network used less energy than the spiking one. The reason is that, in this model, a spiking neuron's voltage is still read from and written to memory for every spike it receives.
- **Number precision can change the answer.** At 8 bits every accuracy comparison kept its direction. On SHD, however, about 72% of the LSTM's outputs became exactly zero, and a chip can skip the work behind a zero. If the chip also keeps numbers right next to its arithmetic units, the LSTM then used less energy than the spiking network.
- **Accuracy and energy have to be judged together, for each use case.** The spiking network was more accurate than this study's LSTM of the same size, by 6.65 points on SHD and 4.75 points on SSC, but it was not always the cheapest.

All energies are calculated, not measured. They compare networks with each other; they do not predict the energy of a particular device.

## 2. Research questions

The project grew out of my work at UCLA COSMOS 2026. There I compared a single spiking neuron with a conventional network of the same size, using an energy model that included memory. The spiking neuron saved energy only when it was able to decide faster, without seeing all the time steps, and that cost some accuracy. I wanted to go deeper into the SNN energy advantage question with full-size published networks, using datasets made for spiking networks.

Published estimates suggest a much larger saving. Bittar and Garner (2022) estimated that their spiking network of recurrent adaptive leaky integrate-and-fire (LIF) neurons, RadLIF, uses "roughly 320 times less energy" than a non-spiking network of the same size: about 10 times fewer operations, each about 32 times cheaper. That estimate counts arithmetic only. Dampfhoffer (2023) points out that, in chips built for neural networks, most of the energy goes to memory accesses instead. I decided on the following questions for this study:

- **Q1 (accuracy).** How much more, or less, accurate is each published network than (a) a same-size network that cannot use the order of events, and (b) a same-size network of the other kind, spiking or conventional?
- **Q2 (energy).** What does each accuracy difference cost, or save, in energy, when only operations are counted and in each of three memory scenarios?
- **Q2b.** When memory access costs are applied to the calculation of Bittar and Garner (2022), how much of the "roughly 320 times" energy saving is left on an 8-bit chip?
- **Q3 (supporting).** How much does each trained network rely on the order in which the events arrive?

Sections 3 and 4 explain how the networks were chosen and compared (Q1 and Q3), and section 5 how their energy was counted (Q2 and Q2b). The answers follow in section 6.

## 3. The networks compared

Asking what accuracy costs needs a trustworthy accuracy to start from. I therefore used one published network per dataset as the benchmark, and compared it with two others of the same size, so that a difference cannot simply come from one network being bigger. "Same size" means the same number of trainable numbers, to within 0.25%.

| Dataset | Role | Network | Architecture | Trainable numbers | Published accuracy |
|---|---|---|---|---|---|
| SHD | Benchmark | **RadLIF 2×1,024, spiking (Bittar and Garner, 2022)** | 2 recurrent hidden layers of 1,024 neurons, readout | 3,895,356 | 94.62% |
| SHD | Q1a: cannot use order | OB 2×1,024, conventional | 2 layers of 1,024 in each window, mean and maximum over the windows, 1 more layer of 1,024, readout | 3,889,172 | none |
| SHD | Q1b: other kind | LSTM 695, conventional | 1 layer of 695 cells, readout in every window | 3,897,580 | none |
| SSC | Benchmark | **LSTM 128, conventional (Cramer et al., 2022)** | 1 layer of 128 cells, readout after the last window | 428,963 | 75.0% in the text, 73.0% in their Table 1 |
| SSC | Q1a: cannot use order | OB 2×274, conventional | as OB 2×1,024, with layers of 274 | 428,297 | none |
| SSC | Q1b: other kind | RadLIF 2×274, spiking | 2 recurrent hidden layers of 274 neurons, readout | 430,011 | none at this size |

Published accuracies are those reported by the authors. I trained both networks again, and all comparisons use the accuracy measured in this study (section 6).

Both datasets come from Cramer et al. (2022), who turned recordings of spoken words into spikes on 700 channels. A recording is therefore a list of events: which channel spiked, and when. The networks compute in steps, so I divided each recording into 100 time windows of equal length and counted the spikes of each channel in each window. Every network on a dataset receives the same table of 100 × 700 counts. The windows follow the published networks: 14 ms on SHD, close to RadLIF's 100 steps over 1.4 seconds, and 10 ms on SSC, the length used for the LSTM.

The three kinds of network differ in what they do with this sequence of windows:

- **RadLIF** is spiking. Each neuron keeps a voltage and an adaptation value from window to window, receives spikes from the other neurons of its layer, and sends a spike when its voltage passes a threshold.
- **LSTM** is conventional. It reads the windows in order and keeps a memory of what it has seen.
- **OB (order-blind)** is also conventional, but it combines the windows in a way that ignores their order, an idea from Deep Sets (Zaheer et al., 2017). It shows how much this design recognises without using order.

Q2b needs one more network, because the "320 times" estimate compares RadLIF with a non-spiking recurrent network of the same size. I call it the RNN twin. It has RadLIF's layers and neurons, and practically the same connections, but every spiking neuron is replaced by a conventional one. A RadLIF neuron keeps a voltage and an adaptation value and sends spikes, each a 0 or a 1. A twin neuron keeps no voltage or adaptation value and sends a number between 0 and 1 (a sigmoid) in every window. In a pilot run the twin learned poorly with RadLIF's settings (55.3% accuracy), so I did not train it for the main study and report no accuracy comparison. Its energy does not need training: its outputs are taken as never exactly zero, so the work follows from its layout and the input data.

## 4. How the comparison was kept fair

**Training.** On each dataset, all networks shared one training procedure: the same optimiser, learning rate, batch size and number of passes over the data (epochs). It follows the published network where its authors describe it, and I fixed the rest before the runs. Each network kept its own internal design, including its normalisation and dropout. Different kinds of network may do best with different settings, so a shared procedure can favour the published network. I accepted this so that differences between networks are not mixed with differences in training.

I did not search for settings that raise accuracy. That would take many more runs for every network, and it is not central to the question here, which is what accuracy costs in energy once memory is counted. The accuracies are therefore not the best that each network could reach.

**Choosing the epoch.** Each network was trained for 60 epochs, and one of them has to be kept. On SHD, I followed RadLIF's authors, who keep the epoch with the best accuracy. They chose it on the test recordings. I used a validation set instead, made from 10% of each class of the training recordings, because SHD has none of its own; it also decided when to lower the learning rate. On SSC, the LSTM's authors do not say which epoch they kept, so I decided in advance to keep the last one for every network. The validation set that comes with SSC served only as a check. In the main runs, the test recordings were used only after training, to measure the finished networks.

**Deciding what counts (Q1).** Each network was trained several times from different random starts, five on SHD and three on SSC, because accuracy varies a little from one start to the next. Two networks are compared start by start. A difference counts only if its average is more than twice its standard deviation. This rule was set before the runs.

**Testing the use of order (Q3).** Each trained network was tested again with the 100 time windows of every recording in random order, without further training. The more its accuracy falls, the more the network was relying on order.

**Matching accuracy and energy (Q1 and Q2).** The networks were trained and tested with 32-bit numbers, but the energy is calculated for a chip that stores 8-bit numbers. To see which answers hold at 8 bits, I trained the networks of the main comparisons again with the same settings, because the first set had not been saved. I then tested them with their weights and stored values rounded to 8 bits. Before rounding, they repeated every reported accuracy exactly, so any change comes from the rounding.

With accuracy measured this way, the remaining question is what it costs in energy. More detail on this section is in [METHODS.md](METHODS.md).

## 5. The imagined chip: how energy is counted

### Why an imagined chip

Real chips differ in size, technology and purpose, so running two networks on two different chips would also compare the chips. Following Dampfhoffer (2023), I charge every network on the same imagined digital chip.

All of its memory is on the chip, as SRAM and registers. External memory (DRAM), which costs over a hundred times more per access (Horowitz, 2014), is not considered. This is reasonable here because the networks are small: at 8 bits, their weights need about 4 MB on SHD and 0.4 MB on SSC.

The chip stores every number in 8 bits, as in Dampfhoffer (2023), because this is common in chips built to run trained networks. My networks were trained with 32-bit numbers, so I also tested them at 8 bits (sections 4 and 6.3).

### What each step costs

Running a network means fetching numbers, calculating with them, and storing the results. The chip keeps numbers in two places: in memory, or in a register, a very small store right next to the arithmetic units, the circuits that multiply and add. In this README, "close to the arithmetic" means next to these units.

A comparison between networks depends only on how the costs of these steps compare with each other. I therefore count in multiply-adds: one multiply-add costs 1.

| Step | Cost, in multiply-adds | Where it comes from |
|---|---|---|
| Read or write one number in memory ($`m`$) | 5.4 | Horowitz (2014): 10 picojoules (pJ) to read 64 bits from a small 8 KB memory, so 1.25 pJ for 8 bits, against 0.23 pJ for a multiply-add |
| Read or write one number in a register ($`r`$) | 1 | taken as equal to a multiply-add; Dampfhoffer (2023) uses this value for a 16-bit chip |
| Multiply and add ($`c`$) | 1 | Horowitz (2014): 0.20 + 0.03 = 0.23 pJ |
| Add only ($`a`$) | 0.13 | Horowitz (2014): 0.03 pJ |

A memory access costs about five times as much as a register access. This gap drives the whole comparison: the more often a chip can keep a number in a register instead of fetching it from memory again, the less energy it uses.

The prices behind these ratios are for 45 nm chips and come from one published list (Horowitz, 2014), which Dampfhoffer (2023) also uses. The ratios differ on other chips. From 45 nm to 7 nm, for example, an 8-bit multiply-add became about three times cheaper, but reading a small memory only about 1.3 times (Jouppi et al., 2021). By the same calculation as in the table, a memory access would then cost about 12 multiply-adds instead of 5.4. The results should therefore be read as directions, not as the energy of a particular chip. Section 6.4 varies the cost of memory and shows which answers hold.

### Four ways to count

How many numbers a chip can keep close to the arithmetic depends on its design, so I count the energy in four ways:

| Name | What it means |
|---|---|
| **Operations only** | Only the arithmetic is counted. Memory and register accesses are not. The "320 times" estimate counts this way, with 32-bit prices. |
| **Worst case** | Every number is read from memory each time it is needed. |
| **Best case within a window** | During a time window, inputs and running sums stay in registers. The weights are read from memory again in every window. |
| **Best case across windows** | The weights are kept close to the arithmetic too. Each one is read from memory once per recording and costs a register access after that. |

The first three follow Dampfhoffer's approach; the last is my addition. "Best" and "worst" describe how well the chip avoids memory accesses, not which network does best.

### From costs to the energy of a network

These costs give the energy of the smallest piece of work in each kind of network.

- **A conventional connection** reads an input, a weight and a running sum, and writes the sum back: four accesses, then a multiply-add.
- **A spike reaching a neuron** reads a weight and the neuron's voltage, and writes the voltage back: three accesses, then only an addition, because a spike is simply a 1. Following Dampfhoffer, the voltage stays in memory in every scenario, because spikes arrive at times the chip cannot predict.

| Cost, in multiply-adds | One conventional connection | One spike reaching one neuron | Spike ÷ connection |
|---|---|---|---|
| Operations only | $`c = 1`$ | $`a = 0.13`$ | 0.13 |
| Worst case | $`4m + c = 22.7`$ | $`3m + a = 16.4`$ | 0.72 |
| Best case within a window | $`m + 4r + c = 10.4`$ | $`3m + a = 16.4`$ | 1.58 |
| Best case across windows | $`4r + c = 5`$ | $`2m + r + a = 12`$ | 2.40 |

**How this is used.** A network's energy is, in the main, this cost multiplied by how many times the work is done, counted on the test recordings. For a conventional network, that is the number of connections used, added up over the windows. For a spiking network, it is the number of spikes times the neurons each one reaches. Except in the worst case, connections whose input is exactly zero are skipped, just as a silent neuron costs nothing.

**What it shows.** The last column is the break-even point. Above 1, it says how many times fewer spikes must reach neurons than connections are used, for the spiking network to save energy. With operations only, a spike costs about an eighth of a connection, so spiking looks very cheap. In the best case within a window it costs about 1.6 times as much, so there must be at least 1.6 times fewer of them. The full formulas, including the smaller costs of loading inputs and updating neurons, are in [ENERGY_MODEL.md](ENERGY_MODEL.md).

### Does the imagined chip resemble real hardware?

The chip is imagined, but its main ideas are found in real chips and published designs. Eyeriss switches off work when an input is zero, the EIE design skips the weights of zero inputs altogether, and NorthPole keeps all weights on the chip. Among neuromorphic chips, Intel's Loihi 2 has run spiking networks with 8-bit weights on these same two datasets, and ReckOn reports an energy per spike operation of the same order as the model's. I did not study these chips in detail; I mention them to show that the scenarios are reasonable. What the model leaves out is listed in section 8.

## 6. Results

The notebook `6_figures` draws every figure in this section from the saved result files. All numbers are in [RESULTS.md](RESULTS.md).

### 6.1 Accuracy and energy together (Q1 and Q2)

![Accuracy against energy in the four ways of counting](figures/figure1_accuracy_and_energy.png)

*Figure 1. Test accuracy against energy, for the networks as trained. Energy is a multiple of the published network's. Averages over five random starts on SHD and three on SSC; vertical lines show one standard deviation.*

**On SHD**, where the published network is the spiking RadLIF:

- **Accuracy.** RadLIF was the most accurate: 6.65 points above the LSTM and 10.02 points above the order-blind network.
- **Energy against the LSTM.** RadLIF used less in all four ways of counting, but its lead shrank. The LSTM used 25 times RadLIF's energy with operations only, 8.7 times in the worst case, and 2.3 and 1.6 times in the best cases.
- **Energy against the order-blind network.** RadLIF used less with operations only and in the worst case, but 1.3 and 1.8 times as much in the best cases. There, its extra 10 points of accuracy cost energy.
- **Why.** In the best cases, spikes must reach neurons at least 1.6 times less often than connections are used (section 5). Here it was only 1.1 times: 61.8 million against 69.4 million per recording.

**On SSC**, where the published network is the LSTM:

- **Accuracy.** The spiking network was the most accurate, 4.75 points above the LSTM. The LSTM was 11.22 points above the order-blind network.
- **Energy against the spiking network.** The LSTM used more in all four ways of counting: 14 times with operations only, 12 times in the worst case, and 1.8 and 1.3 times in the best cases.
- **Energy against the order-blind network.** The LSTM used 1.6 to 1.8 times as much.

**How to read these results**

- All four accuracy differences pass the rule of section 4.
- The networks are used as trained, with 32-bit numbers. At 8 bits, one energy comparison changes direction (section 6.3).
- Both published networks scored lower here than their authors report: RadLIF by 2.57 points, the LSTM by 5.6 to 7.6. The published LSTM would have been slightly more accurate than this study's spiking network on SSC.

### 6.2 What is left of "roughly 320 times" (Q2b)

![What is left of roughly 320 times](figures/figure2_left_of_320.png)

*Figure 2. Bittar and Garner's comparison, repeated step by step with RadLIF's measured activity on SHD. Averages over five random starts; thin lines show the range.*

On this study's chip, an advantage of 2.4 to 8.7 times is left, depending on the memory scenario. Three things bring the 320 down:

- **Activity.** RadLIF caused about 6 times fewer operations than its non-spiking counterpart, not 10, and updating its neurons also costs energy.
- **Number precision.** With 8-bit numbers, a multiply-add costs about 8 times as much as an addition, not 32 times.
- **Memory.** Once memory is counted, both networks pay for reading weights and for reading and writing their stored values.

The published figure is an operation count: it describes a chip on which memory costs nothing.

### 6.3 Do the results hold at 8 bits?

![Accuracy at 8 and 16 bits](figures/figure3_accuracy_at_8_bits.png)

*Figure 3. Test accuracy as trained, and with weights and stored values rounded to 16 and 8 bits. Averages over the random starts.*

**Accuracy: yes.** Every comparison kept its direction and still counts.

- **SHD.** The LSTM lost nothing. RadLIF lost 1.70 points and the order-blind network 3.13, but these losses varied too much between random starts to pass the rule.
- **SSC.** The LSTM lost 2.31 points, the spiking network 2.20 and the order-blind network 0.44. These losses count.
- **16 bits.** No network lost more than 0.4 points on average.

**Energy: one comparison changes direction.**

- **SHD.** Rounding turned about 72% of the LSTM's outputs into exact zeros. A chip that skips zeros then does much less work. In both best cases the LSTM becomes cheaper than RadLIF, which now uses 1.29 and 1.81 times the LSTM's energy instead of 0.43 and 0.63 times.
- **SSC.** About 18% of the LSTM's outputs became zero, and no comparison changed direction.

### 6.4 What if memory costs more, or less?

![How the energy answers depend on the cost of memory](figures/figure4_cost_of_memory.png)

*Figure 4. What if memory cost more, or less? Each line is calculated from the measured activity with the study's energy formulas; only the cost of a memory access is varied. It shows the spiking network's energy divided by the other network's: below 1 the spiking network uses less. Dots mark this study's cost. The vertical scale is logarithmic.*

The costs of section 5 are for 45 nm chips and a small memory. At 7 nm, or with a larger memory, a memory access costs more multiply-adds. Figure 4 varies this cost and keeps the measured activity.

- **Worst case.** The spiking network uses less energy whatever memory costs.
- **Best cases.** Its advantage shrinks as memory gets more expensive, because a spike still makes two or three memory accesses while a conventional connection makes one or none.
- **SHD.** Against the order-blind network, and against the LSTM at 8 bits, RadLIF uses more energy once a memory access costs more than about 3 multiply-adds. This study uses 5.4. Against the LSTM as trained, this happens only across windows, above about 9.
- **SSC.** The spiking network uses less energy than the LSTM up to a cost of about 7. Beyond that, it uses more only in the best case across windows.
- **At about 12, the 7 nm value of section 5,** two answers differ from those at 5.4, both across windows. On SSC, the spiking network would use 1.3 to 1.4 times the LSTM's energy. On SHD, RadLIF as trained would use about 1.3 times the LSTM's. This assumes that a register access still costs one multiply-add. If it rises together with the memory price, no answer reverses.

I added this analysis after the main results were known. It changes none of them; it shows how far they carry.

### 6.5 How much do the networks rely on order? (Q3)

![Accuracy with the time windows shuffled](figures/figure5_order.png)

*Figure 5. Average test accuracy with the time windows in order and shuffled.*

Heavily. With the time windows of the test recordings shuffled:

- **SHD.** RadLIF fell from 92.05% to 14.32%, and the LSTM from 85.40% to 24.07%. Guessing gives 5%.
- **SSC.** The spiking network fell from 72.13% to 10.51%, and the LSTM from 67.37% to 7.33%. Guessing gives 2.9%.
- **Order-blind networks.** No change, as intended. They reached 82.03% on SHD and 56.15% on SSC without using order.

The fall shows how much these trained networks depend on order, not how much the task needs it. It is not an exact measure: a shuffled recording is unlike anything seen in training, and part of the fall may come from that.

### 6.6 Supporting experiments

![The spiking network against the LSTM on four tasks](figures/figure6_four_tasks.png)

*Figure 6. Accuracy difference against energy ratio, spiking network compared with the LSTM, on four tasks. Left of 1 the spiking network uses less energy; above 0 it is more accurate. Networks as trained.*

After seeing the main results I added three experiments, to test whether they hold in other settings.

- **Sequences of three words (SHD and SSC).** Three spoken words are joined and the network must name their sequence, so order decides the answer. The spiking network again used less energy than the LSTM in every way of counting. Accuracy went both ways: 36 points higher on SHD, 15 points lower on SSC.
- **Simpler spiking neurons (SHD).** RadLIF's neurons were replaced with the simplest kind of spiking neuron, without connections inside the layers, in a network of the same size. It used 12 to 19% less energy and was 14.5 points less accurate. Once memory is counted, updating the neurons takes under 1% of RadLIF's energy; most of the energy goes into delivering spikes.

These experiments were not repeated at 8 bits.

## 7. What the results suggest

The chip is imagined, so these are directions, not predictions. Each comes with how far it carries.

1. **Memory access has a significant energy cost, and should be counted.** With arithmetic alone, the spiking networks used 14 to 25 times less energy than LSTMs of the same size. With memory counted, the factor was 9 to 12 in the worst case and 1.3 to 2.3 in the best cases, for the networks as trained. *How far it carries:* the size of the drop depends on the memory scenario and on the task.
2. **What matters is how often the chip has to go back to memory.** On SHD, the same trained RadLIF used less energy than the order-blind network in the worst case and more in both best cases. The advantage belongs to the network and the chip together, not to the network alone. *How far it carries:* it depends on the cost of memory, which differs between chips (section 6.4), and on a chip that skips zero inputs together with their weights.
3. **Number precision can change the answer.** On SHD, the zeros created by rounding turned the energy comparison with the LSTM in the LSTM's favour, in both best cases. *How far it carries:* the share of zeros differed a lot between the datasets (72% of the LSTM's outputs on SHD, 18% on SSC). I rounded the networks after training, which is a harsh test; training for 8 bits could lose less accuracy.
4. **Accuracy and energy have to be judged together, for each use case.** On SHD, the spiking network's extra accuracy cost energy or saved it, depending on the memory scenario, the precision and the network it is compared with. On SSC, its lead over the LSTM came with less energy, at this study's costs. *How far it carries:* two datasets of spoken words do not give a verdict on spiking networks in general. On the SSC word sequences, the LSTM was the more accurate one.

A further direction follows from the second point. The cost to attack is the delivery of a spike: fewer deliveries, or cheaper reading and writing of the voltage, would help spiking networks more than simpler neurons would. Handling several spikes together, as Xu et al. (2024) propose, aims at this.

## 8. Limitations

- **Calculated, not measured.** The energies belong to one imagined chip. Communication between neurons, control, leakage and speed are left out.
- **Costs.** The relative costs come from rough prices for 45 nm chips. The memory price is for a small memory (8 KB), so a chip holding millions of weights would need many such memories close to the arithmetic. External memory is not considered, so the results do not carry over to networks too large for the chip's own memory.
- **Register price.** A register access is taken to cost as much as a multiply-add. Dampfhoffer (2023) gives this price for 16-bit numbers; using it at 8 bits is an assumption. It matters only in the two best cases. With the other costs unchanged, no answer of the main comparisons reverses for a register price between about 0.7 and 1.8 multiply-adds. The best case across windows is an ideal limit, because it would keep every weight in a register, about 3.9 million of them on SHD.
- **8 bits everywhere.** Every stored number is charged as 8 bits. Real chips often keep voltages and running sums with more bits, which costs more energy.
- **Skipping zeros.** The best cases assume that the chip skips a zero input together with the reading of its weight. If the weight still had to be read, RadLIF would use the least energy on SHD in the best case within a window.
- **Voltage in memory.** The model reads and writes the voltage for every spike. By the same model, handling four spikes together would cut RadLIF's energy on SHD by about a third to a half in the best cases, and bring it slightly below the other networks there.
- **Shared training procedure.** One procedure per dataset may favour the published network. In a single check on SSC, RadLIF gained 1.24 points with its own authors' settings. No such check was made for the LSTM on SHD.
- **Reproductions.** Both published networks scored below their published accuracy here, and the causes were not tested.
- **Scope.** Two datasets of spoken words, few random starts, no search for the best settings, and one order-blind design. The supporting experiments and the analysis of section 6.4 were designed after the main results were known.

## 9. Related work and what this project claims

Spiking and conventional recurrent networks have been compared on these two datasets before by counting operations, for example by Dampfhoffer (2023), who also applied a model with memory to another speech task, keyword spotting. This project asks what counting memory does to such comparisons, for two published networks, with activity measured on the test recordings and accuracy checked at 8 bits. I make no claim that it is the first study of its kind.

## 10. Attributions and AI use

The decisions and conclusions in this study are mine, and I am responsible for any errors that remain. [DECISION_LOG.md](DECISION_LOG.md) lists the design decisions, with the reason for each.

| | What I did | What Claude did (AI assistant, Anthropic) |
|---|---|---|
| **Study design** | Took my COSMOS question to published networks. Chose the datasets, the benchmarks and the framework: each benchmark against two networks of the same size, one of the other kind and one that ignores order. Proposed the follow-up experiments. | Set out options for me to choose from, and worked out sizes, settings and reporting rules. Designed the word-sequence test. |
| **Energy analysis** | Chose Dampfhoffer's energy model, which I had used at COSMOS. Decided the four ways of counting, the 8-bit numbers and the rule for zeros. And the final formulas for energy calculations| Generated the notebook for energy analysis calculations and plots. |
| **Code and figures** | Specified what the notebooks calculate and what the figures show, and refined this over several rounds. Wrote no code. | Wrote all of the code, adapting RadLIF from its authors' code (SpArch). |
| **Checking** | Checked the results notebook against Dampfhoffer's model. Audited the results and made corrections | Created an Excel version to check and verify |
| **Text** | Decided the structure, and what each section covers, reviewed every section of the initial draft, edited it for required changes and correcting language and contents. | Drafted the first version from my specifications and inputs, the project notebooks and the decision log. |

My main decisions, in the [November version](november_2026_version/README.md) and in this one, and what each changed:

- **Order-blind networks (November).** Each network was compared with one of its size that cannot use order. This is still Q1a.
- **Energy formulas closer to Dampfhoffer's (November and December).** In November, this made the conventional networks more expensive. In December, it let them skip zeros in the best cases, which reversed one energy comparison on SHD, in favour of the order-blind network.
- **One published network per dataset (December).** The focus moved from order to energy, and 428 training runs became 56 main runs with networks of the same size.
- **A test at 8 bits (December).** Training used 32-bit numbers, but the energy is for 8-bit ones. The test reversed another energy comparison on SHD, in favour of the LSTM, which Claude had not expected.
- **Repeating the word-sequence test on SSC (December).** The networks had to name three spoken words in the right order. On SHD, the spiking network was 36 points more accurate than the LSTM, but only the spiking network was a published design. I therefore had the test repeated on SSC, where the published design is the LSTM. There, the LSTM was 15 points more accurate.

**Support.** I had no research mentor for this project. At the start, I took a short brief of my idea to my school's computer science teacher, who discussed it with me and encouraged me to pursue it. My parents know the basics of conventional neural networks, but spiking networks and my research questions were new to them. We talked decisions through, and they suggested angles to explore and helped me keep the project to a size I could finish. They also watched over long Google Colab runs at night, and helped me set clear instructions (guardrails) for Claude.
## 11. Files and how to run

| File | What it is |
|---|---|
| [`notebooks/`](notebooks): `1_train_SHD`, `2_train_SSC` | Train every network and save its accuracy and activity |
| `3_results_and_energy` | Calculates every energy, table and comparison from the saved runs |
| `4_8bit_check_SHD`, `5_8bit_check_SSC` | Train the networks again and test them at 8 and 16 bits |
| `6_figures` | Draws the figures of this README and of RESULTS.md from the saved results |
| `supporting/` | The three supporting experiments |
| [`results/`](results) | The saved runs behind the numbers: the main study, the 8-bit check and the supporting experiments |
| [RESULTS](RESULTS.md), [METHODS](METHODS.md), [ENERGY_MODEL](ENERGY_MODEL.md) | The full results, methods and energy formulas |
| [HISTORY](HISTORY.md), [REFERENCES](REFERENCES.md) | How the project came about and changed; the sources |
| [DECISION_LOG](DECISION_LOG.md) | The design decisions, with the reason for each |
| [`november_2026_version/`](november_2026_version) | The earlier version of this project (November 2026), with its own README |

To run a notebook, open it in Google Colab (File > Open notebook > GitHub, then paste the address of this repository). For notebooks 1, 2, 4 and 5 choose a GPU under Runtime > Change runtime type. Then choose Runtime > Run all. The notebooks download the data, check it, and save results on your Google Drive in `MyDrive/shd_ssc_energy/`. Run 1 and 2 before 3. Notebook 6 can be run on its own, because it reads the saved results from this repository. On an NVIDIA L4 GPU, the main runs took about 2.4 hours for SHD and 11.5 hours for SSC, and the 8-bit checks about 2 and 8 hours.

### The earlier version (November 2026)

An earlier version of this project is kept in the folder [`november_2026_version`](november_2026_version). It asked a wider question: to what extent do networks use the order of events, and what does the extra accuracy cost in energy? It trained networks of many sizes and designs, 428 runs in all, and compared them with the best of seven or eight order-blind designs.

In December I narrowed the study to accuracy and energy, built around one published network per dataset and networks of the same size. The rule for zeros in the energy calculation also changed, so energies from the two versions should not be compared with each other. [HISTORY.md](HISTORY.md) lists what changed and why.

## 12. Data, licences and references

- **SHD and SSC:** Cramer et al. (2022). IEEE DataPort lists the datasets under a Creative Commons Attribution licence. The notebooks download them from [zenkelab.org/datasets](https://zenkelab.org/datasets/). They are not part of this repository.
- **RadLIF code:** adapted from [SpArch](https://github.com/idiap/sparch), Copyright 2022 Idiap Research Institute, BSD-3-Clause licence. Its notice is kept in the notebooks.
- **Software:** PyTorch, on Google Colab.
- **References:** every source named here, and what the project takes from it, is in [REFERENCES.md](REFERENCES.md).
