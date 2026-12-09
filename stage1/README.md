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
there a mechanical procedure a human could follow to arrive at a correct answer
for any mathematical question?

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
halting problem.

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
would.  We say then that a "universal" model is "simulating" the behavior of
another.  This is analogous not only to the way that an emulator simulates
hardware, but also the way that hardware runs software.

There's something else *very* interesting about the models that Church and
Turing came up with.  The Turing machine and Church's lambda calculus can
actually simulate each other!  Models that can simulate Turing machines and that
Turing machines can simulate we call Turing-equivalent.

Hundreds more models have been created for mathematical systems of steps that a
person could carry out to answer mathematical questions, but none have ever
been found that cannot be simulated by a Turing machine.  We've found weaker
models that cannot simulate Turing machines themselves, but Turing machines can
still simulate them.  We've built more powerful models that Turing machines
can't simulate, but these have no plausible way for a person to execute the
steps!  So, we now have an unproven thesis, the Church-Turing thesis: that
Turing-equivalent models form the essence of what mathematical questions are
"decidable," or "computable," and what it means for a machine or person to
decide them.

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

TODO: Animation
TODO: Animation of a turing machine computing something crazy

## Input/Output

"Wait a minute!" you might say.  "What is all this math nonsense, I was
promised cat pictures."  And that's a fair point!  I've baited and switched
you; I promised a way to tell whether a machine was capable of showing you cat
pictures, and instead I showed you a way to tell whether a machine was capable
of answering math questions.  Sorry.  I'll redeem myself!

