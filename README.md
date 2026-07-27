# ML-AI-Project-CG01
Captsone Project for Imperial Business School ML &amp; AI Certification
# BBO Capstone Project

Ten weeks of iterative black-box optimisation across eight hidden functions, documented as it happened rather than tidied up after the fact.

## Contents

- What this repository tracks
- The eight functions, what goes in and what comes back
- The rules of the game
- How the strategy actually changed, week by week
- Datasheet
- Model card

## What this repository tracks

This repository is the working record of a ten-week black-box optimisation challenge, where the task is to push the output of eight unrelated hidden functions as high as possible without ever seeing their formulas, gradients, or internal structure. Each function is dressed up as a different real problem, contamination detection, drug discovery, warehouse stock placement, chemical yield, a cake recipe, ML hyperparameter tuning, and two functions that are simply labelled as noisy or high-dimensional black boxes. Underneath the framing, all eight are the same kind of problem, a scalar reward returned for a vector input, with nothing else given away.

What makes this repository worth reading rather than just a folder of query logs is that the strategy did not stay fixed. It started from guesswork, moved through simple outcome-based rules, then into a proper finite-difference method, and eventually split into two tracks, a lightweight surrogate model for the two functions with enough data to support one, and continued manual stepping for the rest. That split, and the reasoning behind it, is the main thing this README exists to explain.

## The eight functions, what goes in and what comes back

Every input is a vector of real numbers between zero and one, one value per dimension, and every output is a single number with no gradient, no confidence interval, and no explanation attached. Dimensionality is fixed per function and ranges from two up to eight.

Function 1, two dimensions, contamination detection in a field where only closeness to the source produces a non-zero reading.

Function 2, two dimensions, a mystery ML model returning a log-likelihood score with a noisy component.

Function 3, three dimensions, a drug discovery problem testing combinations of three compounds.

Function 4, four dimensions, warehouse stock placement for a high-volume online retailer, where recalculating is expensive and infrequent.

Function 5, four dimensions, chemical yield from a factory process.

Function 6, five dimensions, a cake recipe defined by five ingredient quantities.

Function 7, six dimensions, ML hyperparameter tuning across six settings such as learning rate and regularisation strength.

Function 8, eight dimensions, described only as a complex black box with no further domain framing given.

A representative round of submitted inputs and the outputs they returned:

Function 1 input [0.614737, 0.396461], output 6.226232668192034e-32

Function 2 input [0.690529, 0.892660], output 0.5002239120275475

Function 3 input [0.464044, 0.615213, 0.493725], output -0.006685469781677028

Function 4 input [0.531596, 0.412437, 0.373992, 0.161681], output -4.916398659845253

Function 5 input [0.022363, 0.892463, 0.998163, 0.995284], output 3105.096307502482

Function 6 input [0.781264, 0.200326, 0.752584, 0.744204, 0.040886], output -0.7999314451075569

Function 7 input [0.045896, 0.611237, 0.201324, 0.240758, 0.360965, 0.658820], output 1.1457151647175776

Function 8 input [0.249757, 0.035509, 0.108362, 0.080324, 0.379373, 0.467479, 0.445868, 0.630205], output 9.7252039628929

## The rules of the game

Every function is being maximised, no exceptions and no hidden minimisation targets. The binding constraint is not compute in the abstract, it is the submission schedule, exactly one input vector per function per week, with the previous week's output as the only new information gained before the next decision has to be made. Ten weeks in, that means ten data points per function, no more, and every one of those points was chosen under uncertainty rather than with hindsight. A query wasted on a poor guess cannot be re-run, which is the main reason the strategy leans on comparing each week against the full history rather than just the immediately preceding result.

## How the strategy actually changed, week by week

Week one was closer to informed guessing than optimisation, picking a starting point for each function based on what its real-world description suggested, with no prior output yet to react to. Week two introduced the first real feedback loop, a better result meant a small nudge from the same point, a worse result meant abandoning that region for a different one entirely. That rule was crude and occasionally wrong, but it produced the first two data points per function, which is what made anything more structured possible.

From week three, with two points in hand for every function, the approach shifted to an actual finite-difference estimate, treating the change in input between two weeks and the resulting change in output as a rough local gradient, then continuing in that direction if it paid off or reversing and pulling back if it did not. This has stayed the core method for six of the eight functions ever since, refined mainly by how much weight to give a short recent trend against a longer one, F4's climb to a new best in week nine and F5's near-unbroken run of improvements since week five are the clearest evidence the method works when a function behaves smoothly.

Week seven marked the one structural change to the method itself, introducing a lightweight Gaussian process surrogate for F1 and F2 only. The decision was driven by data density rather than by the calendar, F1 and F2 are two-dimensional, so by week seven they had accumulated enough points relative to their dimensionality for a surrogate to be worth fitting, while F3 through F8 had not, and the higher-dimensional functions among them, F7 and F8 in particular, are not expected to reach that threshold at any point in a ten to fifteen week budget. F3 through F8 have therefore stayed on the finite-difference heuristic throughout, not as a fallback but as the deliberately correct choice given how sparse ten points are across five to eight dimensions.

Reading each function also required different judgement calls rather than one blanket rule. F1's outputs sit so close to numerical underflow that raw values are close to meaningless, comparing the exponents on a log scale has been the only reliable way to read direction there. F6 and F2 both produced sharp drops after a step at various points, read as overshoot past a good region rather than as a sign the whole direction was wrong, and corrected by pulling back toward the best point on record rather than reversing blindly. F7 and F8 have both plateaued in the most recent weeks, small dips followed by small recoveries around a fairly stable best, treated as a sign the current region is close to a local optimum rather than as noise to chase further.

## Datasheet

The dataset of collected queries and outputs is documented separately in [DATASHEET.md](https://github.com/CSGrewal/ML-AI-Project-CG01/blob/main/DATASHEET.md), covering why it was collected, what it contains, how it was gathered week by week, what transformations were applied, and where its coverage of the input space is thin.

## Model card

The optimisation approach itself, across all three phases and the split between the surrogate and heuristic tracks, is documented separately in [MODEL_CARD.md](https://github.com/CSGrewal/ML-AI-Project-CG01/blob/main/MODEL_CARD.md), covering intended use, performance across all eight functions, the core assumption the whole approach rests on, and where it is expected to fail.
