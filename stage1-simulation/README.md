# Stage 1: Simulation

The first thing to do would be to scope out what should be built.  That is,
what functionality is desired?  This should be done in simulation, since
software is far more mutable than hardware.  Accordingly, we will build a full
behavioral simulator for the platform.  This will need some prescience about
the hardware, since e.g. MMIO and interrupt behavior is observable from
software, but decisions made here can be revised as needed.

We will start with the official RISC-V simulator, Spike.  This simulator is
relatively efficient, simple, extensible, and well tested. We will configure it
to be suitable to run MMU Linux.  That is, RV32IMA (integer, multiply/divide,
and atomics) with Zicsr (control and status registers) and Zifencei
(instruction fence instructions). It will also support the Sv32 MMU page
layout, and it will support Machine, Supervisor and User modes.  We'll also use
OpenSBI to implement the supervisor binary interface.  We'll configure Linux
with Buildroot to a minimal system image.

That just covers the CPU; we'll also need to figure out what the CPU is
connected to.  To play Doom, we'll need RAM, permanent storage, a keyboard, a
video output, and audio output.

For RAM we'll use some amount of well, RAM. Let's say, 64 GiB. For the
simulator, we'll say it's accessible "instantly".  For permanent storage, we'll
just make another 256 MiB of RAM non-volatile.  Let's say it's
"battery-backed".  We'll get to why this is absurd later.

That takes care of storage; that leaves I/O.  For input,  for Doom and Linux, a
keyboard is appropriate.  The only plausible protocol it could speak that is
still made is PS/2.  

For output, we'll have video and audio.  For video we'll have a framebuffer.
For audio, we'll have a 16-bit MMIO register that sets the voltage at a line
level audio output.

TODO: How exactly does the PS/2 interface work?
TODO: How exactly does the framebuffer work?
