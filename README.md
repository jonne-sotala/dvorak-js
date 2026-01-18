# Dvorak JS

Custom dvorak keyboard layout inspired by programmers dvorak and
[ThePrimeagen](https://github.com/ThePrimeagen/keyboards).

## Using on Wayland

1. Copy `dvorak-js` to ~/.config/xkb/symbols
2. Set `dvorak-js` as a the keyboard layout

## Using on TTY

1. Copy `dvorak-js.map` to `/usr/share/kbd/keymaps`
2. Run `sudo localectl set-keymap dvorak-js`

## Using with Fcitx5-hangul

- Use my [patched version](https://github.com/jonne-sotala/fcitx5-hangul-dvorakjs).
