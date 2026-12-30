# Flynt for WezTerm

Warm tones. Zero visual noise. - [Flynt](https://flynt-theme.github.io/flynt) for [WezTerm](https://wezterm.org).

![Flynt dark and light](assets/screenshot.png)

## Install

### 1. Copy theme files

Copy both TOML color schemes into `~/.config/wezterm/colors/` (create the directory if it does not exist):

```sh
mkdir -p ~/.config/wezterm/colors
cp themes/flynt-dark.toml ~/.config/wezterm/colors/
cp themes/flynt-light.toml ~/.config/wezterm/colors/
```

### 2. Set the color scheme

Open `~/.config/wezterm/wezterm.lua` (or `~/.wezterm.lua`) and set `color_scheme`:

```lua
local wezterm = require('wezterm')
local config = wezterm.config_builder()

config.color_scheme = 'Flynt Dark' -- or 'Flynt Light'

return config
```

### Automatic light/dark switching

To follow your OS appearance automatically:

```lua
local wezterm = require('wezterm')
local config = wezterm.config_builder()

local function scheme_for_appearance(appearance)
  if appearance:find('Dark') then
    return 'Flynt Dark'
  else
    return 'Flynt Light'
  end
end

config.color_scheme = scheme_for_appearance(wezterm.gui.get_appearance())

return config
```

## Building from source

Themes are generated from [`theme.toml.tmpl`](theme.toml.tmpl) using [strike](https://github.com/flynt-theme/strike).

```sh
brew tap flynt-theme/tap && brew install strike
strike build theme.toml.tmpl --out themes/
```

## License

MIT - [Flynt Theme](https://github.com/flynt-theme)
