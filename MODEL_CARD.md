 # Model Card: BBO Capstone Optimisation Approach

## Overview

The approach documented here is a manual, iterative black-box optimisation strategy developed for the Black-Box Optimisation Challenge capstone project.

It is version 3 of the approach, reflecting three distinct phases of development across the ten weeks of the project.

It is not a trained machine learning model in the conventional sense, but rather a rule based decision process, combined for two of the eight functions with a lightweight Gaussian process surrogate model, used to choose one new query per function per week.

## Intended use

This approach is suitable for sequentially optimising unknown functions where only a single scalar output is returned per query, where no gradient or structural information is available, and where the query budget is small relative to the dimensionality of the input space.

It is well suited to the two dimensional functions in this project, where enough data has accumulated to support a simple surrogate model, and reasonably well suited to the moderately dimensioned functions where a finite difference style heuristic can still extract useful directional information from consecutive queries.

It is not well suited to the higher dimensional functions in this project, F7 and F8, where ten queries cannot meaningfully characterise a six or eight dimensional space, and it should not be used in any setting where a confirmed global optimum, rather than a locally improved point, is required.

It should also not be treated as a general purpose optimisation method outside the constraints of this project, since it was designed specifically around a one query per function per week budget with no gradient access.

## Details

The strategy evolved through three phases over the ten rounds.

In weeks one and two, input choices were based on intuitive reasoning about each function's likely behaviour given its real world description, with limited use of the returned outputs to guide subsequent choices.

From week two into week three, the approach shifted to outcome driven heuristic nudges, where a step that produced a better result was extended in the same direction and a step that produced a worse result triggered a pullback toward the last good point.

From week three onward, this was formalised into a finite difference style method, where the change in input between two consecutive weeks was compared against the change in output to estimate a rough local direction of improvement, and the next query's sampling range was centred on continuing in that estimated direction.

In week seven, a Gaussian process based surrogate model was introduced specifically for F1 and F2, since these two dimensional functions had by then accumulated enough data points to support fitting a simple model, while F3 through F8 remained on the finite difference heuristic because their higher dimensionality meant the available data density stayed too low for a surrogate model to be reliable.

Across all ten rounds, decisions were also informed by tracking each function's best known result to date and by explicitly comparing each week's outcome against that history rather than only against the immediately preceding week.

## Performance

Performance is tracked as the best output achieved to date for each function, since the objective throughout has been maximisation rather than any target value.

Several functions showed clear improvement trajectories across the ten weeks. F4 and F5 both reached new best results by week nine, F5 in particular showing an almost uninterrupted upward trend since week five.

F3 has shown steady recovery toward its early best after a poor step in week two.

F2 improved to a clear best by week six before subsequent steps overshot in both directions, which helped narrow down the likely location of its peak.

F1 has remained on the extreme edge of numerical underflow throughout the project, and comparing the exponents of its near zero outputs on a log scale, rather than the raw values, has been the only way to extract any directional signal at all.

F6, F7 and F8 have shown smaller, noisier movements with occasional new bests followed by small dips, consistent with the strategy operating near a local optimum rather than still climbing steeply.

No formal metric such as regret or convergence rate has been calculated, since with only ten data points per function and no access to the true optimum, the raw trend in best known output over time is the most honest summary available.

## Assumptions and limitations

The central assumption behind this approach is that each function changes gradually across its input space and has one main region of high output rather than several separate high regions scattered apart from each other, so that small steps taken from a good result will keep moving toward something better.

This assumption has not been tested and cannot be tested within the constraints of this project, since one query per function per week gives no way of telling a single peaked function apart from one with several good regions of similar value.

If any of the eight functions have more than one high region, this approach would climb the first one found and never discover a better one elsewhere, and this risk grows with dimensionality, since the higher dimensional functions have had proportionally far less of their input space explored.

A second limitation is that the query budget makes it impossible to properly balance exploring new areas of the input space against refining a known good one, so the results reported here describe locally improved points rather than confirmed global optima.

A third limitation is that the reasoning behind some decisions, such as how much weight to give a short recent trend versus a longer running one, has not been written down as an explicit rule, which means the approach is easier to follow after the fact than to reproduce exactly from the recorded data alone.

## Ethical considerations

Because this approach is used only within an academic capstone project on functions with no real world consequences attached to their outputs, the main ethical consideration is transparency rather than any direct risk of harm.

Recording the reasoning behind each query alongside the data itself, rather than only recording the final chosen input, makes the process auditable and allows the strategy's assumptions and limitations to be examined rather than treated as a hidden step.

This matters for real world adaptation because the functions in this project stand in for genuine applications such as drug discovery and chemical yield optimisation, where a black-box strategy that quietly assumes single peaked behaviour, without stating that assumption, could lead a real team to stop searching too early or to trust a result that is only a local optimum.

Making these assumptions explicit, as this model card attempts to do, is a small but meaningful step toward making a black-box strategy something other people can properly evaluate rather than take on faith.

Adding further detail, such as an explicit stated rule for weighting recent results against longer trends, would likely improve reproducibility further, though the current level of detail is sufficient for the scope and stakes of this particular capstone project.
