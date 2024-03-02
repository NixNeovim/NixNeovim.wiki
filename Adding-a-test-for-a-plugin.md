## The template

All tests should be based on the `test_template.nix`.
It contains all the necessary code for simple tests.

Start by copying the `test_template.nix` to the appropriate directory:
For plugins this is `tests/integration/plugins/<your-test>.nix`; for color schemes this is `tests/integration/colorscheme/<your-test>.nix`


## Editing the template

There are generally three things you have to change for the new test:
First, the `NAME` at the top of the file.
Secondly, edit this part:
```nix
programs.nixneovim.plugins = {
  "${name}" = {
    enable = true;
    extraLua.pre = ''
      -- test lua pre comment
    '';
    extraLua.post = ''
      -- test lua post comment
    '';
  };
};
```

to contain some options the plugin supports.
This does not have to cover all options, but changing some to a non-default value helps to check if they are correctly generated.
Finally, provide a correct lua config in this part:
```
-- config for plugin: ${name}
do
  function setup()
    -- test lua pre comment
<your-correct-lua-config-here>
    -- test lua post comment
  end
  success, output = pcall(setup) -- execute 'setup()' and catch any errors
  if not success then
    print("Error on setup for plugin: ${name}")
    print(output)
  end
end
```
When you are done writing the test, run `nix build -L .#checks.x86_64-linux.plugins` or `nix build -L .#checks.x86_64-linux.colorschemes` depending on whether you added a plugin or a color scheme.
More information on how to run the tests can be found [here](https://github.com/NixNeovim/NixNeovim/wiki/Running-the-tests)

## How it works

Adding a test with the steps provided above adds a module that will be evaluated using [a fork of nmt](https://github.com/jooooscha/nmt).
It will use the provided configs to generate a Lua config and compares that to the provided Lua config.
The comparison is done using the `assertDiff` bash function (which is defined in nmt).
You can add other bash code to the string provided to `nmt.script`