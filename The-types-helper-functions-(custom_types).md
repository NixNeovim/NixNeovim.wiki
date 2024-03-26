## Custom Type Functions

We defined custom type functions for the most common options found in Lua Neovim plugins.
For example, when an option can be `true` or `false` you can use the `boolOption` type function.
Similarly, when the options can be any integer, you can use the `intOption`.

These functions take a default value and description as shown below.
When the user enables the `usePluginDefaults` option, the default value will be ignored and replaced by `null`.
When a value is required, you can use the `boolOptionStrict`, which ignores the `usePluginDefaults` option.

## Usage

The functions can be used in the `moduleOptions` list, as seen in the `plugin_template.nix`.
Most functions are defines like `boolOption = default: description:`; they take a default value and a description.
(The description is used in the docs at [docs](https://nixneovim.github.io/NixNeovim/options.html))
However, there are some outliers. For example, the for enums we defined the function as `enumOptions enums: default: description:`.
Below, you can see an example of the `boolOption` and the `enumOption`.

```
moduleOptions = {
  height = intOption 1 "Set the height of the window";
  style = enumOption [ "dark" "light" ] "light" "You can choose between 'dark' and 'light'";
}
```

