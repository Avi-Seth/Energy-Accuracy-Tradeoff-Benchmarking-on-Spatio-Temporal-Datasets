# Energy model

This file explains how the study introduced in the [README](README.md) turns the activity of a network into energy. It starts from the cost of single steps, builds up to the cost of one connection and one spike, then to whole networks, and ends with what the model leaves out. Two worked examples let you check the formulas by hand.

Energy is calculated, not measured. Every network is charged on the same imagined chip, so the results compare networks with each other. They do not predict the energy of a device.

## 1. The imagined chip

The chip is digital and stores every number in 8 bits. All of its memory is on the chip. It keeps a number in one of two places:

- **Memory (SRAM):** plentiful, but every read or write is expensive.
- **A register:** a very small store right next to the arithmetic units, the circuits that multiply and add, where reading and writing is cheap. As in the README, "close to the arithmetic" means next to these units.

External memory (DRAM) is not considered. It costs over a hundred times more per access (Horowitz, 2014), but these networks do not need it: at 8 bits, their weights take about 4 MB on SHD and 0.4 MB on SSC.

The chip uses 8-bit numbers, as in Dampfhoffer (2023), because they are common in chips built to run trained networks. The networks were trained with 32-bit numbers, so they were also tested at 8 bits ([RESULTS.md, section 5](RESULTS.md#5-the-same-comparisons-at-8-bits)).

The approach follows Dampfhoffer (2023) and Dampfhoffer et al. (2023), who charge spiking and conventional networks on the same kind of chip, with the same prices. This study counts zeros on the test recordings instead of assuming a share, and adds one way of counting (best case across windows).

## 2. The cost of one step

Only the costs relative to each other matter when two networks are compared: dividing every price by the same number changes no ratio. The unit is therefore one multiply-add.

| Step | Symbol | Cost, in multiply-adds | Price at 45 nm, 8 bits |
|---|---|---|---|
| Read or write one number in memory | $`m`$ | 5.43 | 1.25 pJ |
| Read or write one number in a register | $`r`$ | 1 | 0.23 pJ |
| Multiply and add | $`c`$ | 1 | 0.23 pJ |
| Add only | $`a`$ | 0.13 | 0.03 pJ |

Where the prices come from:

- **Arithmetic.** Horowitz (2014, Figure 1.1.9) gives rough costs for a 45 nm chip at 0.9 V: 0.2 pJ for an 8-bit multiplication and 0.03 pJ for an 8-bit addition. A multiply-add is their sum.
- **Memory.** The same source gives 10 pJ for a 64-bit read from an 8 KB memory. One 8-bit number is taken to cost an eighth of that. This is an assumption.
- **Registers.** This is the least certain price. Dampfhoffer (2023, Table 3.1) gives one multiply-add for a 16-bit chip at 65 nm and no value for 8 bits, so using the same price at 8 bits is an assumption. The two best cases depend mainly on the price of a register relative to memory. Both move the same number of bits, so this ratio should hardly change with the number of bits. It is 1 ÷ 5.4 here, 1 ÷ 6 in Dampfhoffer's 16-bit row, and about 1 ÷ 4.6 in an 8-bit price list for 28 nm (averaged over the accesses of one connection; [Gudaparthi, 2022, Table 2.4](https://users.cs.utah.edu/~rajeev/pubs/sumanth-thesis.pdf)). With each of these price lists, no answer of the main comparisons reverses.

**These ratios belong to one technology.** From 45 nm to 7 nm, an 8-bit multiply-add became about three times cheaper (from 0.23 to 0.077 pJ), but a 64-bit read from an 8 KB memory only about 1.3 times (from 10 to 7.5 pJ; Jouppi et al., 2021, Table 2). By the same calculation as above, a memory access would then cost about 12 multiply-adds instead of 5.4. [RESULTS.md, section 6](RESULTS.md#6-how-the-answers-depend-on-the-costs) shows which answers hold. The results should be read as directions, not as the energy of a particular chip.

**32-bit prices.** At 32 bits a multiply-add costs 3.2 pJ, an addition 0.1 pJ and a memory access 5 pJ, so a memory access costs only 1.6 multiply-adds. A register access is again taken as one multiply-add, which makes it almost two thirds of a memory access. These prices are used in two places only: to follow the published "roughly 320 times" estimate, which uses them, and to check whether an answer depends on the price list ([RESULTS.md, section 6](RESULTS.md#6-how-the-answers-depend-on-the-costs)).

## 3. Four ways of counting

Chips differ in how many memory accesses they avoid. The energy is therefore counted in four ways. The first ignores memory; the other three are the memory scenarios of the study.

| Name | Which accesses go to memory |
|---|---|
| Operations only | none are counted; only the arithmetic is |
| Worst case | all of them: every number is read from memory each time it is needed |
| Best case within a window | during a time window, inputs and running sums stay in registers; every weight is read from memory again in every window |
| Best case across windows | the weights are kept close to the arithmetic too, so each is read from memory once per recording and then costs a register access |

The names describe how well the chip avoids memory accesses, not which network does best.

**Zeros.** Except in the worst case, a connection whose input is exactly zero costs nothing, just as a silent spiking neuron costs nothing. The input itself is still read once. Zeros are counted on the test recordings: empty input cells for every network, zeros after each ReLU in the order-blind networks, and, in the 8-bit check, outputs of an LSTM that round to zero. The LSTMs and the order-blind networks scale their inputs ([METHODS.md, section 4](METHODS.md#4-training)); this can be folded into the weights and biases of their first layer, so an empty cell is still a zero input. The rule assumes a chip that skips a zero together with the reading of its weight, and it does not charge the logic that looks for zeros. Eyeriss, a built chip, switches off its local weight read and its multiplier for zero inputs (Chen et al., 2017). The EIE design skips the weights of zero inputs altogether (Han et al., 2016); it was evaluated by synthesis and simulation, not manufactured.

## 4. What one connection and one spike cost

A **conventional connection** multiplies an input by a weight and adds the product to a running sum. That takes four accesses (read the input, read the weight, read the sum, write the sum) and one multiply-add.

A **spike that reaches a neuron** adds a weight to the neuron's voltage. That takes three accesses (read the weight, read the voltage, write the voltage) and one addition. There is nothing to multiply, because a spike is simply a 1.

Which of these accesses go to memory gives the costs:

| Way of counting | One connection | One spike reaching one neuron | Spike ÷ connection |
|---|---|---|---|
| Operations only | $`c`$ = 1 | $`a`$ = 0.13 | 0.13 |
| Worst case | $`4m + c`$ = 22.7 | $`3m + a`$ = 16.4 | 0.72 |
| Best case within a window | $`m + 4r + c`$ = 10.4 | $`3m + a`$ = 16.4 | 1.58 |
| Best case across windows | $`4r + c`$ = 5 | $`2m + r + a`$ = 12 | 2.40 |

In the best case within a window, a weight is read from memory into a register and used from there. It is therefore charged once as a memory access and once as a register access, as in Dampfhoffer's Equation 3.11. Her equation for recurrent networks (4.20) leaves out the register access; leaving it out here would reverse no answer of the main comparisons.

The voltage stays in memory in every way of counting. Following Dampfhoffer (2023), this is because spikes arrive at times the chip cannot predict, so it cannot plan which voltages to keep close. A conventional network can finish one running sum before it starts the next, so its sums can stay in registers.

The last column is the heart of the study. It says how many times fewer pieces of work a spiking network must do to use less energy. With operations only, almost any spiking network looks cheaper. In both best cases it must do clearly less work.

## 5. The energy of a whole network

### Conventional and order-blind layers

A layer has $`F`$ inputs and $`O`$ outputs. It runs $`n`$ times per recording ($`n = 100`$ if it runs in every window, $`n = 1`$ if it runs once) and receives $`z`$ non-zero inputs per recording, counted over all its runs. Its energy is:

```math
\begin{aligned}
E_{\text{operations}} &= z\,O\,c\\
E_{\text{worst}} &= n\,F\,O\,(4m + c)\\
E_{\text{within}} &= n\,F\,m + 2\,n\,O\,m + z\,O\,(m + 4r + c)\\
E_{\text{across}} &= n\,F\,m + F\,O\,m + 2\,n\,O\,m + z\,O\,(4r + c)
\end{aligned}
```

Read term by term, for the best case within a window: every input is loaded from memory once per run ($`nFm`$); every running sum is read and written once per run ($`2nOm`$); and every non-zero input then meets $`O`$ weights, each read from memory, with four register accesses and a multiply-add. Across windows, each of the $`FO`$ weights is read from memory once per recording and costs a register access after that.

The networks as layers, with $`C = 700`$ input channels, $`T = 100`$ windows, $`K`$ classes and $`N`$ non-empty input cells per recording:

| Network | Layers $`(F,\ O,\ n,\ z)`$ |
|---|---|
| LSTM 695 ($`h = 695`$) | input $`(C,\ 4h,\ T,\ N)`$; outputs fed back $`(h,\ 4h,\ T,\ z_h)`$; readout in every window $`(h,\ K,\ T,\ z_h)`$ |
| LSTM 128 ($`h = 128`$) | input $`(C,\ 4h,\ T,\ N)`$; outputs fed back $`(h,\ 4h,\ T,\ z_h)`$; readout after the last window $`(h,\ K,\ 1,\ z_{\text{last}})`$ |
| OB 2×$`h`$ | in every window $`(C,\ h,\ T,\ N)`$ and $`(h,\ h,\ T,\ z_2)`$; after the mean and maximum $`(2h,\ h,\ 1,\ z_3)`$; readout $`(h,\ K,\ 1,\ z_4)`$ |
| RNN twin ($`h = 1{,}024`$) | input $`(C,\ h,\ T,\ N)`$; three layers $`(h,\ h,\ T,\ Th)`$; readout $`(h,\ K,\ 1,\ h)`$ |

An LSTM's four gates make $`O = 4h`$. As trained, almost none of its outputs are exactly zero (1.9% on SHD, less than 0.01% on SSC), so all of them are counted as work: $`z_h = Th`$ and $`z_{\text{last}} = h`$. At 8 bits, only the non-zero outputs are counted. The values $`z_2`$, $`z_3`$ and $`z_4`$ are counted after each ReLU.

### Spiking networks

For RadLIF with $`H`$ neurons in each hidden layer, count per recording: $`S`$, the input spikes; $`s_1`$ and $`s_2`$, the spikes of hidden layers 1 and 2. Then

```math
X = s_1\,(2H - 1) + s_2\,(H - 1 + K), \qquad U = (4H + K)\,T
```

$`X`$ is how often a hidden spike is delivered to a neuron. A spike of layer 1 reaches the $`H`$ neurons of layer 2 and the $`H - 1`$ other neurons of its own layer; a spike of layer 2 reaches the $`H - 1`$ other neurons of its layer and the $`K`$ readout units. $`U`$ is how often a neuron's state is updated: each hidden neuron updates two numbers in every window (voltage and adaptation) and each readout unit one.

```math
\begin{aligned}
E_{\text{operations}} &= \min\big(S\,H\,a,\ N\,H\,c\big) + X\,a + U\,c\\
E_{\text{worst}} &= (S\,H + X)\,(3m + a) + U\,(2m + c)\\
E_{\text{within}} &= \min\big(S\,H\,(3m + a),\ E_{1,\text{within}}\big) + X\,(3m + a) + U\,(2m + c)\\
E_{\text{across}} &= \min\big(S\,H\,(2m + r + a),\ E_{1,\text{across}}\big) + X\,(2m + r + a) + U\,(2m + c)
\end{aligned}
```

$`E_1`$ is the first layer charged like a conventional layer ($`F = 700`$, $`O = H`$, $`n = 100`$, $`z = N`$). The chip handles the first layer in whichever way is cheaper, spike by spike or non-empty cell by non-empty cell. An update of a state reads it, calculates and writes it back ($`2m + c`$).

The price at which two networks use the same energy follows from setting their formulas equal. [RESULTS.md, section 6](RESULTS.md#6-how-the-answers-depend-on-the-costs) gives these values.

## 6. Two examples to check by hand

**LSTM 695 in the worst case.** The connections used per recording are

```math
100 \times 700 \times 2{,}780 + 100 \times 695 \times 2{,}780 + 100 \times 695 \times 20 = 389{,}200{,}000
```

Each costs $`4 \times 5.4348 + 1 = 22.739`$ multiply-adds, so the energy is 8,850 million multiply-adds. At 0.23 pJ each this is 2,035.52 µJ, the value printed by the results notebook.

**RadLIF 2×1,024 in the worst case**, with the average activity of the five seeds ($`S = 8{,}229.4`$, $`s_1 = 18{,}986.76`$, $`s_2 = 13{,}880.02`$):

```math
\begin{aligned}
S\,H &= 8{,}229.4 \times 1{,}024 = 8{,}426{,}906\\
X &= 18{,}986.76 \times 2{,}047 + 13{,}880.02 \times 1{,}043 = 53{,}342{,}759\\
U &= (4 \times 1{,}024 + 20) \times 100 = 411{,}600
\end{aligned}
```

A delivered spike costs $`3 \times 5.4348 + 0.1304 = 16.435`$ and an update $`2 \times 5.4348 + 1 = 11.870`$ multiply-adds. The energy is $`61{,}769{,}665 \times 16.435 + 411{,}600 \times 11.870`$, or 1,020 million multiply-adds (234.61 µJ). The LSTM uses 8.7 times as much.

## 7. What the model leaves out

- **Not charged:** communication between neurons, control, leakage, activation functions, biases, batch normalisation, the element-by-element products inside an LSTM, the means and maxima over windows, and the logic that looks for zeros.
- **Size of the memory.** The memory price is for a small memory of 8 KB. The networks on SHD hold about 3.9 million weights, so the chip would need many such memories close to its arithmetic. A single large memory would cost more per access. The results do not carry over to networks too large for the memory on the chip.
- **Size of the registers.** A register access costs more, the more numbers the register store holds: in the 28 nm list of section 2, from 0.04 multiply-adds for a single register to 2.2 for a store of 24 numbers. If only the register price changes, no answer of the main comparisons reverses between about 0.7 and 1.8 multiply-adds. The best case across windows is an ideal limit, because it would keep every weight in a register, about 3.9 million of them on SHD.
- **Wider numbers.** Every stored number is charged as 8 bits. Real chips often keep voltages and running sums with more bits, which costs more energy.
- **Speed and chip area** are not considered.

## 8. How the model relates to real chips

The model is a simplification, but its main assumptions are not invented. Each of these has a counterpart in a built chip or a published design:

| Assumption | Counterpart |
|---|---|
| Work is skipped when an input is zero | Eyeriss switches off its local weight read and multiplier (Chen et al., 2017); EIE skips the weights of zero inputs (Han et al., 2016) |
| All weights stay on the chip | NorthPole has no off-chip memory for weights or intermediate results (Modha et al., 2023) |
| 8-bit weights in spiking networks | Loihi 2 has run spiking networks with 8-bit weights on SHD and SSC (Mészáros et al., 2025) |
| The size of the energy per delivered spike | ReckOn, a built spiking processor, reports 5.3 pJ per synaptic operation at 0.5 V in 28 nm (Frenkel and Indiveri, 2022); the model's values are 2.8 to 3.8 pJ. The two are obtained in different ways |

One assumption may be hard on spiking networks: the voltage is read and written in memory for every delivered spike. Xu et al. (2024) handle up to four spikes together, with one read and one write, and report about half the energy per synaptic operation in simulation. The study's best cases would change if chips did this ([RESULTS.md, section 6](RESULTS.md#6-how-the-answers-depend-on-the-costs)).

I did not study these chips in detail. They are listed to show that the scenarios are reasonable, not that the model describes any of them.

## 9. Where the formulas are used

The formulas are applied in section 8 of [`notebooks/3_results_and_energy.ipynb`](notebooks/3_results_and_energy.ipynb), and in section 11 of the two 8-bit check notebooks and of the three supporting notebooks. The notebooks print energies in µJ.

The sources are listed in [REFERENCES.md](REFERENCES.md), except Gudaparthi (2022), which is linked in section 2.

---

*Initially drafted by Claude (Anthropic), an AI assistant, using Student's specifications, results notebook and the decision log; Student checked all sections, edited and finalized. see [Attributions and AI use](README.md#10-attributions-and-ai-use).*
