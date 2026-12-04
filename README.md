# Progressive Discrete RISC-V

This project aims to build a modern RISC-V computer, capable of running e.g.
Doom on Linux with an MMU.  The project is unusual in three respects:
transparency, progressiveness, and completeness.

## Transparency

The computer aims to be as transparent as possible, with nothing ever hidden or
up its sleeve.  Accordingly, every aspect of the system will be well
documented, and no logical design will be hidden inside of a black box
component.

### Discrete components

The project must bottom out somewhere; to create a computer from scratch, one
must first create the universe.  An ideal point would be "discrete components":
ones where their innards are not themselves circuits of smaller components.
This isn't actually an obvious distinction; for example, the common 2N7000
discrete MOSFET is actually made up of thousands of tiny cells, all wired in
parallel.  However, the circuit connecting these cells isn't "electronically
interesting", as it merely connects all of the gates, drains, and sources in
parallel.  Accordingly, we will consider a component discrete when its internal
structure is not a non-trivial circuit of smaller components.

### IC Modeling

Unfortunately, the project's capability and speed goals make using only
discrete components utterly impractical.  For example, a single bit of memory
requires there to be an individual object somewhere in the world that
corresponds to it.  Our project may require around 64 MiB of RAM, which would be
over 512 million such objects.  Not a plausible thing to place in a PCB order,
and it wouldn't be fast enough.

Accordingly, we must find a principled way to make use of integrated circuits.
To do so, before we allow the use of an IC in the project, we will build an
accurate, but possibly slower, model of the IC using components currently
allowed in the project.

Then, the question becomes, what is a sufficiently accurate model? Generally, a
model is accurate when, if it were built as an IC using the corresponding IC
subcomponents, it would have a broadly similar datasheet to the original part.
This definition is loose, and a lot of aspects of it need unpacking.

Sometimes, the discrete counterpart to an IC subcomponent is only available in
a very physically different form.  For example, discrete MOSFETs are actually
arrays of individual MOSFET cells with their gates, sources, and drains tied
together in parallel.  We will explicitly allow such components, so long as the
electrical behavior is broadly similar, i.e., it really does behave as the same
kind of component, for the most part.

In some cases, physical structure differences may be important.  For example, a
MOSFET is actually a 4-terminal device, while cheap discrete MOSFETs are only
sold as 3-terminal devices.  The former matters when used as pass transistors.
Thankfully, the CD4007 is still sold.  This IC contains a connected array of
MOSFETs, and at least one is usable as a four-terminal device.  Accordingly, we
will sometimes use a separable part of an IC to stand in for a missing discrete
component.

In cases where a discrete version of a component is unavailable in *any*
separable form, as is the case for the FLOTOX gates used in EEPROMs, we will
attempt to create a simulant in terms of other discrete components.  The goal
of this simulant will be to create a circuit network that stands in as closely
as possible for the electrical characteristics of the missing component; this
should still allow us to explore the operation of the broader circuit, while
the missing component remains some opaque physical device.
 
## Progressiveness

This project aims to *progressively* build an implementation.  The
implementation should start as simply as possible, and it should gain
complexity in a way that feels natural.  In particular, the need for complexity
will be justified along the way by the problems that the simpler system
creates.  In this way, we will chart a course through computer design that will
echo that traced by computing architects through history.

To this end, much attention will be paid to modularity and interconnectivity,
as with a real system.  Hardware is difficult and expensive to design,
construct, and test, and accordingly, we will endeavor to throw away as little
as possible.  As it turns out, much of common computer architecture hinges on
this requirement, and this will become directly apparent as the project
progresses.

## Completeness

An unusual aspect of computing is that it is *complete*, in the meaning of
*Turing-complete*. A Turing machine is an insanely simple abstraction, and yet
is capable of expressing any possible computation.

The above statement requires some qualification.  A Turing machine operates
over an infinitely long tape, which is impossible to build in practice.
Physical machines are very likely only finite state machines, which are less
powerful.  (A finite state machine has a finite number of states it can be in,
and the rules by which it transitions from state to state and generates output
only depend on the input and the current state. A box drawn around part of the
universe typically has that property.)

Accordingly when we say a machine is Turing-complete, we tend to mean it in the
sense that instead of being equivalent to a machine with an infinitely long
tape, it is equivalent to a machine with an arbitrarily long tape.  That is,
it's straightforward to extend the machine to encompass a problem of any size.

While the above discussion might sound academic, it has direct bearing on what
complexity buys you in the design of a computer.  A Turing machine with a
finite tape is an extraordinarily simple machine that is Turing-complete in the
sense above.  However, for a huge variety of applications, it still may be
*impractical*.

I've oft heard complaints about how *complicated* computers are, and it's true!
Computer and software architecture is enormously complex! But, there are
*reasons* for that, and they aren't obvious. One of the goals of this project
is to make those reasons directly apparent!

Accordingly, we will start with a system that is Turing-complete, and actually
show that it is capable, in theory, of running Doom on Linux, our end goal.
However, such a system, if actually built, would fail that goal in two
respects. It would be too *expensive* to build, and it would be too *slow*.
These are usually the two ways in which simple hardware designs fail.
Complexity can serve to make a design *cheaper* and *faster*.

We will tolerate slowness, as that does nothing to prevent us from
demonstrating applications that require little computing power.  We cannot
tolerate expensiveness, since it would make the machine impractical to build
for a hobbyist.  Accordingly, we will for our simplest designs constrain the
machine to only what can be affordably built.

The small fragment of the full machine that we can build is Turing-complete.
Even so, the constraints of speed and cost will prevent it from doing
everything that we want it to do.  As the full machine becomes more complex,
although its fundamental nature will not change, it will become cheaper and
faster.  Being cheaper will allow us to physically build more of it.  Building
more of it and it becoming faster will allow it to run progressively more
impressive applications.  We intend to hit all the usual benchmarks along the
way: Pong, Tetris, Bad Apple, etc.

## Milestones

### [Stage 1: Simulation](stage1-simulation/README.md)

The first thing to do would be to scope out what should be built.  That is,
what functionality is desired?  This should be done in simulation, since
software is far more mutable than hardware.  Accordingly, we will build a full
behavioral simulator for the platform.  This will need some prescience about
the hardware, since e.g. MMIO and interrupt behavior is observable from
software, but decisions made here can be revised as needed.
