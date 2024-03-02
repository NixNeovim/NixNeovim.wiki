The `mkLuaPlugin` function can be seen as the most important function of this project.
It is responsible for generating most of the Lua code from the nix inputs.

## How to use

The most important inputs are:

- `name`: The name of the plugin. This defines how the plugin config will be available: `plugins.<name>.enable`.
- `pluginName`: If the name in the `require(...)` call of the plugin is different to `name`, specify that here.
- `defaultRequire`: If set to `true` `mkLuaPlugin` will generate a `require(...)` call for you and place that in the Neovim config file. If the plugin needs a custom `require(...)`, set this option to `false` and specify the `require(...)` call manually with `extraConfigLua`. Default: `true`.
- `pluginUrl`: This is used in the documentation for NixNeovim and should be a link to the GitHub (or similar) repo of the plugin.
- `extraPlugins`: Place all nix packages that the plugin needs to run here. That should be at least the plugin package itself, but could also include other dependency plugins.
 - `extraPackages`: Place packages here that the plugin depends on. For example, `nvim-jqx` depends on `jq` to be installed on your system. Specify such dependencies here.
- `extraConfigLua`/`extraConfigVim`: Define additional code that should be place in the Neovim config file.

## How it works

The `mkLuaPlugin` function takes inputs like the name of the plugin, a URL to the project of the plugin, the corresponding nix package, and extra code in vim script or Lua code.
Then it 
