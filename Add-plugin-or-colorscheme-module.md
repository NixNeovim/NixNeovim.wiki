### The template files

All new plugins should be based on the `plugin_template_minimal.nix`.
The `plugin_template.nix` is my first attempt to write template and has some more comments that explain things, but for most new plugins the `plugin_template_minimal.nix` should be enough.

Copy the template file to the appropriate directory.
If your new module is a colorscheme, move it to `src/colorschemes`, most other plugins should be placed in `src/plugins`.
In `src/environments` we have some special modules that bundle plugins specifically for one language.

### Editing the module template

The main three changes you have to make are filling-out the `name` and `pluginUrl` variales at the top, and adding the nix package for the plugin to the `extraPlugins` list at the bottom.
These are the minimal changes that the plugin will compile.

Next, you can add the config options of the plugin.

(add examples here, for now look at other plugins)

For a detailed explanation of the `-Option` functions see [here](The-types-helper-functions-(custom_types)).

For most new lua plugins, this should be enough.
If your new module is a colorscheme you need to add the `isColorscheme = true` parameter below the `extraPlugins` list and
```
extraConfigLua = ''
  vim.cmd[[ colorscheme bamboo ]]
'';
```
For an example, please see [here](https://github.com/NixNeovim/NixNeovim/blob/2f29aacdc806c89352eac7a83e4bd7b871c1cc4f/src/colorschemes/bamboo.nix#L66).

For more details on the `mkLuaPlugin` function, please see [here](https://github.com/NixNeovim/NixNeovim/wiki/The-%60mkLuaPlugin%60-function)

#### Testing your changes

After you are done with the new module, you should add a test for your plugin.
This is not strictly necessary, and not always useful, but highly recommended in most cases.

(add explanation here, for now look at the other integration tests)

After adding the new test, you can test your changes as described [here](https://github.com/NixNeovim/NixNeovim/wiki/Running-the-tests)
