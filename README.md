# Progressive RISC-V

This project aims to build a modern RISC-V implementation progressively,
starting at a "Turing tarpit" and smoothly sliding into an in-order classic
RISC pipeline with an MMU that can run Doom and Linux. (Yes, it can run Doom.
Yes, it can run Linux. Well, that's the *idea*, anyway.)

Starting so simply demonstrates the *essence* of computing. And indeed, instead
of starting with a computer with very few capabilities that we gradually add
on to, we will *start* with a computer that can run Doom and Linux. Just
unbearably slowly. We will also show some simple applications that work
practically fast, even on such a simple machine.

Given the universality of a Turing machine, most developments in computer
architecture serve the goal of *accelerating* a machine. Accordingly, we will
build progressively faster machines by accelerating what we already have. We
will design and break "accelerator boards" out of the machine to make it go
dramatically, impossibly faster, and we will carry these boards forward from
iteration to iteration as the machine continues to evolve. These boards will
eventually come to encompass our goal.

## Minimal Emulator

The goal of the minimal emulator will be to prototype the minimal Turing tarpit
in software. We'll need to look ahead to what is efficiently implementable in
hardware; if we get this wrong, we'll go back and revise.

RISC-V is designed such that *traps* in M (machine) mode can emulate
unhandled instructions in S (supervisor) mode. Linux and other host operating
systems run in S mode, and "baremetal" game implementations (e.g. Doom) can be
made to as well. Accordingly, the goal will be to find a minimal subset of M
that can allow traps to present a sufficiently complete S execution environment
(SEE) for Linux and Doom.

C compilers can typically compile all the way down to RV32I, but Linux requires
RV32IMA, so that's a good bet for the S instruction set. We'll also need some
minimum subset of CSRs, ideally the whole set specified as must-carry in S,
plus any that are known to be required by Linux. (Other projects have collected
these.)

### Instruction set

We need to determine the minimal set of M needed. We'll derive this below; skip
to the end of this section for the results.

First, we'll need a way to access memory, so we'll need some load and store
instructions. It's observable by a system bus (i.e., MMIO) whether or not an
S-mode access is done atomically for a 32-bit word, for a 16-bit halfword, or
for a byte. Accordingly, we will need native instructions in M-mode for all
widths.

To avoid sign extension hardware, we can avoid the signed variants. To avoid an
adder, we can require that either the base register is x0 or the immediate is
0. This allows loading and storing to any absolute address in the 4096-byte
region around 0.

We could try to avoid a register file by only allowing the x1 register beyond
x0. This would allow indirect loads that destroy the address, which is useful,
but only indirect stores of the address itself or zero, which is basically
useless.

Accordingly, to provide general stores of any value to any address, we need at
least two registers, and if we need two, then we'll need muxing to select the
registers to be interfaced with the rest of the CPU. We can avoid such muxing
by using an SRAM, and that allows us to jump straight to 32 registers.  (This
should not be taken as the final shape of the register file though.)

A chain of loads and stores allows no decision-making about what to do in what
order: we cannot form an algorithm. Adding jalr with 0 offset and x0 dest gives
us an indirect branch and brings the system to Turing completeness.

TODO: Traps, interrupts

TODO: Give full instruction set

TODO: Peripherals

TODO: Simulation plan

