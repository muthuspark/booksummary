---
title: "The Pragmatic Programmer by David Thomas and Andrew Hunt"
author: "David Thomas and Andrew Hunt"
authors: ["David Thomas", "Andrew Hunt"]
categories: ["Computing and Software Engineering"]
description: "How to build software that stays easy to change through clear ownership, shared knowledge, small experiments, defensive design, and useful feedback."
image: image.png
---

# Build Software That Can Change Safely

Software development involves changing knowledge. Users discover new needs. Developers find mistaken assumptions. Tools and operating conditions change. A program must keep working while its builders learn.

David Thomas and Andrew Hunt argue that good programmers take responsibility for this whole process. Their work includes understanding a problem, choosing a design, testing assumptions, and communicating with other people. Writing code is one part of that craft.

This summary covers the **20th Anniversary Edition**, the second edition published in 2019. The original appeared in 1999. The revision retains the book's practical philosophy while updating its treatment of subjects such as concurrency and security. The [publisher identifies the edition and credits both authors](https://www.informit.com/store/pragmatic-programmer-your-journey-to-mastery-20th-anniversary-9780135957059).

## Take Responsibility for the Work

The authors connect craftsmanship with personal responsibility. Report problems honestly. Offer possible responses when a plan fails. Keep learning, question fashionable advice, and communicate in terms your audience understands. Their [published tips](https://pragprog.com/tips/) give these habits the same standing as technical design.

They use the image of broken windows to describe tolerated neglect. A small, visible defect can signal that care no longer matters. Their response is to repair it, contain it, or make a clear plan for it.

Consider an illustrative team whose build fails every morning. Everyone learns to ignore the warning. A new failure can then hide among familiar failures. Repairing the build restores the warning's usefulness. The benefit comes from reliable feedback as well as cleaner code.

Responsibility does not mean accepting every demand. If a deadline becomes impossible, a useful response explains the options: reduce scope, move the date, or change the approach. This gives other people a decision they can make.

## Treat Ease of Change as a Design Test

The book's design principles aim to keep future changes manageable. **Orthogonality** means limiting effects between unrelated parts. **Reversibility** means preserving the ability to revise decisions. These ideas support the broader aim of adaptable code described in the [book's official overview](https://pragprog.com/titles/tpp20/the-pragmatic-programmer-20th-anniversary-edition/).

For an illustrative example, imagine a booking service. Changing the email provider should not require rewriting the rules for reserving a room. A boundary between booking decisions and message delivery can keep that change local.

My practical reading is to ask two questions during review: What other parts must change with this part? What would make this decision expensive to reverse? The answers reveal hidden dependencies.

This does not justify building a universal framework for every possible future. Such a framework adds its own work and assumptions. A small boundary around a likely source of change may offer more value than a large collection of unused options.

## DRY Protects Knowledge, Not Just Lines of Code

**DRY**, short for “Don't Repeat Yourself,” concerns duplicated knowledge. The authors explain that maintenance begins while a program is being built. Whenever understanding changes, developers must update its representations. If one rule has several independent copies, those copies can disagree.

The second edition explicitly corrects a narrow reading of DRY as a ban on copying code. Similar code can express separate rules. Different-looking code, documentation, and data definitions can repeat the same rule. The issue is whether a single change requires several coordinated edits. See the [authorized DRY excerpt](https://media.pragprog.com/titles/tpp20/dry.pdf).

Imagine a membership service with a cancellation deadline. The deadline appears in a settings file, an email template, and a help page. Changing only the setting leaves customers with conflicting instructions. A shared source could supply the value to all three places.

Now imagine two departments that happen to use the same deadline. Their policies may change independently. Combining them solely because today's values match would create a false dependency.

The practical test is therefore about meaning: **Do these pieces represent the same decision?** If they do, give that decision a clear home. If they do not, keep their independence visible.

## Learn with Prototypes and Tracer Bullets

A **prototype** answers a question through a limited experiment. A **tracer bullet** establishes a thin working path through a system, then supports further development. The book treats these as distinct approaches to uncertainty, alongside estimation and flexible design. Both appear in its [official contents](https://pragprog.com/titles/tpp20/the-pragmatic-programmer-20th-anniversary-edition/).

Suppose a team is building receipt scanning. These two illustrative tasks serve different purposes:

- A prototype checks whether a recognition tool can read faded receipts. It may ignore accounts, storage, and deployment. Its useful result is knowledge.
- A tracer bullet lets a user upload one supported receipt, process it, save the result, and view it. It has narrow scope but crosses the real system's boundaries.

The distinction matters when deciding what to keep. Experimental code may omit safeguards because it exists to answer one question. A working foundation needs appropriate quality because later work will depend on it.

Before starting, write down the uncertainty. “Can this tool read our sample?” is a useful experimental question. “Let's build something and see” gives weaker guidance about scope or completion.

## Build Defenses Against Your Own Mistakes

The authors call their defensive approach **pragmatic paranoia**. They assume that their own code can fail, as well as other people's code. Their [authorized chapter on design by contract](https://www.informit.com/articles/article.aspx?p=2982114) explains how components can state their obligations:

- Preconditions describe what must be true before an operation starts.
- Postconditions describe what the operation promises afterward.
- Invariants describe conditions that must remain true across valid states.

For an illustrative money transfer, the request needs valid accounts and an allowed amount. A successful transfer must record the corresponding debit and credit. The operation must preserve the system's accounting rules.

Making these obligations explicit helps reviewers ask precise questions. What happens after one account changes but before the other does? What evidence establishes success? Which invalid states must stop processing?

Contracts and assertions do not replace checks on untrusted input. They clarify internal expectations. My practical caution is to distinguish an expected user error from a broken internal assumption. Each needs an appropriate response. Continuing after detecting corrupt state can turn a visible fault into less visible damage.

## Use Small Steps to Keep Feedback Close

The authors' driving metaphor is simple: do not move beyond what you can see. In development, that means taking steps small enough to check, then using the result to choose the next step. Their [“Don't Outrun Your Headlights” excerpt](https://media.pragprog.com/titles/tpp20/dont-outrun-your-headlights.pdf) connects uncertainty with feedback and manageable action.

Applied to a risky import feature, this might mean starting with one representative file. Check the saved records and error handling before supporting every format. The first step should expose an important uncertainty, rather than merely produce easy work.

Basic tools support this discipline. Version control makes changes recoverable. Automated tests and repeatable builds make checks easier to run. The book's chapter on tools compares developing skill with tools to a craftsperson learning an enduring set of instruments. The [legitimate chapter preview](https://www.oreilly.com/library/view/the-pragmatic-programmer/9780135956977/f_0034.xhtml) introduces that analogy.

My application is to shorten the distance between making a change and learning its effect. A tool is valuable when it helps that learning happen reliably. Speed of typing alone is a poor measure.

## Deliver a Useful Result, Then Examine the Tradeoffs

The book reaches beyond individual code quality to requirements, teamwork, testing, and user satisfaction. Its goal is working, maintainable software that serves people. The [publisher's overview](https://www.informit.com/store/pragmatic-programmer-your-journey-to-mastery-20th-anniversary-9780135957059) places those concerns within one professional practice.

An application of this view is to ask what outcome a requested feature should produce. A customer who asks for an export may need to reconcile records. Seeing that task may reveal a simpler solution or a missing requirement. This example illustrates the principle; it is not a case from the book.

The book offers experienced practitioners' judgments, examples, and exercises. It does not establish a measured productivity gain for every recommendation. Its principles also require tradeoffs. Removing duplication can create excessive coupling. Reversible designs still have costs. Small steps need a larger purpose.

Individual effort has limits too. A developer cannot personally repair an unsafe schedule or supply missing organizational resources. Teams need time and authority to act on the problems they uncover.

A useful way to apply the book is to choose one recurring difficulty. Locate a duplicated rule, an unreliable check, or a risky assumption. Make one focused change and inspect its effect. This preserves the book's central demand: think about the work, learn from what happens, and keep improving the conditions for safe change.

## Sources

- [Addison-Wesley / InformIT: edition, author credits, overview, and contents](https://www.informit.com/store/pragmatic-programmer-your-journey-to-mastery-20th-anniversary-9780135957059).
- [Pragmatic Bookshelf: official book page and extracts](https://pragprog.com/titles/tpp20/the-pragmatic-programmer-20th-anniversary-edition/) and [authors' published tips](https://pragprog.com/tips/).
- [Authorized second-edition preface](https://media.pragprog.com/titles/tpp20/preface2.pdf), explaining the revision.
- [Authorized DRY excerpt](https://media.pragprog.com/titles/tpp20/dry.pdf), on duplicated knowledge.
- [Authorized design-by-contract chapter](https://www.informit.com/articles/article.aspx?p=2982114) and [small-steps excerpt](https://media.pragprog.com/titles/tpp20/dont-outrun-your-headlights.pdf).
- [O'Reilly: legitimate preview of “The Basic Tools”](https://www.oreilly.com/library/view/the-pragmatic-programmer/9780135956977/f_0034.xhtml).
