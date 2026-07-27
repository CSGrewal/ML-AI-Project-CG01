# Datasheet: Black-Box Optimisation Challenge Query Dataset

## Motivation

This dataset was created to support a capstone project on black-box optimisation, where the goal is to find input values that produce the highest possible output for eight unknown functions, labelled F1 through F8.

Each function represents a real-world optimisation scenario, contamination detection, a noisy machine learning log-likelihood, drug discovery, warehouse hyperparameter tuning, chemical yield optimisation, cake recipe optimisation, general machine learning hyperparameter tuning, and a general high-dimensional black-box problem.

The dataset exists because these functions cannot be inspected directly, have no known formula, and return no gradient or structural information, so the only way to learn about them is to query them and record what comes back.

The task the dataset supports is choosing, week by week, which input to try next in order to maximise each function's output within a limited number of allowed queries.

## Composition

The dataset consists of paired inputs and outputs for each of the eight functions, collected one pair per function per week.

Each input is a vector of real numbers, with every value bounded between 0 and 1, and the number of values in the vector depends on the function, two for F1 and F2, three for F3, four for F4 and F5, five for F6, six for F7, and eight for F8.

Each output is a single real number, since no gradient, confidence interval, or other structural information is ever returned.

After ten weeks the dataset contains ten input and output pairs for each function, so eighty data points in total across all eight functions.

The main gap in the dataset is coverage of the input space. Because later queries are chosen based on what worked well in earlier queries, the sampled points cluster around a narrowing region for each function rather than spreading out evenly, which means large parts of the possible input range for every function remain completely untested.

This is most visible for F1, where testing has concentrated on one central area and two corners of the input space, leaving the rest unexplored.

The higher dimensional functions such as F7 and F8 have even sparser coverage relative to the size of their input space, since ten points cannot meaningfully sample a six or eight dimensional region.

## Collection process

Every input was generated using a bounded random sampling approach in Python, drawing values from a uniform distribution within a range chosen for that week based on the previous result, then rounding to six decimal places.

The strategy behind choosing those ranges changed over the ten weeks. In the first two weeks the ranges were chosen intuitively, based on general reasoning about where a reasonable answer might sit for each type of function.

From around week three onward, the ranges were chosen using a finite difference style approach, where the direction of the previous step was compared to the previous result to estimate whether a further step in the same direction was likely to help, and the sampling range for the next week was centred on that estimated direction.

When a function's output dropped sharply after a step, that was treated as a sign of overshooting past a good region, and the next range pulled back toward the last known good point rather than continuing further in the same direction.

In week seven, a lightweight Gaussian process based approach was introduced for F1 and F2 specifically, since as two dimensional functions they had accumulated enough data points relative to their dimensionality to support a simple surrogate model, while F3 through F8 continued on the manual heuristic approach because their higher dimensionality meant the available query budget could not support a reliable surrogate model.

Collection took place over ten weeks, with one query submitted per function per week, so ten input and output pairs were collected per function in total by the time of this datasheet.

## Preprocessing and uses

The only transformation applied to the raw data is rounding each input value to six decimal places at the point of generation, and outputs are recorded exactly as returned with no rounding, filtering, or normalisation applied.

No missing values, outliers, or duplicate entries have been removed, since every query and its returned output is kept as collected.

The dataset is intended to be used for analysing the trajectory of an iterative optimisation strategy, for comparing performance across functions of different dimensionality, and for supporting the written reflections and reports produced as part of this capstone project.

It is not intended to be used to draw conclusions about the true underlying shape of any of the eight functions, since ten points per function is far too sparse to characterise a function's global behaviour, confirm the absence of multiple peaks, or serve as ground truth for any other project.

It should also not be treated as a representative sample of the input space, since the collection process deliberately concentrates queries around promising regions rather than sampling evenly.

## Distribution and maintenance

The dataset lives in this capstone project's GitHub repository alongside the query generation code and the weekly written reflections, and is intended to be used only within the scope of this course assignment.

There are no formal terms of use beyond the academic requirements of the capstone project itself, and the dataset is not intended for redistribution or reuse outside that context given that the underlying functions and their scoring are provided by the course rather than owned by the person collecting the data.

The dataset is maintained by the student completing the capstone project, who is responsible for appending each week's new query and result and for correcting any transcription errors identified during review.

No further updates are planned once the capstone project's query budget is exhausted, at which point the dataset becomes a fixed historical record of the ten week optimisation process.
