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
one, we'll need to answer this question! Believe it or not, it has a good
answer! Alonzo Church and Alan Turing did foundational work on it back in the
1930s, and modern computing owes an enormous debt to their work.

They largely were talking about computers though, not in the modern sense.
They were thinking instead about "computation," in general. Computation is
following a set of mathematical rules to transform some input into some output.
What sets it apart from regular mathematics is that it doesn't require
"inspiration"; everything one needs to do to obtain the output from the input
is spelled out in the rules, the "algorithm."  Church and Turing were looking
for ways to mathematically model computation itself, and they did find simple
ways to do so!

As it turns out, computation is broad enough to encompass playing video games,
getting on the Internet, and viewing cat pictures.  The thing that separates a
box that can do these things from a box that can't is whether or not it's
equivalent to one of of these models of computation that Church and Turing
studied!

The model of computation we'll discuss here is the "Turing machine."

## Turing Machine
