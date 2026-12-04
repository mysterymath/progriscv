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
connected to.  To play Doom, we'll need permanent storage, a keyboard, a video
output, and audio output.

TODO: Peripherals
