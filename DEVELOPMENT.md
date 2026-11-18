# Development Environment

Use the shared Home toolchain from the repository root:

```sh
devenv shell
nix flake check --no-write-lock-file
```

Devenv imports `/workspace/home/devenv.base.nix` and keeps this repository's existing Git, curl, jq, and ripgrep packages. The project flake remains independent from the Devenv package pin.
