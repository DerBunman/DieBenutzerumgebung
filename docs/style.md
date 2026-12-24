# Style

## Theming and colors
All components derive their colors from the central `colors` palette in
`roles/desktop/defaults/main.yml`. Keeping the whole desktop consistent
("wie aus einem Guss") is an essential part of the project.

GTK3/4 use `Adwaita-dark` as base with generated palette override CSS; GTK2 uses
a generated minimal `gtkrc`; the icon theme is `Numix`. oomox is no longer
required (see below).

## Fonts
The main font face for __DieBenutzerumgebung__ is __Roboto__ (and Roboto Mono).
__Roboto__ is mainly used in the styles regular and medium.

Addionaly to these fonts is Roboto Mono patched with Nerdfont glyphs available for polybar and powerline and everything else that needs glyphs.

# Current state

| Package | Type  | Comment              | Theme | Colorscheme |
|---------|-------|----------------------|-------|-------------|
| GTK2    | lib   | generated gtkrc      | OK    | OK          |
| GTK3    | lib   | Adwaita-dark + CSS   | OK    | OK          |
| GTK4    | lib   | libadwaita colors    | OK    | OK          |
| icons   | lib   | Numix icon theme     | OK    | OK          |
| polybar | X11   | status bar           | OK    | OK          |
| urxvt   | X11   | the terminal         | -     | OK          |
| rofi    | X11   | the launcher         | OK    | OK          |
| dunst   | X11   | notification daemon  | OK    | OK          |
| gVIM    | GTK3  | VIM GTK3 gui         | OK    | TODO        |
| VIM     | Shell | VIM cli              | OK    | TODO        |
| tmux    | Shell | terminal multiplexer | OK    | TODO        |

# [ooxmox](https://github.com/themix-project/oomox) (legacy, optional)
oomox is no longer packaged in current Debian releases and is not required for
the default theme. The default theme is generated directly from `colors` using
the templates `roles/desktop/templates/gtk-3.0/gtk.css.j2`,
`roles/desktop/templates/gtk-4.0/gtk.css.j2` and
`roles/desktop/templates/gtk-2.0/gtkrc.j2`.

`desktop__install_oomox: false` remains as an opt-in legacy path for users who
install oomox manually and want to keep the old workflow.
