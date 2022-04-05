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

# Custom `cmp` Bindings

Some overrides require access to the plugin itself that you are overriding. This comes up a lot in things adding custom mappings to `cmp`. This can be achieved with the following in your `user/init.lua`:

```lua
return {
  plugins = {
    cmp = function(opts)
      -- opts parameter is the default options table
      -- the function is lazy loaded so cmp is able to be required
      local cmp = require "cmp"
      -- modify the mapping part of the table
      opts.mapping["<C-x>"] = cmp.mapping.select_next_item()

      -- return the new table to be used
      return opts
    end,
  },
}
```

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

<details><summary>Necessary configuration file in user/snippets/package.json</summary>

```json
{
  "name": "user snippets",
  "engines": {
    "vscode": "^1.11.0"
  },
  "contributes": {
    "snippets": [
      {
        "language": "vue",
        "path": "./vue.json"
      }
    ]
  }
}
```

</details>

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

# NvChad Like Telescope Theme

These code snippets make the telescope look like the default NvChad telescope theme:

<details><summary>Screenshot</summary>

![2022-03-10_09:39:00_screenshot](https://user-images.githubusercontent.com/1591837/157684842-4a2f59fd-1141-4c89-8ec7-c2ba0e8a6ce1.png)

</details>

<details><summary>Create file user/theme.lua</summary>

```lua
local M = {}

function M.hi_colors()
  local colors = {
    bg = "#16161D",
    bg_alt = "#1F1F28",
    fg = "#DCD7BA",
    green = "#76946A",
    red = "#E46876",
  }
  local color_binds = {
    bg = { group = "NormalFloat", property = "background" },
    bg_alt = { group = "Cursor", property = "foreground" },
    fg = { group = "Cursor", property = "background" },
    green = { group = "diffAdded", property = "foreground" },
    red = { group = "diffRemoved", property = "foreground" },
  }
  local function get_hl_by_name(name)
    local ret = vim.api.nvim_get_hl_by_name(name.group, true)
    return string.format("#%06x", ret[name.property])
  end
  for k, v in pairs(color_binds) do
    local found, color = pcall(get_hl_by_name, v)
    if found then
      colors[k] = color
    end
  end
  return colors
end

function M.telescope_theme()
  local function set_bg(group, bg)
    vim.cmd("hi " .. group .. " guibg=" .. bg)
  end

  local function set_fg_bg(group, fg, bg)
    vim.cmd("hi " .. group .. " guifg=" .. fg .. " guibg=" .. bg)
  end

  local colors = M.hi_colors()
  set_fg_bg("TelescopeBorder", colors.bg_alt, colors.bg)
  set_fg_bg("TelescopePromptBorder", colors.bg, colors.bg)
  set_fg_bg("TelescopePromptNormal", colors.fg, colors.bg_alt)
  set_fg_bg("TelescopePromptPrefix", colors.red, colors.bg)
  set_fg_bg("TelescopePreviewTitle", colors.bg, colors.green)
  set_fg_bg("TelescopePromptTitle", colors.bg, colors.red)
  set_fg_bg("TelescopeResultsTitle", colors.bg, colors.bg)
  set_fg_bg("TelescopeResultsBorder", colors.bg, colors.bg)
  set_fg_bg("LvimInfoHeader", colors.bg, colors.green)
  set_fg_bg("LvimInfoIdentifier", colors.red, colors.bg_alt)
  set_bg("TelescopeSelection", colors.bg_alt)
  set_bg("TelescopeNormal", colors.bg)
end

return M
```

</details>

<details><summary>user/init.lua</summary>

```lua
return {
  plugins = {
    telescope = {
      defaults = {
        prompt_prefix = "  ",
        borderchars = {
          prompt = { "─", "│", "─", "│", "╭", "╮", "╯", "╰" },
          results = { "─", "▐", "─", "│", "╭", "▐", "▐", "╰" },
          preview = { " ", "│", " ", "▌", "▌", "╮", "╯", "▌" },
        },
        selection_caret = "  ",
        layout_config = {
          width = 0.90,
          height = 0.85,
          preview_cutoff = 120,
          horizontal = {
            preview_width = function(_, cols, _)
              return math.floor(cols * 0.6)
            end,
          },
          vertical = {
            width = 0.9,
            height = 0.95,
            preview_height = 0.5,
          },
          flex = {
            horizontal = {
              preview_width = 0.9,
            },
          },
        },
        layout_strategy = "horizontal",
      },
    },
  },

  polish = function()
    vim.api.nvim_create_autocmd({ "VimEnter", "ColorScheme" }, {
      desc = "Set up telescope theme",
      pattern = "*",
      callback = require("user.theme").telescope_theme,
    })
  end,
}
```

</details>

# "Black Belt" AstroVim User Configurations

This is a collection of advanced fully complete AstroVim user configurations for reference:

- [mehalter](https://git.mehalter.com/mehalter/AstroVim_user) - Fully separated into individual files, shows that the `init.lua` file is not necessary...
- [hunger](https://github.com/hunger/AstroVim/tree/my_config/lua/user) - Great set up for Rust development with all the rust tools for LSP and Debugger set up
