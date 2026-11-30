# Learn How to Make Corewar Champions (DRAGON, EXPANSION Method)

The goal of this repository is to learn how to control the size of a Corewar champion and travel through memory.

> [!NOTE]
> Requires **Linux x86-64** (and `libncursesw` for the `-gui` mode).
> Each `corewar-expansion-N` binary is a **modified Corewar VM**: it checks a custom victory condition at every cycle and prints `The player 1 (...) has won.`, `Victory condition not reached` or `Victory condition failed`.
> In this VM, the memory is only **2048 bytes** long.

Part of [corewar-learning](https://github.com/VivicatcHub/corewar-learning).

## How to Use

Build your champion with the provided Epitech assembler:

```bash
./asm my_champion.s     # creates my_champion.cor
```

Run it against a level:

```bash
./corewar-expansion-1 my_champion.cor
```

If you want to see it visually:

```bash
./corewar-expansion-1 my_champion.cor -gui
```

Or test every `.cor` of the folder against every level with `tester.sh`:

```bash
./tester.sh  # all levels
./tester.sh corewar-expansion-2  # a single level
```

## How to Win

> [!WARNING]
> These conditions are checked at every cycle. If byte `1022` is empty the VM says `trop petit` (too small); if byte `1023` is written it says `trop grand` (too big).

### 1.

Your champion must cover addresses `0` to `1022` exactly: byte `1022` must be non-zero and byte `1023` must stay empty.

### 2.

Same as 1, and one of your processes must reach an address above `1024`.

### 3.

Same as 2, within `894` cycles.
