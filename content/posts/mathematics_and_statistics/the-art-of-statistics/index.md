---
title: "The Art of Statistics by David Spiegelhalter"
author: "David Spiegelhalter"
authors: ["David Spiegelhalter"]
categories: ["Mathematics and Statistics"]
description: "How to learn from data by asking clear questions, checking comparisons, testing predictions, and communicating uncertainty without false confidence."
image: image.png
---

## Learning from data requires judgment at every step

A number can be correct and still support a misleading story. A large dataset can describe the wrong people. A successful prediction can rest on a pattern that will soon disappear.

In *The Art of Statistics*, David Spiegelhalter explains how to turn observations into useful knowledge. His central argument is that statistics is a process of asking questions, making comparisons, and judging uncertainty. Calculation serves that process. It cannot replace it.

The book moves from describing data to investigating causes, building predictions, and weighing evidence. It introduces technical ideas through practical problems, with little reliance on equations. Spiegelhalter describes this approach in his [introduction to the book in *Numeracy*](https://digitalcommons.usf.edu/numeracy/vol13/iss1/art7/). The UK subtitle is *Learning from Data*; the US edition uses *How to Learn from Data*. The author's [companion website](https://dspiegel29.github.io/ArtofStatistics/) confirms that their content is the same.

## Begin with a question and a plan

Spiegelhalter uses the **PPDAC cycle**: Problem, Plan, Data, Analysis, and Conclusion. First define what you want to know. Then decide what observations could answer it. Collect and examine those observations. Finally, state what the evidence supports and what remains uncertain. His [book-launch lecture](https://www.lse.ac.uk/asset-library/events/20190327-learning-from-data.pdf) presents this as an alternative to treating statistics as a bag of formulas.

Here is an invented application. A library wants to know whether longer opening hours would help residents. Counting evening visitors answers only part of the question. The library also needs to consider people who cannot currently visit, the cost of staffing, and whether evening use would replace daytime use.

A useful plan might test longer hours at selected branches and compare changes with similar branches. It would define success before collecting results. The conclusion might then prompt a better question, such as which evenings serve people who otherwise lack access.

The cycle gives the investigation a purpose. It also exposes decisions that a finished chart can hide.

## Ask what the observations actually represent

Data is a record made through particular choices and procedures. A survey records answers, which may differ from behavior. An administrative database records what an organization recognizes and enters. Missing records may follow a pattern.

Spiegelhalter's lecture uses surveys of sexual behavior to distinguish several problems: unreliable reports, people who do not respond, and groups outside the survey's reach. These are different gaps between the observations and the population we want to understand. A larger sample does not automatically close them.

For an illustrative example, a website poll about internet access will miss some of the people with the weakest access. Collecting more responses through the same channel can make the result look more precise while preserving the bias.

This distinction matters throughout the book. **Random variation** concerns how results differ across possible samples. **Bias** concerns systematic departures caused by selection, measurement, or other features of the investigation. A narrow uncertainty interval may account for the first while leaving the second largely untouched.

## Describe differences without distorting them

An average compresses information. That can help readers, but it can also hide the shape of a distribution. The mean adds values and divides by their count. The median identifies the middle value. Extreme observations can move the mean much more than the median.

Spiegelhalter also emphasizes how the presentation of risk changes its impact. In his [risk-communication lecture](https://www.sas.com/content/dam/SAS/documents/event-collateral/2019/ja/sas-users-group-meeting/Presentations/sirspiegelhalter-keynote.pdf), he recommends absolute risks and expected counts with a common denominator.

Consider invented rates for a machine fault. Suppose a change reduces the fault rate from 2 in 100 machines to 1 in 100 over a year. This is a 50 percent relative reduction. It is also an absolute reduction of one percentage point: one fewer fault per 100 machines. Both descriptions are correct. The relative reduction alone leaves out the starting risk.

Good communication supplies the comparison group, the time period, and the relevant total. It helps readers understand scale before reacting to a dramatic percentage.

## A relationship does not establish a cause

Spiegelhalter's [chapter on causation](https://lanekenworthy.net/wp-content/uploads/2020/01/reading-spiegelhalter2019-pp95to119.pdf) examines how an association between socioeconomic position and brain-tumor diagnoses became a headline suggesting that university attendance caused tumors. Differences in diagnosis and recording offered another possible explanation.

A causal question asks what would change if we intervened. Observing that two groups differ does not establish what produced the difference. **Confounding** occurs when another factor helps explain both the exposure and the outcome.

Random assignment strengthens a comparison because treatment allocation does not systematically follow participants' existing characteristics. It does not guarantee identical groups. Blinding, fair follow-up, and consistent measurement also matter.

When randomization is impossible, observational evidence can still inform causal reasoning. The comparison needs more careful assumptions and checks. Repeating the phrase “correlation does not imply causation” is a starting point. The useful next step is to identify competing explanations and ask what evidence would distinguish them.

## Models explain patterns and test predictions

A **regression model** describes how an outcome varies with one or more recorded features. Spiegelhalter uses family-height data to introduce this idea. His [companion analysis](https://dspiegel29.github.io/ArtofStatistics/05-1-sons-fathers-heights/05-1-galton-heights-x.html) compares fathers' and sons' heights and fits a line through their relationship.

A fitted line summarizes an average pattern. Individual observations still vary around it. A coefficient describes a relationship under the model's assumptions; it does not automatically describe the result of an intervention.

Prediction adds another test: does the model work on observations it did not use for fitting? The book explores Titanic survival using passenger characteristics. The publisher highlights this example, and the launch lecture compares several predictive methods. A model can fit its training records too closely, learning accidental details. This is **overfitting**.

The practical lesson is to reserve fresh data for evaluation. Also ask what success means. Correct yes-or-no classifications are useful, but probability estimates can reveal more about the quality of a prediction. The model's “luckiest survivor” is a survivor whom its recorded features made look unlikely to survive. That is a model-based description, not a complete account of the person's experience.

## Put uncertainty around an estimate

A sample gives one estimate among many that different samples could produce. Spiegelhalter introduces the **bootstrap** to make this variation concrete. The author's [worked bootstrap analysis](https://dspiegel29.github.io/ArtofStatistics/07-1-2-3-distributions-of-partners%2Bbootstrap/07-1-2-3-partners-bootstrap-x.html) repeatedly draws from the observed records and recalculates the mean.

In the ordinary bootstrap, each draw is made with replacement. The same record can appear more than once in a resampled dataset. Variation across the resulting estimates approximates sampling uncertainty under suitable conditions. It does not create evidence about people missing from the original sample.

Confidence intervals express uncertainty through a procedure with a defined long-run performance. For example, a 95 percent confidence procedure covers the fixed target in about 95 percent of repeated applications when its assumptions hold. It does not assign a 95 percent probability to that target being inside one particular observed interval. [NIST's explanation](https://www.itl.nist.gov/div898/handbook/prc/section1/prc14.htm) clarifies this distinction.

## Evidence needs more than a significance threshold

A **p-value** asks how often a specified statistical model would produce a result at least as extreme as the observed one. Often the model includes a null hypothesis of no effect. The p-value does not give the probability that this hypothesis is true.

A small p-value also does not establish that an effect is large or useful. A large one does not establish that no effect exists. The [American Statistical Association's statement](https://www.amstat.org/asa/files/pdfs/p-valuestatement.pdf) independently supports these cautions and the need for full reporting.

Spiegelhalter's Shipman example makes the stakes of testing concrete. Monitoring unusually high mortality requires a rule for when to investigate. False alarms and missed warnings both have costs. His [companion monitoring analysis](https://dspiegel29.github.io/ArtofStatistics/10-3-4-Shipman-cumulative-frequency-and-SPRT/10-3-4-shipman-sprt-x.html) demonstrates sequential testing. An alarm identifies a pattern needing investigation; it does not prove criminal conduct.

The wider problem is selective analysis and reporting. Trying many comparisons and showing only the striking result conceals how many opportunities chance had to produce it. Planning analyses, reporting choices, and making work open to checking help readers assess the evidence.

## Bayesian reasoning makes updating explicit

The book also introduces Bayesian inference. A **prior distribution** expresses uncertainty before considering the current evidence. A **likelihood** describes how compatible that evidence is with different possibilities. Combining them produces a **posterior distribution**, the updated uncertainty.

Spiegelhalter's launch lecture illustrates this through the identification of Richard III's remains. Different kinds of evidence gain meaning through comparison with alternative explanations.

This approach does not remove judgment. The prior and the model still need reasons. Evidence that strongly favors one explanation over another can change belief greatly, but its meaning depends on the alternatives being compared.

## What readers can use, and what the book cannot supply

My practical reading of the book is to carry five questions into any numerical claim:

- What question was the investigation designed to answer?
- Who or what do the observations leave out?
- Does the comparison support description, prediction, or causation?
- Which uncertainties does the calculation include?
- Would the conclusion survive fuller reporting or fresh data?

The book builds statistical literacy rather than complete working competence. Understanding a bootstrap or regression in words does not qualify a reader to use it in every setting. Study design, model checking, and subject knowledge still require practice.

Another limit follows from the book's own argument. Better analysis can clarify consequences, but it cannot decide which costs, benefits, or risks people should accept. That requires values as well as evidence. The durable skill Spiegelhalter teaches is to make the reasoning visible enough for others to inspect.

## Sources

- [Penguin: book and verified author credit](https://www.penguin.co.uk/books/294857/the-art-of-statistics-by-spiegelhalter-david/9780241258767).
- [David Spiegelhalter: introduction in *Numeracy*](https://digitalcommons.usf.edu/numeracy/vol13/iss1/art7/) and [official companion data, code, and corrections](https://dspiegel29.github.io/ArtofStatistics/).
- [LSE: author's book-launch lecture slides](https://www.lse.ac.uk/asset-library/events/20190327-learning-from-data.pdf); [author's risk-communication lecture](https://www.sas.com/content/dam/SAS/documents/event-collateral/2019/ja/sas-users-group-meeting/Presentations/sirspiegelhalter-keynote.pdf).
- [Book excerpt: “What Causes What?”](https://lanekenworthy.net/wp-content/uploads/2020/01/reading-spiegelhalter2019-pp95to119.pdf), hosted by sociologist Lane Kenworthy.
- [NIST: confidence intervals](https://www.itl.nist.gov/div898/handbook/prc/section1/prc14.htm); [American Statistical Association: significance and p-values](https://www.amstat.org/asa/files/pdfs/p-valuestatement.pdf). These support the technical explanations, rather than supply new findings attributed to the book.
