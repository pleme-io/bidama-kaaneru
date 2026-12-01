# The bidama name ledger

Every bidama and level in this repository has a row here, carried from pleme-io/blue's `bidamas/NAMES.md` when the bidama moved.

## Moved names

| bidama | old | new | since |
|---|---|---|---|
| `kaaneru` | `map_kinds` | `kaaneru::bpf::map_kinds` | 0.1.0 |

## The ledger

| name | kanji | gloss | swept | verdict | note |
|---|---|---|---|---|---|
| `kaaneru` | カーネル | kernel — the Linux kernel spoken from blue: maps, programs, links and ring buffers over `bpf(2)`, every struct a `baito` layout, no C library in the path. Its levels since 2026-11-06: `bpf` (eBPF — the instruction set as values: assemble, encode, decode, text, a pure machine, compiled from a blue subset), `btf` (BPF Type Format — the kernel's description of its own types read as data), `erufu` (エルフ, ELF — an object file as data, written as clang writes it and linked as libbpf links) | 2026-11-03 | KEEP | The plain loanword. Swept with `rg --no-ignore` and codesearch across 1215 repos: 0 hits. `kanshi` is the fleet's sentinel over this surface, a product, not the vocabulary. The levels keep their sweeps (2026-11-03 and 2026-11-04): `bpf` and `btf` are the domain's own nouns in Latin letters, `bpf` only a substring of the fleet's `ebpf` crates and `tameshi/bpf/`, `btf` only in nine `pleme-*` lockfile hashes; `erufu` is the operator's loanword, 1 hit (its own design line in `blue/docs/KERNEL.md`) against a `shikumi` control of 1713 files. |
