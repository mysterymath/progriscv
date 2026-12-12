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
with Buildroot to a minimal system image.  The CPU will also provide "MMIO"
registers as required to set up timer interrupts; these will be internal to the
CPU, but they are documented in the memory map below.

That just covers the CPU; we'll also need to figure out what the CPU is
connected to.  To play DOOM, we'll need RAM, permanent storage, networking,
a keyboard, a video output, and audio output.  These devices may communicate
with the CPU, and by far the simplest approach to do so is memory-mapped I/O
(MMIO), since it reuses the interface already needed for memory.  We will not
implement peripheral interrupts; a "sufficiently fast" CPU can just poll.

For RAM we'll use some amount of, well, RAM. For the simulator, we'll say it's
accessible "instantly".  For permanent storage, we'll just make roughly half of
the  RAM non-volatile.  Let's say it's "battery-backed".

Networking may seem like an odd inclusion, but we mean this in an extremely
general sense.  Unless one wants to type DOOM in, one needs a way for the
computer to communicate with other computers to receive stored data from them,
and to transmit data back.  This could take the form of a live networking link
(including e.g., RS232 or parallel links).  Removable storage also satisfies,
forming a "sneakernet."  After surveying the available options, we have chosen
to support SD cards.  These provide high bandwidth transfer and high capacity
with an extremely simple interface (SPI), and they are extremely common and
well-supported.

That takes care of storage; that leaves I/O.  For input, for DOOM and Linux, a
keyboard is appropriate.  The only plausible protocol it could speak that is
still made is PS/2.  There are two plausible approaches: a native PS/2
controller, or Linux's ps2-gpio driver.  Building a GPIO so it can control a
PS/2 port is a bit silly, so we'll implement a native one with its own Linux
driver.

For output, we'll have video and audio.  For video we'll have a framebuffer.
For audio, we'll have a 16-bit MMIO register that sets the voltage at a line
level audio output.

For video, we desire to be able to run a Linux GUI (probably X11) and DOOM.
Traditional X11 environments generally assume at least 640x480, which is more
demanding than DOOM's 320x200, so we'll go with 640x480.  We could restrict
color depth, but there doesn't seem to be a principled reason to do so at this
stage, so we'll support 24-bit color, encoded in the most common format,
XRGB8888. (This uses one byte per R/G/B and aligns each pixel to 32 bits using
one byte of padding.)  This requires a framebuffer of roughly 1.2 MiB.

DOOM supports tear-free rendering, and we should too.  Accordingly, we will
need to support two framebuffers, and we must be able to swap between them
during VBLANK, when nothing is being drawn.  This can be accomplished using
only a framebuffer base register and a VBLANK indicator.

TODO: Reset behavior

## Memory Map

All bounds are inclusive.

| Region | Start | End |
| --- | --- | --- |
| RAM | 0x00000000 | 0x7FFFFFFF |
| Battery-backed RAM | 0x80000000 | 0xFFFFFFDF |
| RISC-V Timer | 0xFFFFFFE0 | 0xFFFFFFEF |
| PS/2 MMIO | 0xFFFFFFF0 | 0xFFFFFFF1 |
| Audio MMIO | 0xFFFFFFF2 | 0xFFFFFFF3 |
| Video MMIO | 0xFFFFFFF4 | 0xFFFFFFF8 |

## RISC-V Timer

| Offset | Size (Bytes) | Name | R/W | Behavior |
| --- | --- | --- | --- | --- |
| 0 | 8 | `mtime` | R/W | A real-time counter.  Increment at the CPU clock frequency.  Wrap around on overflow. |
| 8 | 8 | `mtimecmp` | R/W | Timer compare register. A machine timer interrupt becomes pending when `mtime` >= (unsigned) `mtimecmp`.  The interrupt remains posted until `mtimecmp` > (unsigned) `mtime`. The interrupt is only taken if interrupts are enabled and MTIE is set in `mie`. |

## PS/2 MMIO

| Offset | Size (Bytes) | Name | R/W | Behavior |
| --- | --- | --- | --- | --- |
| 0 | 1 | `data` | R/W | A byte of data to read from/write to the PS/2 device. |
| 1 | 1 | `control` | R | Control and status for the PS/2 controller. |

### `control` Bits

| Bit Range | Name | R/W | Behavior |
| --- | --- | --- | --- |
| 0 | R | R | Indicates a byte to read is pending. Cleared by reading `data`. |

## Audio MMIO

| Offset | Size (Bytes) | Name | R/W | Behavior |
| --- | --- | --- | --- | --- |
| 0 | 2 | PCM | W | Sets the signed linear 16-bit PCM audio level to be output. |

## Video MMIO

VBLANK occurs at the start of the first row after the last visible row of a
frame.

| Offset | Size (Bytes) | Name | R/W | Behavior |
| --- | --- | --- | --- | --- |
| 0 | 4 | Base | W | Sets the base framebuffer address. Writes take effect at the moment of VBLANK. |
| 4 | 1 | Control | R/W | Video controller status and control. |

### Control Bits

| Bit Range | Name | R/W | Behavior |
| --- | --- | --- | --- |
| 0 | VBLANK | R/W | Indicates a VBLANK has occurred. Writing 1 clears; writing 0 has no effect. |

---

This work is marked CC0 1.0.  To view a copy of this mark, visit
https://creativecommons.org/publicdomain/zero/1.0/
