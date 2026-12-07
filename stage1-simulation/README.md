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
connected to.  To play DOOM, we'll need RAM, permanent storage, a keyboard, a
video output, and audio output.

For RAM we'll use some amount of, well, RAM. Let's say, 64 MiB. For the
simulator, we'll say it's accessible "instantly".  For permanent storage, we'll
just make another 256 MiB of RAM non-volatile.  Let's say it's
"battery-backed".  We'll get to why this is absurd later.

That takes care of storage; that leaves I/O.  For input, for DOOM and Linux, a
keyboard is appropriate.  The only plausible protocol it could speak that is
still made is PS/2.  There are two plausible approaches: a native PS/2
controller, or Linux's ps2-gpio driver.  Since a GPIO device is about as
complex as a receive-only PS/2 controller, the former is a bit silly for us, so
we'll include the latter.  We'll need a custom Linux driver for this, but
that's a small amount of work.

For output, we'll have video and audio.  For video we'll have a framebuffer.
For audio, we'll have a 16-bit MMIO register that sets the voltage at a line
level audio output.

For video, we desire to be able to run a Linux GUI (probably X11) and DOOM.
Traditional X11 environments generally assume at least 640x480, which is more
demanding than DOOM's 320x200, so we'll go with 640x480.  We could restrict
color depth, but there doesn't seem to be a principled reason to do so at this
stage, so we'll support 24-bit color, encoded in the most common format,
XRGB8888. (This aligns each pixel to 32 bits using one byte of padding.)  This
requires a framebuffer of roughly 1.2 MiB.

DOOM supports tear-free rendering, and we should too.  Accordingly, we will
need to support two framebuffers, and we must be able to swap between them
during VBLANK, when nothing is being drawn.  This can be accomplished using
only a framebuffer base register and a VBLANK interrupt.

## Memory Map

## PS/2 MMIO

## Audio MMIO

## Video MMIO
