# AGENTS.md

Personal dotfiles for a Linux desktop (currently GNOME/Ubuntu-based, previously Fedora and Xubuntu).

## Layout

- `kitty/`: kitty terminal config. `~/.config/kitty` is a **symlink** to this folder, so edits here are live.
  - `kitty.conf`: the main config, based on kitty's full commented default file. Custom settings are added near the matching default option or at the bottom of the file.
  - `current-theme.conf`: the theme in use (Atom).
  - `dark-theme.auto.conf`: the theme kitty uses when the OS is in dark mode (Base2Tone Cave Dark).
  - `kitty.conf.bak`: an old backup.
- `xfce4/xfconf/`: Xfce settings from the Xubuntu setup.
- `.themes/`, `.icons/`, `.fonts/`: GTK themes, icon themes and fonts. These aren't symlinked anywhere automatically.

There is no install script; links were made by hand.

## Kitty customizations (bottom of kitty.conf)

- Opacity 0.95, shell `/usr/bin/zsh`.
- `ctrl+shift+t` / `ctrl+shift+enter` / `ctrl+shift+n`: new tab / window / OS window in the current directory.
- `ctrl+shift+s`: `save_as_session --save-only ~/.local/state/kitty/last.kitty-session`.
- `startup_session ${HOME}/.local/state/kitty/last.kitty-session`: kitty reopens the last saved session (tabs, windows, folders) on launch. The session file is kept outside the repo on purpose. Saving happens only when you press the key, not when kitty closes. `kitty --session=none` opens a plain window.

## Working here

- The user's default terminal is **Ptyxis**, not kitty. Editing kitty config while working in Ptyxis is safe. Don't change Ptyxis settings unless asked.
- `startup_session` changes need a full kitty restart; reloading the config doesn't apply them.
- Check kitty options against the installed version (0.45): `kitty +runpy "import inspect,kitty.session as s; ..."` shows the source.
- Commit only when asked. Commit messages look like `kitty: <short change>`.
