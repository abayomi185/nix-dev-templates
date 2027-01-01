# Nix dev templates

Nix flakes to start a project with. Each one is a dev shell for a language or tool, pinned by its own `flake.lock`.

Based on [the-nix-way/dev-templates](https://github.com/the-nix-way/dev-templates).

## Use one

Add a template to the folder you are in:

```shell
nix flake init --template github:abayomi185/nix-dev-templates#rust
```

Or start a new folder:

```shell
nix flake new --template github:abayomi185/nix-dev-templates#rust my-project
```

Then run `nix develop`. With [nix-direnv](https://github.com/nix-community/nix-direnv), run `direnv allow` once and the shell loads each time you enter the folder.

## Use one without copying it

For a one-off shell:

```shell
nix develop "github:abayomi185/nix-dev-templates?dir=rust"
```

Or in a project's `.envrc`, with a `rev` if you want it pinned:

```shell
use flake "github:abayomi185/nix-dev-templates?dir=rust"
```

## Templates

| For | Template |
| :-- | :-- |
| AWS SAM | [`aws-sam`](./aws-sam/) |
| Bun | [`bun`](./bun/) |
| C and C++ | [`c-cpp`](./c-cpp/) |
| Deno | [`deno`](./deno/) |
| Expo | [`expo`](./expo/) |
| Go | [`go`](./go/) |
| Kubernetes | [`kubernetes`](./kubernetes/) |
| Node | [`node`](./node/) |
| OpenSCAD | [`openscad`](./openscad/) |
| PlatformIO | [`platformio`](./platformio/) |
| Python | [`python`](./python/) |
| Rust | [`rust`](./rust/) |
| Rust for ESP32 | [`rust_esp32`](./rust_esp32/) |
| Rust for ESP32 (RISC-V) | [`rust_esp32_riscv`](./rust_esp32_riscv/) |
| Rust through rustup | [`rustup`](./rustup/) |

Run `nix flake show github:abayomi185/nix-dev-templates` to list them from a terminal.

## Licence

[MIT](./LICENSE)
