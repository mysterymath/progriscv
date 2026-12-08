# Stage 1: What is a Computer?

A computer is a box under your desk that lets you play video games and get on
the Internet and look at cat pictures and maybe do some work or something.
Like, duh.

That is a simple description, but it's not precise enough to actually help us
build one.  What is a video game?  What is the Internet?  What actually *is* a
cat picture?  What does it mean to play a video game, to get on the Internet,
to view a cat picture?

Some objects in the universe can do these things, and others cannot.  What is
the difference between those two kinds of objects, intrinsically?  To build
one, we'll need to answer this question!  Believe it or not, it has a good
answer!  But it'll take us a little while to get there.

## Computation

In the 1930s, Alonzo Church and Alan Turing were trying to solve the
"Entscheidungsproblem," or "Decision Problem."  The question is simple: is
there a mechanical procedure a human could follow to arrive at a correct yes/no
answer for any mathematical question?

Church and Turing answered this question by building powerful mathematical
models of "simple mechanical procedures" a human could follow.  These models
could encode a lot of mathematical questions, and they could provide plausible
means to answer those questions in simple cases.  2 + 2 = 4?  Well, look up the
left-hand side in an addition table, compare the result to the right-hand
side... okay, yes!

In fact, these models were powerful enough to encode questions about
*themselves*.  From this, a neat little argument shows that there is an unusual
question they can ask about themselves.  For this question, they must
necessarily either produce a wrong answer, or they must fail to ever produce an
answer.  Amazingly, the argument doesn't depend on the details of the system,
only that it can describe itself.  And anything powerful enough to describe all
mathematical questions must be able to describe itself, and so the decision
problem is unsolvable!

Now, there's something interesting about the models that Church and Turing came
up with.  The Turing machine and Church's lambda calculus ended up being
equivalent to each other!  You can encode questions about a Turing machine in
lambda calculus, and you can encode questions about a lambda calculus
expression in a Turing machine.  Then, you can ask a most wondrous question,
"Would the *other* model answer yes or no for this question?"  Now, as
mentioned previously, neither model can universally answer that question; it is
undecidable.  But you *can* set it up so that when a model answers, it is
always the correct answer, and that it answers exactly the same set of
questions that the other model does.  We call this "simulation": one machine is
simulating the other.  Models that can simulate Turing machines and that Turing
machines can simulate we call Turing-equivalent.

You can also simulate a Turing machine in itself.  That means you can write a
single "universal" Turing machine that can act as any other.  The behavior of
the model can be its *input*: "software" to the universal Turing machine's
"hardware."  It's not just Turing machines that can do this either; any
Turing-equivalent model can.

Here's something very interesting.  Hundreds more models have been created for
mathematical systems of steps that a person could carry out to answer
mathematical questions, but none have ever been found that cannot be simulated
by a Turing machine.  We've found weaker models that cannot simulate Turing
machines themselves, but Turing machines can still simulate them.  We've built
more powerful models that Turing machines can't simulate, but these have no
plausible way for a person to execute the steps!  So, we now have an unproven
thesis, the Church-Turing thesis: that Turing-equivalent models form the
essence of what mathematical questions are "decidable," or "computable," and
what it means for a machine or person to decide them.

TODO: Pictures of Church, Turing
TODO: Symbology for turing machine, lambda calculus

## Turing Machine

Let's zoom in on the Turing machine, the more "mechanical" of the two classic
models of computation.  A Turing machine can be thought of as a little robot
floating above an infinitely long tape of cells.

Each cell of the tape has one of a finite set of symbols written on it; and
unless otherwise mentioned, each cell is set to a special blank symbol.  The
robot starts at a portion of the tape pre-filled with symbols that represent
the mathematical question being asked.

The robot, meanwhile, starts in some internal state.  Using its current state
and the symbol on the tape at its current position, the robot looks up what to
do next in a finite internal table.

If the table has no entry for the current state and tape symbol combination,
then the machine halts.  The current cell contains the answer to the question:
the blank symbol means no, all other symbols mean yes.

Otherwise, the table entry contains a symbol, a state, and one of "left" or
"right."  The robot writes the symbol to the current cell, sets itself to the
new state, and moves itself one cell left or right.

That's it, that's the whole thing!  Say we could build a universal Turing
machine in hardware, and pass it, uh, infinitely long tapes, describing all
sorts of interesting mathematical questions and all sorts of machines to solve
them.  Well, then, we'd have a machine we could use to get answers to those
questions: a computer!  (This is a lie.)

TODO: Animation
TODO: Animation of a turing machine computing something crazy

## Input/Output

"Wait a minute!" you might say.  "What is all this math nonsense, I was
promised cat pictures."  And that's a fair point!  I've baited and switched
you; I promised a way to tell whether a machine was capable of showing you cat
pictures, and instead I showed you a way to tell whether a machine was capable
of answering math questions.  Sorry.  I'll redeem myself!

