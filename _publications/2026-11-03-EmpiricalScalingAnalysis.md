---
title: "Empirical Scaling Analysis of Inference Complexity and Energy Break-Even in ANN-to-SNN Conversion
"
collection: publications
category: manuscripts
permalink: /publication/026-11-03-EmpiricalScalingAnalysis
excerpt: ''
date: 2026-11-2
venue: 'IEEE Access'
paperurl: 'https://ieeexplore.ieee.org/abstract/document/11770190'
citation: 'R. Indrakanti, D. V. R. Reddy, S. R. Kasarla, P. H. Sree and C. S. Reddy, "Empirical Scaling Analysis of Inference Complexity and Energy Break-Even in ANN-to-SNN Conversion," in IEEE Access, vol. 14, pp. 177173-177192, 2026, doi: 10.1109/ACCESS.2026.3749730.'

---

Spiking Neural Networks (SNNs) use sparsity and event-driven computation to perform inference efficiently. After conversion from artificial neural networks (ANNs), however, the interrelationships among accuracy, time steps, architecture, spike generation, and energy consumption remain unclear, because most studies evaluate the converted network at a single operating point. This study proposes a framework for measuring inference complexity in ANN-to-SNN conversion. VGG-9 and ResNet-18 were trained on MNIST, Fashion-MNIST, and CIFAR-10 with three to five random seeds, converted with 99th-percentile integrate-and-fire thresholds, and evaluated on the complete test sets at seven time step budgets ( T∈{4,8,16,32,64,128,256} ). Two metrics are used: the Spike Complexity Index (SCI), which normalizes the spike count by the multiply–accumulate (MAC) count of the source ANN, and the Complexity Scaling Index (CSI), which expresses the SNN-to-ANN energy ratio as a function of T . Three findings emerged. First, accuracy rises along a sigmoidal curve that a bounded Hill model fits with R2≥0.995 and predicts withheld budgets with a leave-one-out error of 0.7–3.8 percentage points, whereas a logarithmic model gives R2=0.56 –0.91. Second, spike count grows linearly with T ( R2>0.9999 ), so the energy ratio is linear in T and the break-even budget, beyond which the SNN is no longer cheaper than the ANN, follows in closed form. Third, ResNet-18 produces correct outputs later than VGG-9 and has a larger conversion loss at T=256 (0.70–2.34 versus 0.04–1.22 percentage points). With fan-out-weighted synaptic operations and the input-layer MACs included, the converted SNNs use less arithmetic energy than their ANNs only below 26.6–31.9 time steps for VGG-9 and 37.0–49.7 for ResNet-18 under the adopted 45-nm operation-level energy mode. VGG-9 on Fashion-MNIST reaches 91.3% at T=16 with half of the ANN energy. The energy ratio varies by less than 3% across seeds, whereas accuracy at small budgets varies by up to 18 percentage points. These empirical results, obtained for one conversion method and an operation-level energy model, provide guidance for selecting accuracy–energy operating points in neuromorphic systems.

