---
title: "Code by Charles Petzold"
author: "Charles Petzold"
authors: ["Charles Petzold"]
categories: ["Computing and Software Engineering"]
description: "How signals, binary numbers, switches, logic gates, and memory combine to make a computer execute instructions."
image: image.png
---

# How Simple Switches Become a Computer

A computer can seem like a sealed box with almost unlimited powers. Charles Petzold opens that box through a sequence of small constructions. Each construction solves a problem that the previous one leaves unfinished. A signal carries a message. A circuit combines signals. Memory preserves a result. A processor follows instructions that coordinate these parts.

The central idea of *Code: The Hidden Language of Computer Hardware and Software* is that complex computing rests on understandable operations. Its complexity comes from how those operations fit together and repeat. Petzold teaches this by building mechanisms, rather than asking readers to accept a computer as an unexplained starting point.

This summary follows the **second edition**, released in 2022. The original appeared in 1999. In his [second-edition preface](https://ptgmedia.pearsoncmg.com/images/9780137909100/samplepages/9780137909100_Sample.pdf), Petzold explains his choice of old technologies to teach lasting principles. He also identifies a major goal of the revision: showing the workings of a CPU in greater depth.

## A Code Connects a Physical Signal to a Meaning

Petzold begins with communication. Flashlights, Morse code, and Braille help establish that a message can travel through a medium different from ordinary speech. What matters is an agreed connection between a detectable pattern and its meaning.

The distinction between a signal and its interpretation is fundamental. A light does not contain the word “yes.” People can agree that one flash means yes. With a richer set of patterns, they can represent letters and longer messages. The physical device supplies distinctions; the code assigns meanings to them.

Binary systems make this idea especially useful. A **bit** has two possible values, conventionally written 0 and 1. Those values can correspond to two physical states. Several bits together can distinguish many possibilities. Three bits, for example, have eight possible patterns, from 000 through 111. This is a simple counting example, not a measurement from the book.

The opening subjects and their progression into binary representation appear in the [publisher's contents](https://www.informit.com/store/code-the-hidden-language-of-computer-hardware-and-software-9780137909100). The important shift is from thinking about the material that carries a message to thinking about the distinctions it can preserve.

## Numbers and Text Need Rules of Interpretation

Binary arithmetic uses place value just as decimal arithmetic does. In decimal notation, successive places represent ones, tens, hundreds, and so on. In binary, they represent ones, twos, fours, eights, and so on. The binary number 101 therefore represents five: one four, no twos, and one one.

A **byte** groups eight bits. **Hexadecimal** is a compact way to write binary patterns: one hexadecimal digit corresponds to four bits. This makes long patterns easier for people to inspect without changing their underlying values.

Text introduces another layer of agreement. A stored number can identify a character through an encoding scheme. The number and the visible character are different things. Software must use the right rules to connect them.

Petzold's [account of the edition changes](https://www.charlespetzold.com/blog/2022/09/The-Changes-for-the-2nd-Edition-of-Code.html) explains why the revision introduces bytes earlier and expands its treatment of Unicode and UTF-8. The practical lesson is that a correct sequence of stored bytes can still produce the wrong display when software interprets it incorrectly. Knowing what bits are does not remove the need to know what they mean.

## Switches Can Implement Logic

A switch can allow or interrupt current. Two switches arranged in series require both to close before current can pass. This expresses **AND**. Parallel paths allow current to pass when either path closes. This expresses **OR**.

A relay adds a crucial capability: an electrical signal can control a switch. Outputs can then become inputs to other circuits. Computation no longer depends on a person moving each switch by hand.

A **logic gate** packages a small rule for combining inputs. An AND gate outputs 1 only when both inputs are 1. An OR gate outputs 1 when at least one input is 1. Inversion changes 1 to 0 and 0 to 1. Petzold demonstrates these operations through [relay-based gates](https://www.codehiddenlanguage.com/Chapter08/).

The significance is physical. Logic is no longer only a way to describe a statement. It becomes a repeatable action in a machine. The circuit does not understand the purpose of that action. Its wiring determines the result for each input pattern.

## Arithmetic Emerges from Small Rules

Binary addition exposes the connection between logic and calculation. Adding 1 and 1 produces binary 10. The result has a 0 in the current position and a carry of 1 into the next position.

An **exclusive OR**, or XOR, produces 1 when its two inputs differ. An AND gate produces 1 when both are 1. Together these rules can produce the sum bit and carry bit for adding two single bits. This arrangement is called a half adder.

A full adder also accepts a carry from the previous position. Several full adders can then work together on a larger number. In the [companion's adding circuits](https://www.codehiddenlanguage.com/Chapter14/), Petzold makes this construction visible, including the time taken for carries to move through successive positions.

This reveals a useful limit of abstraction. On paper, addition can look instantaneous. In hardware, signals take time to move and settle. A mathematically correct arrangement still has physical timing constraints. The animated circuits deliberately slow this movement so readers can follow it.

## Feedback Makes Memory Possible

An adder responds to its present inputs. A useful computer must also keep information after an input changes. Petzold introduces feedback: a circuit's output can return as an input and help preserve a stable state.

A **flip-flop** is a circuit that can hold a bit. In Petzold's first example, a brief input turns a light on, and the light stays on after that input ends. Another input resets it. Later circuits control when new data may replace the stored value. The [feedback demonstrations](https://www.codehiddenlanguage.com/Chapter17/) show the difference between following a current input and retaining a past one.

Multiple storage cells can hold a byte. A larger collection needs a way to select a particular location. That selection is its **address**. An address identifies where a value is stored; the value is the content at that location. Petzold's [memory constructions](https://www.codehiddenlanguage.com/Chapter19/) separate these roles by letting readers select an address and then write or read its contents.

My practical interpretation is that this distinction explains many otherwise confusing descriptions of computers. “Where is it?” and “What is it?” are separate questions, even when both answers are represented by bits.

## Control Turns Components into a Processor

Arithmetic and memory still need coordination. Registers hold working values. A bus provides a shared path for transferring values. An arithmetic logic unit performs selected arithmetic and logical operations. Control signals determine which parts send, receive, calculate, or retain information at each stage.

The **program counter** keeps track of an instruction's location. The processor fetches an instruction from memory. Decoding that instruction produces control signals. Those signals cause the required transfers and operations, after which execution continues.

Petzold's [CPU demonstration](https://www.codehiddenlanguage.com/Chapter23/) constructs a processor that implements a subset of the Intel 8080's instructions. Its instruction decoder coordinates the other components. This is the decisive bridge between knowing what individual circuits do and understanding how a stored program runs.

Conditional jumps extend that bridge. Execution can continue from a different location when a condition holds. Repetition and decisions therefore emerge from controlled changes to instruction order. The author's [revision notes](https://www.charlespetzold.com/blog/2022/09/The-Changes-for-the-2nd-Edition-of-Code.html) identify this deeper CPU construction as a central addition to the second edition.

## Software Adds Usable Layers

Machine instructions can be represented with assembly-language names that people can read and edit. An assembler converts those names and operands into machine-code bytes. Higher-level languages allow people to express work with fewer direct references to processor details.

Petzold's [assembly-language environment](https://www.codehiddenlanguage.com/Chapter27a/) places source text, assembled bytes, memory, and processor state together. Stepping through a program makes their relationship observable. A line of source text and the corresponding stored instruction are two representations connected by a translation process.

The book also extends outward to peripherals, operating systems, and connected computing. These subjects show why a processor alone is insufficient for the experience of using a computer. Input, output, and supporting software complete that experience. Their place in the book is confirmed by the [second-edition contents](https://www.informit.com/store/code-the-hidden-language-of-computer-hardware-and-software-9780137909100).

## What the Book Gives You—and What Requires Further Study

The book's main practical benefit is a coherent mental model. My suggested way to use it is to follow one small operation across several layers: select input bits, calculate a sum, store the result, and inspect the instructions that coordinate the work. Predict the next state before advancing an interactive example. A wrong prediction identifies a specific gap in understanding.

There are limits. Relay circuits and a deliberately simple processor clarify principles, but they do not describe every feature of a present-day machine. The author explicitly presents older technology as an explanatory choice. Readers who need detailed knowledge of modern processor performance, chip design, or operating-system implementation will need further study.

The learning curve also rises. Understanding one gate is easier than tracking many gates over time. A summary cannot replace tracing the actual circuits. Petzold's achievement is to make that effort possible: the machine's behavior can be explained through connected physical operations, each small enough to examine.

## Sources

- [Microsoft Press / InformIT: author credit, edition, overview, and contents](https://www.informit.com/store/code-the-hidden-language-of-computer-hardware-and-software-9780137909100).
- [Authorized sample: second-edition preface and selected chapters](https://ptgmedia.pearsoncmg.com/images/9780137909100/samplepages/9780137909100_Sample.pdf).
- [Charles Petzold: changes for the second edition](https://www.charlespetzold.com/blog/2022/09/The-Changes-for-the-2nd-Edition-of-Code.html).
- [Author's companion site: interactive circuits and programming environments](https://www.codehiddenlanguage.com/). Specific demonstrations are linked in the relevant sections above.
