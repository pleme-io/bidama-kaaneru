# bidama-kaaneru

kaaneru (カーネル): kernel — the Linux kernel spoken from blue: maps, programs, links and ring buffers over `bpf(2)`, every struct a `baito` layout, no C library in the path. Its levels since 2026-11-06: `bpf` (eBPF — the instruction set as values: assemble, encode, decode, text, a pure machine, compiled from a blue subset), `btf` (BPF Type Format — the kernel's description of its own types read as data), `erufu` (エルフ, ELF — an object file as data, written as clang writes it and linked as libbpf links)

kaaneru (カーネル): a blue bidama: kernel — the Linux kernel spoken from blue

## Use

In a project's Bluefile:

```
source("bidama-kaaneru", "github:pleme-io/bidama-kaaneru", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("kaaneru", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/kaaneru/kaaneru.b
```

`nix flake update blue` takes a new blue.

## History

Split from pleme-io/blue's `bidamas/kaaneru` with its history.
