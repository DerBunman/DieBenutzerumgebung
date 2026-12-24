# Rofi

Rofi is configured with the **rasi** format. The old Xresources-based
configuration (`rofi.*` entries in `~/.Xresources`) is no longer used.

The desktop role deploys these managed files:

- `~/.config/rofi/config.rasi` from `roles/desktop/templates/config.rasi.j2`
- `~/.config/rofi/DieBenutzerumgebung.rasi` from
  `roles/desktop/templates/DieBenutzerumgebung.rasi.j2`
- `~/.config/rofi_media_menu.conf` from
  `roles/desktop/templates/rofi_media_menu.conf.j2`

## Migration from Xresources

Old settings map to rasi as follows:

| Old Xresources key                  | New rasi equivalent                         |
|-------------------------------------|---------------------------------------------|
| `rofi.font`                         | `configuration { font: "..."; }`            |
| `rofi.show-icons`                   | `configuration { show-icons: true; }`       |
| `rofi.modi`                         | `configuration { modi: "window,run,drun"; }`|
| `rofi.kb-*`                         | `configuration { kb-*: "..."; }`            |
| `rofi.color-*`, `rofi.bw`, padding  | theme rules in `DieBenutzerumgebung.rasi`   |

A minimal example of the new format:

```rasi
configuration {
    font: "RobotoMono Nerd Font Regular 10";
    show-icons: true;
    modi: "window,run,drun";
    kb-primary-paste: "Control+Shift+v,Shift+Insert";
    kb-secondary-paste: "Control+v,Insert";
    kb-move-word-back: "Alt+b,Control+Left";
    kb-move-word-forward: "Alt+f,Control+Right";
}

@theme "DieBenutzerumgebung"
```

The managed template keeps most options commented out as a reference; edit
`roles/desktop/templates/config.rasi.j2` or the theme template and rerun the
playbook instead of editing the generated files in `~/.config/rofi/`.

## Theme

`DieBenutzerumgebung.rasi` defines the colors and widget styles. The color
values come from `colors` in `roles/desktop/defaults/main.yml`; the managed
header marks the generated files as Ansible-owned.
