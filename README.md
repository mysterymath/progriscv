# Progressive RISC-V Computer

Let's build a computer from scratch!  A real, honest computer that can run
Linux, play DOOM, play DOOM on Linux, and so on.  By building it from scratch,
we'll come away with an object that we fully understand as we use it to do fun,
interesting things.  We'll also gain real intuition for how larger, more
complex computers work.

## Scope

This is a *gargantuan* project, and most "build a computer" projects compromise
to limit the scope.  They might only run in simulation on a computer.  They
might stop at a computer that is intrinsically much less capable (not just
slower) than a modern computer.  They might build the entire thing in a field
programmable gate array (FPGA), while leaving out the details of how such a
chip actually *works*.

I aim to instead attack the full scope as directly as possible.  To mangle Carl
Sagan, to build a computer from scratch, you must first create the universe.  We
have to declare a stopping point.  To me, the ideal stopping point for a "from
scratch" hardware project is "physics."  Building an electronic component like a
transistor is a very different job than building an electronic circuit out of
such components.  Thus, I'd like us to come away with an understanding of every
circuit in our computer, but we don't need to understand the physics, only how
it affects the circuits.  We'll unpack this sentiment in more detail once we
actually start building things.

Similarly, we don't need to understand the software.  I'm intending for this to
be a hardware project, and understanding a modern software stack is, uh, a
project in its own right.  So, we'll take software as largely black-box,
including things like simulators and emulators.  Most software will be
AI-written.  Yes, THIS PROJECT WILL USE AI.  However, I'll make a few promises.
All of the documentation's prose I'll write myself.  (I'll only use AI for
tables and such.)  I will thoroughly review everything done by an AI, and I'll
attempt to make it as readable as possible.

## Simplicity and Progressiveness

I'd like our computer to be as simple as possible.  When I first started
learning computer architecture, my reaction was "EGAD!  Why are computers *so
complicated*!"  I've even heard some folks say there is a *conspiracy* to make
computers suck, but I doubt it.  To prove them wrong, a goal of this project is
to give a real intuition for *why* computers are complicated.  We'll start with
a simple computer, and we'll only make it more complicated when we need to.
Thus, all the complexity that ends up in our computer will be justified by
understandable reasons.

So, we'll start simple, but... there's still an *absolutely enormous* distance
to cover between a simple computer and a capable one.  As we walk this long
road, we will need to do so *progressively*.  If we have to rip up our design
each time we make a change to it, we'll never finish.  So, from the very
beginning, we'll need to ensure modularity, extensibility, and replaceability
to minimize churn.  This is another source of complexity in a computer, but we
will benefit from that complexity each time we are able to reuse a board in a
different design.

## Table of Contents

### [Chapter 1: What is a Computer?](chapter-1.md)

If we're going to build a computer, we should be clear on what exactly that
means.  We'll start by modeling what it is to be a computer, as simply as
possible.  This may sound simple, but it isn't!  And the work done here will
form the basis for building the simplest possible computer, without any bells
and whistles.

---

This work is marked CC0 1.0.  To view a copy of this mark, visit
https://creativecommons.org/publicdomain/zero/1.0/
