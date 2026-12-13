# Chapter 1: What is a Computer?

A computer is a box under your desk that lets you play video games and get on
the internet and look at cat pictures and maybe do some work or something.
Like, duh.

That is a simple description, but it's not precise enough to actually help us
build one.  What is a video game?  What is the internet?  What actually *is* a
cat picture?  What does it mean to play a video game, to get on the internet,
to view a cat picture?

Some objects in the universe can do these things, and others cannot.  What is
the difference between those two kinds of objects, intrinsically?  To build
one, we'll need to answer this question!  Believe it or not, it has a good
answer!  But it'll take us a little while to get there.

## Computation

In the 1930s, [Alonzo Church] and [Alan Turing] were trying to solve the
"[Entscheidungsproblem]," or "Decision Problem."  The question is simple: is
there a mechanical procedure a human could follow to arrive at a correct answer
for any mathematical question?

![Alonzo Church](chapter-1-images/alonzo-church.jpg)
![Alan Turing](chapter-1-images/alan-turing.jpg)

*Alonzo Church ([photo][church photo] from Princeton University, used under
fair use) and Alan Turing in 1951 ([photo][turing photo] by Elliott & Fry,
public domain).*

Church and Turing answered this question by building powerful mathematical
models of "simple mechanical procedures" a human could follow.  These models
could encode a lot of mathematical questions, and they could provide plausible
means to answer those questions in simple cases.  2 + 2 =?  Well, look up the
left-hand side in an addition table, and produce the result as output... 4!

In fact, these models were powerful enough to encode questions about
*themselves*.  This lets you ask some very unusual questions.  For example,
"Given this question and this model, does the model produce an answer?"  These
are the kinds of questions that mathematicians think of, you see.  Imagine you
had a model that could answer this question.  Then you could derive a horrible
model that does this: "Ask whether the given model produces an answer, and
produce an answer if and only if the model doesn't."  Mathematicians are tricky
people, you see.

Next, we can, of course, ask the horrible model about itself.  Tricky tricky
people.  The horrible model would then ask whether the horrible model produces
an answer, and then it would produce an answer... whenever it doesn't.  This is
a contradiction, which means that one of our assumptions is wrong.  We only
assumed that it's possible to build a model that can answer the question,
"Given this question and this model, does the model produce an answer?"  So,
it's actually not always possible to answer that question, which is called the
[halting problem].

This argument requires very little from the model to succeed: it just needs to
be able to ask and possibly answer questions about itself, and to flip whether
or not it's willing to answer.  Anything powerful enough to describe all
mathematical questions must be at least this capable, so the decision problem
is unsolvable!

Now, there are some other fascinating consequences of the fact that these
models can ask questions about themselves.  You can ask the question "Given
this model and this question, what would the model answer?"  It turns out that
you actually *can* build a model that answers this question correctly, so long
as you don't mind it failing to answer whenever the model it's asking about
would.  We say then that a "[universal]" model is "simulating" the behavior of
another.  This is analogous not only to the way that an emulator simulates
hardware, but also the way that hardware runs software.

There's something else *very* interesting about the models that Church and
Turing came up with.  The [Turing machine] and Church's [lambda calculus] can
actually simulate each other!  Models that can simulate Turing machines and
that Turing machines can simulate we call [Turing-equivalent].

Hundreds more models have been created for mathematical systems of steps that a
person could carry out to answer mathematical questions, but none have ever
been found that cannot be simulated by a Turing machine.  We've found weaker
models that cannot simulate Turing machines themselves, but Turing machines can
still simulate them.  We've built [more powerful models] that Turing machines
can't simulate, but these have no plausible way for a person to execute the
steps!  So, we now have an unproven thesis, the [Church-Turing thesis]: that
Turing-equivalent models form the essence of what mathematical questions are
"[decidable]," or "[computable]," and what it means for a machine or person to
decide them.

## Turing Machine

Let's zoom in on the Turing machine, the more "mechanical" of the two classic
models of computation.  A Turing machine can be thought of as a little robot
floating above an infinitely long tape of cells.

![A physical model of a Turing machine](chapter-1-images/turing-machine-model.jpg)

*A Turing machine model built by Mike Davey.  [Photo][turing machine photo] by
Rocky Acosta, [CC BY 3.0]; scaled down.*

Each cell of the tape has one of a finite set of symbols written on it; and
unless otherwise mentioned, each cell is set to a special blank symbol.  The
robot starts at a portion of the tape pre-filled with symbols that represent
the mathematical question being asked.

The robot, meanwhile, starts in some internal state.  Using its current state
and the symbol on the tape at its current position, the robot looks up what to
do next in a finite internal table.

If the table has no entry for the current state and tape symbol combination,
then the machine halts.  The region from the current cell right to the next
blank (which may be the current cell) contains the answer to the question.

Otherwise, the table entry contains a symbol, a state, and one of "left" or
"right."  The robot writes the symbol to the current cell, sets itself to the
new state, and moves itself one cell left or right.

That's it, that's the whole thing!  Say we could build a universal Turing
machine in hardware, and pass it, uh, infinitely long tapes, describing all
sorts of interesting mathematical questions and all sorts of machines to answer
them.  Well, then, we'd have a machine we could use to get answers to those
questions: a computer!  (This is a lie.)

You can try out Anthony Morphett's [Turing machine simulator] to see one solve
real problems.  In particular, you might want to check out the demonstration of
a Universal Turing Machine simulating a Turing machine; it's quite neat and
illuminating!

## Input/Output

"Wait a minute!" you might say.  "What is all this math nonsense, I was
promised cat pictures."  And that's a fair point!  I've baited and switched
you; I promised a way to tell whether a machine was capable of showing you cat
pictures, and instead I showed you a way to tell whether a machine was capable
of answering math questions.  Sorry.  I'll redeem myself!

Let's not start from scratch; we can instead try to turn looking at cat
pictures into some kind of computable question.  If we can do that, then we can
use a Turing machine to do it!

Let's think about what needs to happen to look at a cat picture.  First, the
computer needs to hear from the keyboard, mouse, or touchscreen that we want to
look at a cat picture.  Then, it needs to tell the internet to get it for us.
It hears from the internet all the details about the cat picture, and then it
tells the screen how and what to show.  Bingo bango, cat picture.

So, a computer needs to hear things from the world.  We call this "input."  A
Turing machine also has input: the symbols that are on the tape when it starts.
A computer also needs to say things to the world.  We call this "output."  A
Turing machine also has output: the symbols on the tape right of where it
halts.

So, maybe we can just equate the two?  Let's say that we set up all of the
inputs to our cat picture story on a Turing machine tape.  That would be the
information from the keyboard, mouse, and touchscreen that says we want to look
at a cat picture, followed by the response from the internet containing the
details of the cat picture.  Then, we'd have the Turing machine compute the
outputs.  That would be the request to the internet for the cat picture and the
instructions to the screen for how to show it.

How to produce such an output from such an input actually is a valid computable
question, so a Turing machine can answer it!  But there's a serious problem
with this story.  Did you catch it?

## Interactivity

The problem is *time*.  We can't possibly physically prepare the inputs for
such a machine!  The response from the internet *depends* on the first output:
the request to send out to it!  And that request depends on the input from the
user.  We can't possibly have the details of a cat picture that we don't know
we need to ask for yet!  Outputs can be *caused by* inputs, and inputs can be
*caused by* outputs.  So, we need a notion of time in order for the system to
be *[interactive]*.

Let's step back.  Earlier, in English, we described the *behavior* that our cat
picture machine should have.  We can produce a mathematical model of this
behavior, and we can thus answer questions about the model using a Turing
machine.

How would such a model work?  Well, inputs can cause different outputs to
happen.  If we ask for a cute puppy picture, we won't get a cat picture
(probably).  We'll certainly ask the internet for a cute puppy picture, not a
cat picture.  So, what to output can depend on previous inputs.  Precluding
time travel, what to output cannot depend on future inputs.

So, we could ask a Turing machine this question: "Given this model of behavior,
and the full set of inputs received up until now, what is the next output the
behavior specifies?"  And that is indeed a question that a Turing machine can
answer!  So, we can just run that over and over again as each new input arrives
to produce each output in turn, and hot dog we've got our cat picture!

## Persistence

The above model works, but it has some downsides.  First, it's a bit wasteful.
We are taking the whole input history as input to each step, and that will grow
without bound.  Ideally, we would only carry around information that is needed
about previous inputs into the next iteration.  Hm, but how to determine what
the model needs to remember?  If only we had some kind of machine that could
answer mathematical questions like that...

I know!  Let's say that instead of getting a history of previous inputs, each
Turing machine run takes as input the current behavioral input and a "memory."
The memory will start out empty.  Then, the Turing machine will produce as
output the next output and the memory for the next step!  This completely
subsumes our earlier model, since the Turing machine could decide to pass the
full input history along.  But it doesn't have to anymore; it can store an
encoding of exactly the information it needs about the past, which could be a
lot smaller.

There's one remaining downside: our running the Turing machine over and over
again is... outside the model.  And very informal, particularly regarding what
input and output are.  This model is actually a variant of Goldin's persistent
Turing machine, so we could formalize it that way.  However, that would move us
further away from something simple to physically make.  I'll use an approach
called "[memory-mapped I/O]" (MMIO) instead.

Let's modify our Turing machine so that it never actually halts: its table
always says what happens next.  Some cells stand in for input devices, and some
cells stand in for output devices.  Reading input cells returns the current
status of the device at that moment in time; writing to them does nothing.
Writing to output cells causes that output to occur; reading from them produces
blank.  We'll also extend the table to allow it *not* to write to a cell to
avoid accidentally producing output.  Input cells may change on their own or
because of values being written to output cells.  We'll call this an "MMIO
Turing machine."

The MMIO Turing machine's tape acts as the memory in the model where we're
running it in a loop.  The machine can save off information it reads from input
cells, and it can process that information to determine what the behavioral
model it's simulating should output.  And thus, it can act like our model where
we run a Turing machine over and over.

Simulate... where have I heard that word before?  Ah yes!  An MMIO Turing
machine is itself a mathematical model!  In particular, it can simulate any
Turing machine or itself.  Which means... we can build a universal MMIO Turing
machine in "hardware," and it can act as any MMIO Turing machine we choose!
And thus, it can exhibit any computable behavior we like!

And, finally, we now have an actual model of what a computer is.  A notion of
mathematical computation and a model of an interactive machine that can exhibit
any behavior where the next step is computable.  That's a computer!

Next time, we'll start talking about how to actually *make* one.

## Finite State Machines

We can't actually make one.  A Turing machine has an infinitely long tape, so
we can't build one in the physical world.  Worse, all of the machines that we
know how to build have a finite number of states they can be in (including
their equivalent of "tape"), and no mathematical model with a finite number of
states can be Turing-equivalent.  You can show that such machines are
equivalent instead to the less powerful but appropriately named "[finite state
machine]" (FSM).

An FSM is basically just the table part of a Turing machine: you have a finite
set of states, and a finite table tells you what state to go to based on the
current state.  One can encode the input fully into which state you start from,
and the output from which state you stop on.  It's worth noting that this more
or less reduces to a finite lookup table from inputs (one state per) to outputs
(one state per).  FSMs are more interesting once you make them interactive.
Then, you can have the table select the next state based on both the current
state and the current input, and the current output depends on the current
state.  (We will later see that this provides a powerful design technique for
real machines.)

Admittedly, this is a heck of a caveat to throw in at the last second.  One
might wonder why we spent so long talking about Turing machines if we don't
have a prayer of building one.  If we can only build an FSM, why did we only
talk about them as an afterthought?

First, think about how we started this: by talking about mathematical
computability.  We want some degree of assurance that our computer, once we
build it, is sufficiently general to exhibit the behaviors we want.  The
arguments we used for Turing machines don't work for FSMs; indeed, it's trivial
to show that they aren't even expressive enough to answer questions about
themselves.  If a Turing machine were buildable, we would absolutely prefer to
build one.

Second, we can rephrase a Turing machine as having an *arbitrarily* long tape.
And arguably this is true of a physical computer as well.  The tape for a
physical computer corresponds to its memory, and that memory can be extended up
to the max addressable by the machine.  The max addressable memory can be
extended without bound too!

Admittedly the same property is true of FSMs: one can extend them without
bound.  However, Turing machines have this notion built in: while the tape
extends infinitely, the table does not; it is fixed and finite.  This is more
similar to the nature of a physical computer: for the most part, when you add
more RAM, the CPU doesn't need to change.  It only does once you exceed the
address size, and doubling the address size doesn't change the fundamental
nature of the machine.  By contrast, extending an FSM extends both its states
and its table, which hides this distinction.

Lastly, the kinds of questions we are interested in answering are those that
can be *practically* answered, that is, answered within some bounds of cost and
time.  A question that is too expensive to answer or where the answer would
arrive too late to be useful may as well be unanswerable.  A Turing machine
with a fixed, finite tape can answer all practically answerable questions,
since tape costs money, and since it takes time for the machine to scroll
arbitrarily far down the tape!

---

This work is marked CC0 1.0.  To view a copy of this mark, visit
https://creativecommons.org/publicdomain/zero/1.0/

The images are credited where they appear and are under their own terms, not
the mark above.  The photograph of Alonzo Church is copyrighted; it is used
here under fair use (Section 107 of the U.S. Copyright Act), at low resolution
and for noncommercial educational purposes, because no free photograph of him
is known to exist.

[Alonzo Church]: https://en.wikipedia.org/wiki/Alonzo_Church
[Alan Turing]: https://en.wikipedia.org/wiki/Alan_Turing
[Entscheidungsproblem]: https://en.wikipedia.org/wiki/Entscheidungsproblem
[halting problem]: https://en.wikipedia.org/wiki/Halting_problem
[universal]: https://en.wikipedia.org/wiki/Universal_Turing_machine
[Turing machine]: https://en.wikipedia.org/wiki/Turing_machine
[lambda calculus]: https://en.wikipedia.org/wiki/Lambda_calculus
[Turing-equivalent]: https://en.wikipedia.org/wiki/Turing_completeness
[more powerful models]: https://en.wikipedia.org/wiki/Hypercomputation
[Church-Turing thesis]: https://en.wikipedia.org/wiki/Church%E2%80%93Turing_thesis
[decidable]: https://en.wikipedia.org/wiki/Decidability_%28logic%29
[computable]: https://en.wikipedia.org/wiki/Computable_function
[interactive]: https://en.wikipedia.org/wiki/Interactive_computation
[memory-mapped I/O]: https://en.wikipedia.org/wiki/Memory-mapped_I/O_and_port-mapped_I/O
[finite state machine]: https://en.wikipedia.org/wiki/Finite-state_machine
[church photo]: https://en.wikipedia.org/wiki/File:Alonzo_Church.jpg
[turing photo]: https://commons.wikimedia.org/wiki/File:Alan_turing_header.jpg
[turing machine photo]: https://commons.wikimedia.org/wiki/File:Turing_Machine_Model_Davey_2012.jpg
[CC BY 3.0]: https://creativecommons.org/licenses/by/3.0/
[Turing machine simulator]: https://morphett.info/turing/turing.html
