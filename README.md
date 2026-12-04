# Progressive Discrete RISC-V

This project aims to build a modern RISC-V computer, capable of running e.g.
Doom on Linux with an MMU.  The project is unusual in three respects.

## Transparency

The computer aims to be as transparent as possible, with nothing ever hidden
or up its sleeve.  Accordingly, every aspect of the system will be well
documented, and no logical design will be hidden inside of a black box component.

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

Accordingly, we seek to keep in mind this essential characteristic of
computation.  We will aim to sprint directly to our goal: to at all points
after the initial stages have a machine that can play Doom on Linux.  The
catch is that "play" needs *massive* quotes; while a suitably-equipped Turing
machine is provably capable of playing Doom, it's far too slow to actually do
so interactively.  One could, for example, compute a video file that would
contain a demo session, but it would take many many years.

As the implementation grows more complex, it will become apparent how the
complexity allows the system to grow faster and faster.  This will allow more
and more applications to become *practically fast*.  Fret not, even the very
first implementation will have some interesting applications, although none as
stellar as Doom.  We shall, however, hit all the usual benchmarks along the
way.  Pong, Tetris, Bad Apple.
