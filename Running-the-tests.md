### Overview

This repo contains tests that cover the plugins, color schemes, and some library functions.
You can use the commands listed below to test you changes to the code, before pushing you commits.

There are three types of tests.
The library test, the `plugins` and `colorschemes` tests, and the `basic-*` tests.
The `lib` test checks some internally used library functions and is probably not what you are looking for.

The `plugins` test runs the test modules dedicated to checking one plugin or a specific set of plugins.
This test runs the tests in `tests/integration/plugins`.
If you wrote a new plugin module, you should add your test in that directory and run this test.
More information [here](https://github.com/NixNeovim/NixNeovim/wiki/Adding-a-test-for-a-plugin)

Similarly to the `plugins` test, the `colorschemes` test runs the checks defined in  `tests/integration/colorschemes`.
If you write a new color scheme module, you should add your test in that directory.

The third type of tests are the basic tests, namely `basic-colorschemes` and `basic-group*`.
The `basic-colorschemes` automatically looks for color scheme modules, and tries to start Neovim with them.
This does not check if the outputted config does actually apply the configuration or if the plugin is even loaded.
It only checks if there are any errors when the respective plugin is enabled and Neovim is started.
The basic checks are only meant as a minimal check and do not replace manually written test modules.

Putting all basic plugin checks in one group would take a lot of RAM, which would cause problems especially when running the tests in the Github Action.
Therefore, we split them up into three groups.

#### When a test fails

When a test fails, it will print some information about the current Neovim config and why the test failed.
This does not always directly show what's the issue, but it should be a hint in the right direction, at least.

### TL;DR

The following tests are available:

- `nix build -L .#checks.x86_64-linux.basic-colorschemes` # Runs a very basic check on all color scheme modules
- `nix build -L .#checks.x86_64-linux.basic-group1` # Very basic check on all plugins in the range `a - i`
- `nix build -L .#checks.x86_64-linux.basic-group2` # Very basic check on all plugins in the range `j - r`
- `nix build -L .#checks.x86_64-linux.basic-group3` # Very basic check on all plugins in the range `s - z`
- `nix build -L .#checks.x86_64-linux.plugins` # Runs all tests in `tests/integration/plugins`
- `nix build -L .#checks.x86_64-linux.colorschemes` # Runs all tests in `tests/integration/colorschemes`
- `nix build -L .#checks.x86_64-linux.neovim` # Runs the test `tests/integration/neovim.nix` and `tests/integration/neovim-use-plugin-defaults.nix`
- `nix build -L .#checks.x86_64-linux.lib` # Runs the library checks

To run all tests combined run:

- `nix flake check -L`