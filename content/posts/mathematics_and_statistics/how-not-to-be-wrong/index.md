---
title: "How Not to Be Wrong by Jordan Ellenberg"
author: "Jordan Ellenberg"
authors: ["Jordan Ellenberg"]
categories: ["Mathematics and Statistics"]
description: "How mathematical thinking exposes missing evidence, misleading trends, lucky patterns, and false certainty in everyday decisions."
image: image.png
---

## Mathematics helps us ask what a convincing story leaves out

In *How Not to Be Wrong: The Power of Mathematical Thinking*, Jordan Ellenberg argues that mathematics strengthens ordinary reasoning. Its value extends beyond calculation. It helps us identify assumptions, compare explanations, and recognize when a question has no single answer.

The book develops this argument through five areas: linearity, inference, expectation, regression, and existence. The [author's published contents](https://quomodocumque.wordpress.com/2014/04/22/how-not-to-be-wrong-table-of-contents/) show this unusually broad scope. Statistics sits beside geometry, voting, and the foundations of mathematics. The connecting concern is how to reason carefully when intuition supplies an answer too quickly.

## Missing evidence can reverse the conclusion

Ellenberg opens with Abraham Wald's work on aircraft protection during World War II. Returning planes showed more bullet holes in some areas than others. The apparent lesson was to add armor where the holes were concentrated.

Wald asked about the planes that had failed to return. In Ellenberg's account, the relatively unmarked engines on surviving planes pointed to a danger: aircraft hit there were less likely to survive. Damage records from returning planes could not represent all aircraft exposed to fire. The [publisher's authorized excerpt](https://penguinrandomhousehighereducation.com/book/?isbn=9780143127536) presents this as an example of **survivorship bias**.

The hero illustration is a conceptual model of this reasoning, rather than a historical damage chart.

Here is an application beyond the book's example. Suppose a course advertises the careers of its most successful graduates. Their achievements may be real. Yet the useful comparison also includes those who left, struggled, or never found related work. Before asking how successful participants succeeded, ask which participants remain visible.

## A straight line can be useful within a limited range

**Linearity** means, in this context, that equal changes in an input produce equal changes in an output. Ellenberg challenges the habit of extending this relationship without checking where it stops working. His discussions of policy and growth show why the shape of a relationship matters.

Consider an invented example. A shop adds an assistant and serves more customers. Adding a second assistant may help too. But adding twenty assistants to the same small room will not multiply service at the original rate. Counter space, demand, and coordination become limits.

A straight line may approximate the first few changes well. That does not make it a reliable description of the whole system. This distinction also helps explain the usefulness of calculus: a curve can look nearly straight over a sufficiently small region.

The practical question is therefore about range. What observations support the model? What changes when we move beyond them? A rising percentage cannot keep rising at the same rate once it reaches its upper bound. A useful local pattern needs a separate argument before it becomes a distant forecast.

This is not a reason to reject simple models. It is a reason to state where their simplicity remains helpful.

## A rare pattern needs a fair account of the search

In the inference section, Ellenberg asks how observations can support a conclusion. His Baltimore stockbroker story exposes one trap. A recipient sees a sequence of correct market predictions and infers unusual skill. But a sender can send opposite predictions to different groups, then continue contacting only those who received the correct prediction. The impressive record is selected after the outcomes are known.

The same structure appears when people search many datasets or possible patterns and report only a striking match. The important probability concerns the whole search procedure. It cannot be assessed fairly by pretending the winning pattern was the only one considered.

The general lesson is to ask how many opportunities there were to find something impressive. A prediction record needs its selection history as well as its successful outcomes.

A **p-value** addresses a narrower question: under a specified statistical model, how often would a result at least as extreme as the observed result occur? It does not give the probability that the hypothesis is true. It also does not tell us whether an effect is important. The [American Statistical Association's 2016 statement](https://www.amstat.org/asa/files/pdfs/p-valuestatement.pdf) supports these distinctions. That statement is later context, rather than a source Ellenberg used in this book.

The useful response is to examine the study design, disclose the analyses tried, and seek fresh evidence. A threshold cannot carry the whole argument.

## Updating a belief requires comparing explanations

Ellenberg also introduces Bayesian inference. A **prior** represents what we believe before considering the new evidence. We then compare how likely that evidence would be under different explanations. Combining these gives an updated belief, or **posterior**.

Here is an invented example. A warehouse alarm sounds. That observation fits a break-in, but it can also fit a faulty sensor. If faulty sensors are common and break-ins rare, an alarm alone may leave substantial doubt. Evidence of a forced door would change the comparison much more.

The point is to ask what else could produce the observation. Evidence gains force when it distinguishes explanations. Bayesian calculation makes this comparison explicit, but it does not choose defensible assumptions for us. A poor model can produce a precise answer to the wrong question.

## Expected value describes an average, not a promise

**Expected value** combines possible outcomes by weighting each by its probability. Ellenberg develops this idea through the Massachusetts Cash WinFall lottery. Under particular conditions, prize money moved into lower prize tiers. Organized groups recognized that these rules could make ticket purchases favorable in expected monetary terms. The [MAA's account of Ellenberg's lecture](https://maa.org/news/using-math-to-uncover-deeper-insights-of-the-world-a-review-of-jordan-ellenbergs-how-not-to-be-wrong-the-power-of-mathematical-thinking/) explains the mechanism.

The exception depends on the rules. It does not establish that ordinary lottery play is profitable.

For an invented calculation, imagine paying two tokens for a game that returns ten tokens with probability one in four and zero otherwise. The expected payout is two and a half tokens. The expected net gain is half a token. Yet a single play still loses the entry cost three times out of four.

The average and the experience of one player answer different questions. The ability to absorb losses matters too.

Ellenberg's airport discussion adds a related point. Arriving earlier reduces the risk of missing a flight but increases waiting time. A policy that prevents every possible miss may impose large costs across many journeys. The [publisher's reading guide](https://www.penguinrandomhouse.com/books/312349/how-not-to-be-wrong-by-jordan-ellenberg/9780698162280/readers-guide) explicitly raises the limits of extending this argument to other risks. My practical interpretation is to compare consequences before applying the analogy. Different losses deserve different weights.

## Extreme results often become less extreme

Ellenberg's regression section examines why exceptional performance may be followed by something more ordinary. **Regression toward the mean** occurs when we select extreme observations from measurements that are not perfectly correlated across occasions.

An invented workplace example makes the problem concrete. A manager gives extra coaching only to employees with the worst weekly results. Some had a bad week partly because of unusual interruptions. Their results may improve when those interruptions do not recur, even if the coaching has no effect.

That does not prove the coaching failed. It means the before-and-after comparison cannot isolate its contribution. A suitable comparison group would help. Bland and Altman's [statistical explanation](https://pmc.ncbi.nlm.nih.gov/articles/PMC2540330/) supports this caution.

Regression is an average tendency under particular conditions. It is not a force that pushes every person toward mediocrity. Nor does a run of bad luck make good luck due. For independent events, earlier outcomes do not create a compensating obligation in later ones.

## A group's preferences may not form one coherent preference

The final part asks whether the object we want to measure or define exists in the form we imagine. Ellenberg's voting discussion challenges the idea that an election merely reveals a single, already coherent public preference.

Consider this illustrative vote among three people choosing a meeting day. Each person's ranking is internally consistent:

| Voter | First choice | Second choice | Third choice |
| --- | --- | --- | --- |
| A | Monday | Tuesday | Wednesday |
| B | Tuesday | Wednesday | Monday |
| C | Wednesday | Monday | Tuesday |

Two prefer Monday to Tuesday. Two prefer Tuesday to Wednesday. Two prefer Wednesday to Monday. Majority comparisons form a cycle. There is no day that defeats both alternatives. The [Stanford Encyclopedia of Philosophy](https://plato.stanford.edu/entries/social-choice/) explains this Condorcet paradox.

My reading of its significance is institutional: the voting rule helps determine the answer. It cannot always uncover a unique answer hidden beneath individual preferences. This does not make voting pointless. It makes the choice of procedure consequential.

The book connects such questions with mathematical formalism: specify rules and assumptions, then investigate what follows. Different geometries can be coherent under different starting rules. The [London Mathematical Society's review](https://www.lms.ac.uk/sites/lms.ac.uk/files/files/September%202014.pdf) highlights Ellenberg's connection between axiomatic geometry and legal formalism.

## What the book gives readers, and where it stops

My practical reading is to pause at four points: who is missing, where a model stops applying, how many patterns were searched, and which alternative explanation remains possible. These questions help turn a persuasive number into an inspectable argument.

The book supplies concepts and stories rather than complete training in statistical practice. Recognizing selection bias does not automatically repair a dataset. Understanding expected value does not establish which risks someone should accept. Mathematical consistency also cannot settle a dispute about values.

Ellenberg's strongest contribution is a disciplined willingness to remain uncertain. Readers can reject an unsupported conclusion without claiming to know the correct answer. They can also act while stating the assumptions on which their decision depends.

## Sources

- [Jordan Ellenberg: official book page](https://www.jordanellenberg.com/how-not-to-be-wrong/) and [author's table of contents](https://quomodocumque.wordpress.com/2014/04/22/how-not-to-be-wrong-table-of-contents/).
- [Penguin Random House: verified credit and authorized excerpt](https://penguinrandomhousehighereducation.com/book/?isbn=9780143127536), and [reading guide](https://www.penguinrandomhouse.com/books/312349/how-not-to-be-wrong-by-jordan-ellenberg/9780698162280/readers-guide).
- [MAA: discussion of Ellenberg's lottery lecture](https://maa.org/news/using-math-to-uncover-deeper-insights-of-the-world-a-review-of-jordan-ellenbergs-how-not-to-be-wrong-the-power-of-mathematical-thinking/); [LMS: September 2014 review](https://www.lms.ac.uk/sites/lms.ac.uk/files/files/September%202014.pdf).
- Technical context: [ASA on p-values](https://www.amstat.org/asa/files/pdfs/p-valuestatement.pdf), [Bland and Altman on regression toward the mean](https://pmc.ncbi.nlm.nih.gov/articles/PMC2540330/), and [Stanford on social choice](https://plato.stanford.edu/entries/social-choice/). These clarify concepts; they are not additional findings attributed to Ellenberg.
