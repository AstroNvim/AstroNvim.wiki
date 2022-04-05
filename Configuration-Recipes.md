# Fully Unattended Installation

Instead of running `nvim +PackerSync` to initialize AstroVim you can run the
following command to do a fully headless initialization:

```sh
nvim  --headless -c 'autocmd User PackerComplete quitall' -c 'PackerSync'
```

# Managing a User Configuration

One of the best parts of separating the user configuration of AstroVim away
from modifying the system files is the ability to manage and track your own
user configuration while maintaining the ability to still get AstroVim updates.
The easiest process to do this would be as follows:

## Setting up a user configuration

1. Create a new repository using whatever version control system you would like. For these steps we will assume you are using `git` with the repo `username/astrovim_config`
2. Clone AstroVim (normal installation instructions)

```sh
git clone https://github.com/kabinspace/AstroVim ~/.config/nvim
```

3. Clone your empty new repository to your `~/.config/nvim/lua` folder

```sh
git clone https://github.com/username/astrovim_config.git ~/.config/nvim/lua/user
```

4. Copy the example `init.lua` file provided with AstroVim to your user directory:

```sh
cp ~/.config/nvim/lua/user_example/init.lua ~/.config/nvim/lua/user/init.lua
```

5. Initlialize AstroVim (this example is using the unattended installation as described above)

```sh
nvim  --headless -c 'autocmd User PackerComplete quitall' -c 'PackerSync'
```

6. Modify the `~/.config/nvim/lua/user` folder and `user/init.lua` file to your liking and push the changes you make to your repository

## Installing from an existing User Configuration

If you have already created your user configuration and have it tracked in a repository, then the process of getting your system up and running is very easy:

1. Clone AstroVim (normal installation instructions)

```sh
git clone https://github.com/kabinspace/AstroVim ~/.config/nvim
```

2. Clone your empty new repository to your `~/.config/nvim/lua` folder

```sh
git clone https://github.com/username/astrovim_config.git ~/.config/nvim/lua/user
```

3. Initialize AstroVim

```sh
nvim  --headless -c 'autocmd User PackerComplete quitall' -c 'PackerSync'
```

# Custom Colorscheme

## Using a Custom Colorscheme Before Plugin Installed

One thing that might be an annoyance is if you are using a custom colorscheme in your user configuration and are trying to set it before the plugin is installed. It is recommended to add a check before setting the colorscheme in your `init.lua` file before setting it. For example if you want to use [Catppuccin](https://github.com/catppuccin/nvim). The typical way to tell AstroVim to use a colorscheme in your `user/init.lua` file:

```lua
return {
  colorscheme = "catppuccin",

  plugins = {
    init = {
      {
        "catppuccin/nvim",
        as = "catppuccin",
        config = function()
          require("catppuccin").setup {}
        end,
      },
    },
  },
}
```

If this is set up in a clean environment there will be an error when trying to set the `colorscheme` because `catppuccin` has not been installed yet on the initial loading. This can be resolved with something like the following in the `user/init.lua` file:

```lua
local colorscheme = "default_theme"
local theme_installed, _ = pcall(require, "catppuccin")
if theme_installed then
  colorscheme = "catppuccin"
end

return {
  colorscheme = colorscheme,

  plugins = {
    init = {
      {
        "catppuccin/nvim",
        as = "catppuccin",
        config = function()
          require("catppuccin").setup {}
        end,
      },
    },
  },
}
```

## Using a Custom Colorscheme Configured with Global Variables

Some colorscheme plugins are configured through global variables rather than Lua functions like `setup()` so they require a slightly different setup in Packer to get them working correctly. For example if we want to use [Sonokai](https://github.com/sainnhe/sonokai):

```lua
return {
  plugins = {
    init = {
      {
        "sainnhe/sonokai",
        config = function()
          vim.g.sonokai_style = "shusia"
          vim.cmd "colorscheme sonokai"
        end,
      },
    },
  },
}
```

> Note in this approach also handles the case when the colorscheme is not installed yet and AstroVim will not try to set it.

# Custom VS Code Style Snippets

`user/init.lua`:

```lua
return {
  luasnip = {
    vscode_snippet_paths = {
      "./lua/user/snippets",
    },
  },
}
```

Create a folder inside of your `user/` folder called `snippets`. Add snippets to that folder that follow the vscode style as described in the [Documentation](https://github.com/L3MON4D3/LuaSnip/blob/master/DOC.md#vscode-snippets-loader)

<details><summary>Example Vue snippet in user/snippets/vue.json</summary>

```json
{
  "setup": {
    "prefix": ["setup", "template"],
    "body": [
      "<template>",
      "\t$1",
      "</template>",
      "",
      "<script lang=\"ts\" setup>",
      "\t$2",
      "</script>",
      "",
      "<style lang=\"sass\">",
      "\t$3",
      "</style>",
      ""
    ],
    "description": "My standard setup Vue3 + TS"
  }
}
```

</details>