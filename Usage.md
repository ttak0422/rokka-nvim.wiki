## Options.
### rokka option

| name | type | default | description |
|:-:|:-:|:-:|:-:|
| enable | bool | true | enable `rokka-nvim`. |
| excludePaths | listOf str | [[...]](https://github.com/ttak0422/rokka-nvim/blob/03ffeed2afb0545197eaee0d33424b94d332c638/modules/hm-nvim-wrapper.nix#L96-L107) | ignore plugins path (relative to the root). |
| plugins | listOf (`pluginUserConfigType` \| package) | [] | vim plugins. |
| extraPackages | listOf package | [] | nix package. |
| loaderDelayTime | int (milliseconds) | 100 | use for delay loader. |
| extraConfig | str | "" | neovim config (viml). |
| extraConfigLua | str | "" | neovim config (lua). |
| compileInitFile | bool | false | compile init file (lua). |
| logLevel | enum | "warn" | log level ("debug" \| "info" \| "warn" \| "error"). |
| package | package | pkgs.neovim-unwrapped | alias for nvim.package |
| withNodeJs | bool | false | alias for nvim.withNodeJs |
| withPython3 | bool | false | alias for nvim.withPython3 |
| withRuby | bool | false | alias for nvim.withRuby |

### rokka plugin option (`pluginUserConfigType`)

| name | type | default | description |
|:-:|:-:|:-:|:-:|
| plugin | package | - | vim plugin. |
| enable | bool | true | enable plugin. |
| optional | bool | true | true -> `opt`, false -> `start`. |
| startup | nullOr str | null | - |
| config | nullOr str | null | - |
| depends | listOf (`pluginUserConfigType` \| package) | [] | - |
| dependsAfter | listOf (`pluginUserConfigType` \| package) | [] | - |
| modules | listOf str | [] | - |
| events | listOf str | [] | - |
| commands | listOf str | [] | - |
| fileTypes | listOf str | [] | - |
| delay | bool | false | delay flag. |
| optimize | bool | true | optimize flag. |
| extraPackages | listOf package | [] | nix package. |

## Example.

```nix
programs.rokka-nvim = {
  enable = true;
  logLevel = "debug";
  plugins = with pkgs.vimPlugins; [
    ale
    {
      plugin = nvim-cmp;
      depends = [ cmp-path ];
      startup = "";
      config = ''
        -- WIP: rokka-nvim does support `after`. You need to call `after` explicitly.
        vim.cmd[[silent source ${cmp-path}/after/plugin/cmp_path.lua]]

        vim.opt.completeopt = "menu,menuone,noselect"
        local cmp = require'cmp'
        cmp.setup {
          sources = {
            { name = 'path' }
          }
        }
      '';
      events = [ "InsertEnter" ];
    }
    {
      plugin = vim-sensible;
      optional = false;
    }
    {
      plugin = ayu-vim;
      startup = ''
        vim.cmd([[set termguicolors]])
        vim.cmd([[let ayucolor="light"]])
        vim.cmd([[colorscheme ayu]])
      '';
    }
    {
      plugin = telescope-nvim;
      depends = [ plenary-nvim ];
      commands = [ "Telescope" ];
    }
    {
      plugin = diffview-nvim;
      depends = [ { plugin = plenary-nvim; } ];
      commands = [ "DiffviewOpen" ];
    }
    {
      plugin = hop-nvim;
      events = [ "InsertEnter" ];
      config = ''
        require'hop'.setup { keys = 'etovxqpdygfblzhckisuran' }
      '';
    }
    {
      plugin = neoscroll-nvim;
      delay = true;
    }
    {
      plugin = vim-nix;
      fileTypes = [ "nix" ];
    }
    {
      plugin = glow-nvim;
      commands = [ "Glow" ];
      extraPackages = [ pkgs.glow ];
    }
    {
      plugin = toolwindow-nvim;
      modules = [ "toolwindow" ];
    }
  ];
};
```