<p align="center">
  <a href="https://sp-night.github.io">
    <img src="https://raw.githubusercontent.com/sp-night/sp-night.github.io/main/public/logo-noite.svg" width="120" alt="SP Night — the Pico do Jaraguá at dusk, aviation beacon lit, the city's lights at the foot of the range">
  </a>
</p>

<h1 align="center">SP Night for <a href="https://github.com/fish-shell/fish-shell">Fish</a></h1>

<p align="center">
  <strong>The sodium lamp turns the whole city this colour.</strong><br>
  A dark colour scheme with São Paulo as its reference — the sodium street lamp,<br>
  exposed concrete, the free span of the MASP, the drizzle before the rain.
</p>

<p align="center">
  <a href="https://sp-night.github.io"><strong>sp-night.github.io</strong></a>
  &nbsp;·&nbsp;
  <a href="https://sp-night.github.io/palette">palette</a>
  &nbsp;·&nbsp;
  <a href="https://sp-night.github.io/spec">spec</a>
  &nbsp;·&nbsp;
  <a href="https://sp-night.github.io/ports">ports</a>
</p>

---

## The flavours

All three are dark, by decision. The previews below are synthetic — drawn from the
palette itself, so they can never drift from what you install.

### Noite Paulista — `sp_night_noite.theme`

The city at 3am. Blue-violet dark, the sodium lamp burning warm on top.

![Fish themed with SP Night Noite Paulista](assets/preview-noite.svg)

### Garoa — `sp_night_garoa.theme`

The same window, seen through the drizzle. Flat grey — the garoa does not cool
the city down, it washes it out.

![Fish themed with SP Night Garoa](assets/preview-garoa.svg)

### Pico do Jaraguá — `sp_night_jaragua.theme`

The same night, seen from the city's highest point. Near-black surfaces, with
the forest left to the accents — and the red-and-white tower lit at the summit.

![Fish themed with SP Night Pico do Jaraguá](assets/preview-jaragua.svg)

## Install

Grab the flavour you want (or all three):

```sh
mkdir -p ~/.config/fish/themes
curl -Lo ~/.config/fish/themes/sp_night_noite.theme \
  https://raw.githubusercontent.com/sp-night/fish/main/themes/sp_night_noite.theme
```

Then choose it in `~/.config/fish/config.fish`:

```fish
if status is-interactive
    fish_config theme choose sp_night_noite
end
```

To look before you choose:

```fish
fish_config theme show sp_night_noite
```

> [!NOTE]
> If some colours do not change, an older `fish_config theme save` left them in
> universal variables. `set -eU fish_color_command` erases one, and the same
> goes for any other name in the table below.

## What gets themed

| fish variable | Role | Meaning |
|---|---|---|
| `fish_color_command` / `_function` | `syntax.function` | a command that exists is *sereno* |
| `fish_color_error` | `diagnostic.error` | a command that does not is *brasa*, before you press enter |
| `fish_color_builtin` / `_option` | `syntax.builtin` / `syntax.attribute` | what the shell brings, and the flags you pass, in *táxi* |
| `fish_color_keyword` | `syntax.keyword` | `if`, `for` and `end` run along the expressway, in *marginal* |
| `fish_color_quote` / `_escape` | `syntax.string` / `syntax.escape` | strings are *ibira*, and the escapes inside them stand out |
| `fish_color_operator` / `_redirection` | `syntax.operator` | where the output goes |
| `fish_color_autosuggestion` | `ui.fg_muted` | readable, and plainly not typed yet |
| `fish_pager_color_prefix` | `ui.match` | the letters you already typed, in the completion list |
| `fish_pager_color_selected_*` | `ui.fg_bright` / `ui.selection` | the current completion sits on *vidro* |

No hex in this repo was picked by hand. Every value comes from the
[SP Night palette](https://sp-night.github.io/palette) through its role layer,
both published as data:
[`palette.json`](https://sp-night.github.io/palette.json) and
[`roles.json`](https://sp-night.github.io/roles.json). The contrast floors those
colours have to clear are [written down in the spec](https://sp-night.github.io/spec)
and enforced in CI.

## The mapping

[`fish.theme.tmpl`](fish.theme.tmpl) is the full record of which fish variable means which
role — the table above in complete form. The files in
[`themes/`](themes) are what it resolves to, one per flavour.

You never need it to use the theme: the shipped files are plain text and final.
It is here so the mapping survives, and so a retuned palette can be rolled
through this port without anyone re-deciding whether a command exists before you run it.

## License

[MIT](LICENSE)
