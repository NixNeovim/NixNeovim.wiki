The commands are:

- `nix build -L .#checks.x86_64-linux.lib`
- `nix build -L .#checks.x86_64-linux.basic-colorschemes`
- `nix build -L .#checks.x86_64-linux.basic-group1`
- `nix build -L .#checks.x86_64-linux.basic-group2`
- `nix build -L .#checks.x86_64-linux.basic-group3`
- `nix build -L .#checks.x86_64-linux.plugins`
- `nix build -L .#checks.x86_64-linux.colorschemes`
- `nix build -L .#checks.x86_64-linux.neovim`

To run all tests combined run:

- `nix flake check -L`

(add more details here)
