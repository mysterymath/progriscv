# Progressive RISC-V

This project aims to build a modern in-order RISC-V implementation
progressively, starting at a "Turing tarpit" and smoothly sliding into a modern
in-order single cycle RISC pipeline with an MMU that can run Doom and Linux.
(Yes, it can run Doom. Yes, it can run Linux. Well, that's the *idea*, anyway.)

Starting so simply demonstrates the *essence* of computing. And indeed, instead
of starting with a computer with very little capabilities that we gradually add
on to, we will *start* with a computer that can run Doom and Linux. Just
unbearably slowly. We will also show some simple applications that work
practically fast, even on such a simple machine.

Given the universality of a Turing machine, most developments in computer
architecture serve the goal of *accelerating* a machine. Accordingly, we will
build progressively faster machines by accelerating what we already have. We
will design and break "accelerator boards" out of the machine to make it go
dramatically, impossibly faster, and we will carry these boards forward from
iteration to iteration as the machine continues to evolve. These boards will
eventually come to encompass our goal: a single cycle RISC pipeline, a MMU,
instruction and data caches, a good amount of DDR memory, and peripherals on a
well known peripheral bus.

## Stage 1: Emulation

The goal of the first stage will be to plan the minimal turing Tarpit in
software. RISC-V is designed such that *traps* in M (machine) mode can emulate
unhandled instructions in S (supervisor) mode. Linux and other host operating
systems run in S mode, and "baremetal" game implementations (e.g. Doom) can be
made to as well. Accordingly, the goal will be to find a minimal subset of M
that can allow traps to present a sufficiently complete S execution environment
(SEE) for Linux and Doom.

C compilers can typically compile all the way down to RV32I, so that's a good
bet for the S instruction set. We'll also need some minimum subset of CSRs,
ideally the whole set specified as must-carry in S, plus any that are known to
be required by Linux. (Other projects have collected these.)

### Instruction set

We'll need a way to access memory, so we'll need at some load and store
instructions. To avoid sign extension hardware, we can avoid the signed
variants. To avoid an adder, we can require that either the base register is x0
or the immediate is 0. To avoid a register file, we can require only registers
x0 and x1 be used. If we take our instructions to be lw and sw, then this
allows loading and storing x1 to any absolute address in the 4096 address
region around 0. It also allows indirect loads that destroy the address
(useful!), and indirect stores of the address (basically useless).

There's a catch: with only lw and sw, we have no way to create values that
aren't already stored in RAM anywhere. Adding sb is sufficient to allow this,
since we can use it to build an address for an indirect lookup into a table.
This also gives us arithmetic.

One last thing: a chain of the above operations allows no decision-making about
what to do in what order: we cannot form an algorithm with only load and store.
Adding jalr with 0 offset and x0 dest gives us an indirect branch and brings
the system to Turing completeness.
