---
title: "Growing a Network Mid-Training: An Exact Step Leaves the New Units Too Little to Learn"
date: 2026-12-17
permalink: /blog/growing-models/
tags: [machine-learning, model-growth, scaling-laws, optimization, mnist]
excerpt: "Adding units so the output stays exactly the same works as designed, and on MNIST the new units then barely learn, because the trained units leave them little error to learn from. Shrinking the trained units' write weights at growth fixes that: a network grown from a quarter width finishes within seed noise of the best fixed size at equal compute."
---

Scaling laws pick one model size for a compute budget and keep it for the whole run. A tempting alternative is to start small and add capacity as training goes on, because early training learns simple patterns that a small model can hold, so a large model pays for capacity it cannot use yet. My [GrowLab](/blog/growlab/) post asked what shape a model's size should trace over a fixed compute budget. Here I test the simplest version of that idea at the smallest scale where it can be checked properly: a network with one hidden layer, first on a one-dimensional curve and then on handwritten digits. On the digits I also vary when to grow, how fast the new units learn and how they start.

**Finding.** Adding units by the usual function-preserving rule works exactly as designed: the network's output does not change at the moment of growth. On MNIST at equal compute, however, a network that grew from 16 to 64 hidden units halfway through the compute budget ended with a clearly higher test loss than a network trained at 64 units from the start (0.182 against 0.115, worse in all 20 seeds), and only 0.003 better than one that never grew. The 48 added units barely learned, because the trained units had already fitted most of what they could and left little error for the new ones to correct. Growing earlier and giving the new units their own learning rate narrowed the gap but did not close it. What closed it was giving up the exact step: dividing the trained units' write weights by 4 at growth leaves more error for every unit to learn from. Grown that way at 5% of the budget, with each new unit also given a quarter of a trained unit's write weights, the network matched the best fixed size, checked against a more finely tuned baseline on 40 new seeds (0.108 against 0.106, within seed noise), but did not beat it. Copying trained units, the rule behind published growth methods, beat blank units, but with the same split write weights, random read weights did better than noisy copies of the trained ones.

## The growth rule

Each hidden unit reads the inputs through its *read weights*, applies tanh, and adds its value to the output through its *write weights*. A new unit gets random read weights and write weights of exactly zero (Figure 1). Because it writes nothing, the network computes the same function immediately after growth as before, and training continues from there. The same rule extends to wider feed-forward layers, extra attention heads and extra residual layers in a transformer, as long as each new part's output projection starts at zero. I test only the one-layer case here.

<figure style="display:block; margin:2.2em 0;">
<img src="/images/growing-models/fig1-growth-rule.png" alt="Diagram of a one-layer network with a new hidden unit whose output weight is zero" style="display:block;margin:0 auto;width:100%;max-width:62%;height:auto">
<figcaption style="text-align:center;font-size:0.85em;font-style:italic;opacity:0.7;margin-top:0.7em;">Figure 1. The growth rule. A new unit (green) reads the inputs with random weights and writes to the output with weight zero, so the output is unchanged at the moment it is added.</figcaption>
</figure>

One consequence follows from the chain rule. The gradient of a new unit's read weights is proportional to its write weights, so on the first update after growth only the write weights move. The read weights start moving once the write weights are no longer zero.

## Step 1: a curve

A network learns y = sin(2πx) at 256 points in [-1, 1] by full-batch gradient descent (learning rate 0.05, 6,000 steps, mean squared error). Three runs: 2 units throughout, 16 units throughout, and 2 units grown to 16 at step 2,000. The grown run and the 2-unit run start from the same weights, so they are identical until growth.

<figure style="display:block; margin:2.2em 0;">
<img src="/images/growing-models/fig2-step1.png" alt="Three panels: the grown network fitting a sine curve, training loss for three runs, and the new units weights moving after growth" style="display:block;margin:0 auto;width:100%;height:auto">
<figcaption style="text-align:center;font-size:0.85em;font-style:italic;opacity:0.7;margin-top:0.7em;">Figure 2. Step 1. Left: the grown network's output just before growth (orange), just after it (dotted, on top of the orange line) and at the end (green). Middle: training loss, with growth at the dashed line. Right: how the 14 new units' weights move after growth.</figcaption>
</figure>

The largest change in the output at the growth step was exactly 0. After growth the loss fell steeply (Figure 2, middle) and both kinds of new weight moved (right): the write weights first, then the read weights, as the chain rule predicts. The final losses were 0.285 for 2 units, 0.0026 for 16 units and 0.0064 for the grown run, so the grown run ended between the two and much nearer the 16-unit run.

This step checks the mechanism and nothing more. The runs had equal step counts, not equal compute, and the 16-unit run started from different random weights.

## Step 2: MNIST at equal compute

**Setup.** One hidden layer of tanh units maps the 784 pixels of a digit to 10 class scores, trained by plain minibatch gradient descent (100 images per step, no momentum) on cross-entropy. Training a network on one example costs about 6 floating-point operations (FLOPs) per weight, so a network with fewer weights can see more examples for the same compute. Every run spends the same budget, 6.1 × 10<sup>10</sup> FLOPs, which is what a 64-unit network spends on 200,000 examples (4 passes over the training images). Five fixed widths (8, 16, 32, 64 and 128 units) compete with one grown network that spends half the budget at 16 units and the other half at 64.

Each shape gets its own learning rate, chosen from 0.01, 0.03, 0.1, 0.3 and 1.0 (extended once by a factor of 3 if the best value is at an end) on 10,000 training images held out for validation, with three seeds that are not scored. Each shape then runs with 20 new seeds and is scored once on the 10,000 test images. I fixed the comparisons and the criterion before the run produced any result: a difference is clear when its 95% bootstrap interval over seeds excludes zero.

<figure style="display:block; margin:2.2em 0;">
<img src="/images/growing-models/fig3-step2.png" alt="Validation loss over the compute budget for five fixed widths and the grown network, and final test loss per seed" style="display:block;margin:0 auto;width:100%;height:auto">
<figcaption style="text-align:center;font-size:0.85em;font-style:italic;opacity:0.7;margin-top:0.7em;">Figure 3. Step 2. Left: validation loss as the compute budget is spent, mean of 20 seeds. The grown network (black) grows at the dashed line. Right: test loss at the end of the budget, one dot per seed, with bars at the means.</figcaption>
</figure>

| Shape | Learning rate | Test loss, mean (sd) | Test error |
|---|---|---|---|
| fixed 8 | 0.1 | 0.274 (0.012) | 7.9% |
| fixed 16 | 0.1 | 0.185 (0.006) | 5.5% |
| fixed 32 | 0.3 | 0.127 (0.005) | 3.8% |
| fixed 64 | 1.0 | 0.115 (0.014) | 3.5% |
| fixed 128 | 0.3 | 0.178 (0.005) | 5.2% |
| 16 grown to 64 | 0.3 | 0.182 (0.007) | 5.4% |

**Result.** The best fixed width was 64, an interior width. At this budget the 128-unit network saw only 2 passes over the data, and each narrower network ended with a higher test loss. Against fixed 64, the grown network's test loss was higher by 0.067 (95% interval 0.060 to 0.073), its test error was higher by 1.9 percentage points, and it lost in all 20 same-seed pairs. That is the pre-registered outcome "grown clearly higher". Against fixed 16, a comparison added after the run, the grown network was lower by only 0.003 (paired over seeds, 95% interval 0.001 to 0.006 lower, better in 15 of 20 pairs). Four times the parameters for the second half of the budget bought a gain about one twentieth the size of the gap to fixed 64.

Figure 3 shows where the time went. With each shape at its tuned learning rate, the 64-unit network already had a lower validation loss than the grown network, then still at 16 units, by 15% of the budget, long before the growth point. After growth, the grown network's curve stays almost flat.

## Why the new units lagged

Three follow-up measurements, added after the result and scored on validation only, so these follow-ups never touched the test set:

1. **The new units contribute almost nothing.** With the new units' write weights set back to zero at the end of training, the grown network's validation loss rose only from 0.179 to 0.182. At the end, the new units' write weights averaged a size of about 0.1 per unit, against 3.3 for the original units (Figure 4, right).
2. **Units learn when they are there from the start.** A 64-unit network trained from scratch at the grown run's learning rate, 0.3, reached a validation loss of 0.125 during tuning, against 0.18 for the grown network at that rate. The units learn fine. Arriving late is the problem.
3. **Earlier growth and a higher learning rate help, but not enough.** At learning rate 0.3 the grown network ended between 0.179 and 0.183 whether it grew at 10%, 25% or 50% of the budget, no better than never growing (0.178). Switching to learning rate 1.0 at growth, the value tuned for fixed 64, gave 0.142 when growing at 10% and 0.161 at 25%, but 0.186 at 50%. Fixed 64 reached 0.117, and the best grown variant beat it in only 2 of 20 seeds (Figure 4, left).

The most likely explanation, consistent with these measurements and measured directly in step 3, is the one the chain rule suggests. A new unit's write weights are pushed by the error the network still makes. By the time it is added, the original units have already fitted most of what can be fitted quickly, so the error left is small and the new write weights grow slowly. Their read weights move only in proportion to those small write weights, so the new units stay close to random features. In the curve experiment the 2-unit network was still far from the target, the remaining error was large, and the new units learned quickly. A larger learning rate after growth speeds the new units up. It helped when growth was early and hurt when it was late, most likely because the larger step also disturbs the trained units.

<figure style="display:block; margin:2.2em 0;">
<img src="/images/growing-models/fig4-new-units.png" alt="Final validation loss against growth point, and write weight sizes of original and new units" style="display:block;margin:0 auto;width:100%;height:auto">
<figcaption style="text-align:center;font-size:0.85em;font-style:italic;opacity:0.7;margin-top:0.7em;">Figure 4. Follow-up on validation. Left: final validation loss against the growth point, for two learning-rate schedules, with the fixed 16 and fixed 64 networks as dashed references. Right: the size of each unit's write weights at the end of training at learning rate 0.3. The 48 new units stay far smaller than the original 16.</figcaption>
</figure>

## Step 3: when to grow, and a learning rate for new units

**Setup.** Step 3 keeps step 2's network, data, budget and growth from 16 to 64 units, with learning rate 0.3 before growth, and varies two things. The first is when to grow. A timetable grows once 5%, 10%, 25% or 50% of the budget is spent. A plateau trigger measures instead: every 100 steps it records the mean training loss, computes how fast the loss is falling per FLOP, averages that rate over the last three windows, and grows once that rate drops below a fraction r of its first measured value, for r = 0.5, 0.25 or 0.1. The second is the learning rate after growth. Under one shared rate, every weight uses 0.1, 0.3 or 1.0. Under own rates, the original units use one of 0.1, 0.3 and 1.0, and the new units use one of 0.1, 0.3, 1.0, 3.0 and 10. Each of the 14 combinations of timing and policy takes its rates from three tuning seeds on validation and is then scored on test with the same 20 seeds as step 2. As before, the comparisons and their criteria were committed before the run.

| Growth timing | Grows at (% of budget) | Test loss, one rate | Test loss, own rates |
|---|---|---|---|
| timetable 5% | 5 | 0.134 | 0.137 |
| timetable 10% | 10 | 0.145 | 0.145 |
| timetable 25% | 25 | 0.167 | 0.163 |
| timetable 50% | 50 | 0.176 | 0.172 |
| plateau, r = 0.5 | 6.3 | 0.139 | 0.140 |
| plateau, r = 0.25 | 6.3 to 7.5 | 0.140 | 0.140 |
| plateau, r = 0.1 | 8.8 to 10 | 0.143 | 0.147 |

Fixed 16 and fixed 64, rerun with the same seeds, ended at 0.185 and 0.115. No run diverged.

**Earlier growth helps steadily, and the best still loses to fixed 64.** Test loss rises with the growth point, from 0.134 at 5% of the budget to 0.176 at 50% (Figure 5, left). The best grown run on validation, growing at 5% with rate 0.1 for the original units and 1.0 for the new ones, ended 0.021 above fixed 64 (95% interval 0.013 to 0.028): the pre-registered outcome "clearly higher". Against step 2's gap of 0.067, that is about two thirds smaller. None of the timings tested matched fixed 64, and the trend gives no sign that time spent at 16 units pays for itself at this budget. I did not test growth earlier than 5%.

**A learning rate of their own rarely matters.** Own rates and one rate were within seed noise at five of the seven timings. The one clear gain came at 50%, where tuning gave the new units 3.0 and the original units 0.1, and own rates lowered the test loss by 0.005 (0.002 to 0.007). At r = 0.1 own rates were worse by 0.004, an interval that only just excludes zero (0.00002 to 0.007): three tuning seeds chose a setting the 20 scored seeds did not confirm. A rate of 10 for the new units gave validation losses between 1.4 and 5.6 in tuning at every timing, far worse than any other setting.

**The plateau trigger grows almost as soon as it can.** All three thresholds grew between 6% and 10% of the budget, next to the best timetable point, and finished between the 5% and 10% timetables, except r = 0.1 with own rates (0.147, just behind the 10% timetable's 0.145). The trigger needs four windows of 100 steps to set its reference rate, so it cannot grow before 6.3%, and at r = 0.5 it grew at that first chance in every run. On this network the fall in the loss slows almost at once, so measuring it gives the same advice as a short timetable: grow early.

**The new units are slow because little error is left.** At the first update after growth, each run recorded the size of the network's error on its minibatch (softmax output minus the one-hot target) and the size of the gradient on each new unit's write weights. For each image that gradient is the unit's activity times the error, averaged over the minibatch, so some correlation between the two is built in. The informative part is the size. Across the 140 grown runs the two rose and fell together (correlation +0.79), and the new units' gradient averaged 0.0096, about 4.5 times smaller than the 0.043 a unit of fixed 64 receives at initialization (Figure 5, right). A unit added late has little error to learn from, and growing earlier helps because it leaves more. Within the rates tried, a larger step for the new units did not make up for it.

<figure style="display:block; margin:2.2em 0;">
<img src="/images/growing-models/fig5-step3.png" alt="Test loss against growth point for timetables and the plateau trigger, and new unit gradient against remaining error" style="display:block;margin:0 auto;width:100%;height:auto">
<figcaption style="text-align:center;font-size:0.85em;font-style:italic;opacity:0.7;margin-top:0.7em;">Figure 5. Step 3. Left: test loss against the growth point for the timetables (filled, joined) and the plateau trigger (open squares), under one learning rate after growth (purple) or separate rates for the new units (green), with fixed 16 and fixed 64 as dashed references. Right: at the first update after growth, the error the network still makes against the gradient on a new unit's write weights, one dot per seed and timing (the two policies are identical up to this point, so each pair is drawn once). The dashed line is the gradient a unit of fixed 64 receives at initialization.</figcaption>
</figure>

## Steps 4 to 6: how the new units start

**Copying trained units (step 4).** Published growth methods for language models copy trained layers instead of adding blank ones [1, 2]. The widening rule of Net2Net [3] does the same for units: each of the 16 trained units gets three copies, each copy reads with its source's read weights plus a little noise, and the source's write weights are split equally among the source and its copies. Without noise the output would be unchanged, but the four units would get identical gradients and stay identical. Tuning chose noise of half the size of the source's read weights (0.5 on a grid of 0.01, 0.1 and 0.5, and more noise did worse on validation), which moved the largest class score by 0.8 to 1.9 at growth. With timetable growth at 5%, 10%, 25% and 50% of the budget and learning rates tuned as in step 3, copying beat blank units clearly at every timing, by 0.020 to 0.029, and copying at 5% ended within seed noise of fixed 64 (0.117 against 0.115).

**What copying contributes (step 5).** Copying changes two things at once: the new units start with trained read weights, and every unit's write weights start at a quarter of a trained unit's. Step 5 separates them. Its three new operators give the new units random read weights and differ only in the write weights. I ran blank and copy again as references (copy also copies the read weights):

| Operator | Trained units' writes | New units' writes | Test loss, grown at 5% | at 25% |
|---|---|---|---|---|
| blank | kept | zero | 0.137 | 0.163 |
| copy (step 4) | divided by 4 | ¼ of a trained unit's | 0.117 | 0.133 |
| new writes | kept | ¼ of a trained unit's | 0.115 | 0.125 |
| shrink | divided by 4 | zero | 0.109 | 0.117 |
| split | divided by 4 | ¼ of a trained unit's | 0.109 | 0.120 |

The test comparisons below were fixed before the run, are paired over 20 seeds, and held at all four timings. *Shrink* against *blank* was clearly lower, by 0.028 to 0.046, about as much as the full *split*: dividing the trained units' write weights by 4 carries nearly all of the gain. It moves the largest class score by 6.6 to 10 at growth, so it throws away part of what the network had fitted, and the new units' write-weight gradient at the first update rises to about 0.03, three times a blank unit's. *New writes*, which leaves the trained units alone, helped less (0.022 to 0.038). *Split* against *copy* was clearly lower, by 0.008 to 0.014, so random read weights beat noisy copies of the trained ones. A control added after the run, on validation with the three tuning seeds, divided the write weights of a fixed 64 network by 4 at the same points and changed nothing (0.1049 to 0.1059 against 0.1055), so the shrink helps only because there are new units to learn from the error it leaves.

**Confirmation (step 6).** The best step 5 run, *split* at 5%, beat fixed 64 on test by 0.007 (95% interval 0.001 to 0.013), but most of the margin came from two fixed-64 seeds that ended near 0.15 at its learning rate of 1.0, close to unstable. Step 6 reran the comparison with a stronger baseline and seeds not used before, on the same test images (so its interval measures variation between seeds, not between test sets), with the two operators carried forward from step 5: fixed widths 48, 64 and 96, each with learning rates 0.3, 0.5, 0.7, 1.0 and 1.4, and the *shrink* and *split* operators at 5% and 10%, all tuned on 5 new seeds. Then the best fixed and the best grown shape, both chosen on validation, ran on 40 new seeds. Tuning chose fixed 64 at learning rate 0.7 and *split* at 5%. Fixed 64 ended at 0.106 and the grown network at 0.108: a difference of +0.002 (95% interval −0.001 to +0.005), grown better in 16 of 40 seeds, both at 3.3% test error (Figure 6, right). On the new tuning seeds, fixed 64 scored 0.108 on validation at learning rate 0.7 against 0.113 at step 2's 1.0, and its test seeds no longer included the two high-loss runs (standard deviation 0.006 against 0.014). Step 5's apparent win came from an under-tuned baseline.

<figure style="display:block; margin:2.2em 0;">
<img src="/images/growing-models/fig6-steps4-6.png" alt="Test loss against growth point for five ways to start new units, and the 40-seed confirmation against fixed 64" style="display:block;margin:0 auto;width:100%;height:auto">
<figcaption style="text-align:center;font-size:0.85em;font-style:italic;opacity:0.7;margin-top:0.7em;">Figure 6. Steps 5 and 6. Left: test loss against the growth point for five ways of starting the new units, with the step 2 fixed 64 as a dashed reference. Right: the confirmation on 40 new seeds, fixed 64 at its retuned learning rate against the best grown network, with bars at the means.</figcaption>
</figure>

## Limits

The results hold for one budget, one network with one hidden layer, plain gradient descent and growth from 16 to 64 units. Step 6 shows how much tuning matters at this scale: a finer learning-rate grid was enough to turn step 5's clear win into parity. Steps 2 and 3 used the coarser grid, but their gaps (0.067 and 0.021) are several times larger. I did not try growth earlier than 5% of the budget, other shrink factors or other optimizers.

An earlier pilot on a small transformer language model at 10<sup>15</sup> FLOPs also found growth behind. All ten of its growth runs ended behind the best fixed width (validation loss 3.754, standard deviation 0.010 over three seeds). It had problems of its own: runs that started at width 1 barely trained, because normalization over a single dimension saturates. A trigger based on each candidate's expected gain mostly bypassed its threshold. And the best learning rate was the largest one tried. Two timetable runs avoided the first two problems, growing width 96 to 160 or 224, and still lost by 0.129 and 0.173, more than ten times the spread between seeds. The learning rate applies to them too, and the pilot did not measure why its new parts learned, so it shows only that these schedules lost under its settings. I did not rerun it. Its growth rule is the exact one that steps 2 and 3 found too slow, so a rerun should use shrunk write weights instead.

## Conclusion

Together the six steps show that a growth step being exact is not enough. The added capacity has to learn, and it learns from the error the network still makes. An exact step keeps the network's output as it is, and at the growth points tested here training had already fitted most of what the original units could, so little error was left. Trading a little of the fit for more error to learn from is what let a grown network catch up with the best fixed size, starting from a network a quarter as wide, and noisy copies of the trained read weights added nothing to that trade. On this small problem, growth reached parity in the confirmation, and step 5's apparent advantage did not hold up against a retuned baseline. The question for larger models is whether parity turns into a saving when the fixed model's size is not known in advance, or when training continues on new data, against keeping the first size or training a larger model from scratch.

## References

1. Gong, L. et al. Efficient training of BERT by progressively stacking. ICML 2019.
2. Du, W. et al. Stacking your transformers: a closer look at model growth for efficient LLM pre-training. NeurIPS 2024. arXiv:2405.15319.
3. Chen, T., Goodfellow, I. and Shlens, J. Net2Net: accelerating learning via knowledge transfer. ICLR 2016.
