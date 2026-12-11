# Personal Neovim configuration

Create `~/.config/cosmos/nvim.lua` (or `$XDG_CONFIG_HOME/cosmos/nvim.lua`).
It stays outside the repository and survives updates.

Use `setup` to change configuration before plugins consume it; use `run` for
code that needs configured plugins. Your hooks run last in each stage.

```lua
local M = {}

function M.setup(context)
  context.editor.options.spelllang = 'en_ca'
end

function M.run(context)
end

return M
```

Restart Neovim to apply changes.

## Default context

Plugin-owned tables are listed by upstream reference below. The remaining
fields show their defaults; paths use Neovim's XDG directories.

```lua
{
  editor = {
    globals = {
      mapleader = ' ',
      maplocalleader = ' ',
      loaded_netrw = 1,
      loaded_netrwPlugin = 1,
      ditto_dir = vim.fn.stdpath('data') .. '/cosmos/ditto',
      ditto_mode = 'paragraph',
    },
    options = {
      termguicolors = true,
      number = false,
      ruler = false,
      wrap = true,
      linebreak = true,
      mouse = 'a',
      undofile = true,
      clipboard = 'unnamedplus',
      signcolumn = 'yes',
      spelllang = 'en_us',
      spellfile = vim.fn.stdpath('config') .. '/spell/en.utf-8.add',
      -- background comes from the saved display preferences.
    },
  },
  features = {
    -- Read from saved application flags; false when no flag is set.
    discord = false,
    email = false,
    reader = false,
    budgeting = false,
    calculator = false,
  },

  lazy = {
    ... -- https://github.com/folke/lazy.nvim#-plugin-spec
  },
  lazy_options = {
    install = { missing = true },
    checker = { enabled = false },
    change_detection = { enabled = false },
    headless = { process = false, task = false, log = true },
    lockfile = vim.fn.stdpath('state') .. '/lazy-lock.json',
  },
  lazy_bootstrap = {
    path = vim.fn.stdpath('data') .. '/lazy/lazy.nvim',
    url = 'https://github.com/folke/lazy.nvim.git',
  },
  which_key = {
    options = { delay = 0, triggers = { { '<leader>', mode = 'n' } } },
    mappings = {
      ... -- https://github.com/folke/which-key.nvim#-mappings
    },
  },

  lualine = {
    ... -- https://github.com/nvim-lualine/lualine.nvim#configuration
  },
  telescope = {
    ... -- https://github.com/nvim-telescope/telescope.nvim#customization
    -- extensions additionally accepts functions returning option tables.
  },
  nvim_tree = {
    ... -- https://github.com/nvim-tree/nvim-tree.lua#setup
  },
  gitsigns = {
    ... -- https://github.com/lewis6991/gitsigns.nvim#usage
  },
  scrollbar = {
    ... -- https://github.com/petertriho/nvim-scrollbar#customization
  },
  alpha = {
    ... -- https://github.com/goolord/alpha-nvim#configuration
  },
  reader = {
    zen_mode = false,
    ... -- https://github.com/Sang-it/reader.nvim
  },

  statusline = { refresh_interval_ms = 60000 },
  motion = { speed = 0.5, duration_ms = 60000, frames_per_second = 8 },
  prose = { filetypes = { 'text', 'markdown', 'mail', 'gitcommit' } },
  system = {
    actions = {
      { key = 'u', desc = '[u]pdate', command = { 'cosmos', 'update' }, hold = true },
      { key = 'g', desc = 'Up[g]rade', command = { 'cosmos', 'upgrade' }, hold = true },
      { key = 'c', desc = '[c]onfig', command = { 'cosmos', 'config' } },
      { key = 'a', desc = '[a]pply config', command = { 'cosmos', 'apply' }, hold = true },
      { key = 'v', desc = '[v]ersion', command = { 'cosmos', 'version' }, hold = true },
      { key = 'w', desc = '[w]i-Fi', command = { 'nmtui' } },
      { key = 'm', desc = 'Audio [m]ixer', command = { 'alsamixer' } },
      { key = 's', desc = '[s]hutdown', command = { 'cosmos', 'shutdown' } },
      { key = 'r', desc = '[r]eboot', command = { 'cosmos', 'reboot' } },
    },
  },
  codex = { command = { 'codex' }, width_fraction = 0.4 },
  ui = { yank_highlight = { higroup = 'IncSearch', timeout = 200 } },
}
```
