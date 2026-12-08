# roc-overlay

A Nix flake for official [Roc stable](https://github.com/roc-lang/roc/releases) and [nightly](https://github.com/roc-lang/nightlies/releases) binaries. Inspired by [Mitchell Hashimoto's](https://mitchellh.com/) [zig-overlay](https://github.com/mitchellh/zig-overlay).

This flake just mirrors prebuilt official Roc binaries; it does not build Roc from source. Stable binaries come from `roc-lang/roc`; nightlies come from `roc-lang/nightlies`.

Not using Nix? [`roc-lang/setup-roc`](https://github.com/roc-lang/setup-roc) is the official GitHub Action for installing Roc on CI, and it also covers Windows.

This repo was originally created by @thebrandonlucas, thanks Brandon :heart:

## Usage

### Quickstart from shell

```sh
# To get the newest stable release (same as #stable):

# Create a shell with the compiler.
nix shell github:roc-lang/roc-overlay
roc version

# Run one off commands directly from the flake.
nix run github:roc-lang/roc-overlay -- version

# Select the stable or nightly channel, or a pinned release:
nix shell 'github:roc-lang/roc-overlay#stable'
nix shell 'github:roc-lang/roc-overlay#nightly'
nix shell 'github:roc-lang/roc-overlay#roc_0_1_0'
nix shell 'github:roc-lang/roc-overlay#nightly-2026-08-07-8d23662'
```

Release tags up to `nightly-2026-August-05-24f0b47` spell the month out in English; from `nightly-2026-08-06-61bbb59` onwards they use a two-digit month. Both forms are recorded and can be selected as shown above.


### As a package in your own flake.nix

```nix
{
  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";
    roc-overlay.url = "github:roc-lang/roc-overlay";
    roc-overlay.inputs.nixpkgs.follows = "nixpkgs";
  };

  outputs = {nixpkgs, roc-overlay, ...}: let
    system = "x86_64-linux";
    pkgs = nixpkgs.legacyPackages.${system};
  in {
    devShells.${system}.default = pkgs.mkShell {
      packages = [
        roc-overlay.packages.${system}.stable
      ];
    };
  };
}
```

Select a specific release with `roc-overlay.packages.${system}.roc_0_1_0` (stable tag `0.1.0`) or `roc-overlay.packages.${system}."<nightly-tag>"`.

### As an overlay

```nix
{
  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";
    roc-overlay.url = "github:roc-lang/roc-overlay";
    roc-overlay.inputs.nixpkgs.follows = "nixpkgs";
  };

  outputs = {nixpkgs, roc-overlay, ...}: let
    system = "x86_64-linux";
    pkgs = import nixpkgs {
      inherit system;
      overlays = [roc-overlay.overlays.default];
    };
  in {
    devShells.${system}.default = pkgs.mkShell {
      packages = [
        pkgs.rocpkgs.stable
      ];
    };
  };
}
```

### Updating

The consumer's `flake.lock` pins the selected overlay commit, so Roc updates are explicit:

```sh
nix flake update roc-overlay
```

## Supported systems

- `x86_64-linux`
- `aarch64-linux`
- `x86_64-darwin`
- `aarch64-darwin`

Intel macOS packages use the last compatible Nixpkgs Darwin release branch (Nixpkgs 26.05) because current unstable Nixpkgs has dropped that system.

`default` and `stable` point to the highest recorded stable version; `nightly` points to the newest recorded nightly. Stable tag `0.1.0` is exposed as the Nix attribute `roc_0_1_0`; nightly tags are exposed unchanged. All recorded releases remain selectable.

Until Roc 0.1.0, `default` tracked nightlies. To keep following them, switch to `nightly`.


On Linux, `roc` is wrapped with Nix's C toolchain and core utilities so it can locate libc in Nix-managed environments, especially NixOS. Ordinary platform apps and `roc version` alone do not expose that requirement. On macOS, the package installs Roc's bundled minimal Darwin sysroot next to the executable.


## Updating `sources.json`

```sh
./update.sh                     # newest nightly (same as: nightly)
./update.sh stable              # newest stable
./update.sh roc_0_1_0           # specific stable release (or: 0.1.0)
./update.sh nightly-2026-08-07-8d23662
./update.sh nightly-2026-July-14-c9147c2
```

The optional argument selects a channel or specific release; without one the script updates the nightly channel. Automation updates both channels independently, so a failure in one does not hold back the other. It validates the immutable release, all four expected assets, tag/commit consistency, URLs, and API-provided SHA-256 digests.

Maintainer checks:

```sh
nix fmt -- --check
nix flake check --all-systems --no-build
nix flake check
nix run . -- version
```
