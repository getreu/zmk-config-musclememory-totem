# ZMK keyboard definition

[ZMK Firmware] is an open source keyboard firmware for wireless keyboards.

The keymap `./config/totem.keymap` implements the "muscle memory friendly"
keyboard layout for the 38 keys column-staggered split [TOTEM keyboard].

The layout itself — its layers, home row mods and chords — is specified in
the main article:
[Muscle memory friendly home row mods][article].

The particularities of this ZMK implementation, i.e. where it deviates from
the QMK and Kanata implementations, are explained in the section
[Differences between ZMK, QMK and Kanata implementations][differences].

Prebuilt firmware images (`totem_left.uf2`, `totem_right.uf2`):
[GitHub](https://github.com/getreu/keyboard-firmware-musclememory) |
[GitLab](https://gitlab.com/getreu/keyboard-firmware-musclememory)

[ZMK Firmware]: https://zmk.dev/
[TOTEM keyboard]: https://github.com/GEIGEIGEIST/TOTEM
[article]: https://blog.getreu.net/20250826-muscle-memory-friendly-home-row-mods/
[differences]: https://blog.getreu.net/20250826-muscle-memory-friendly-home-row-mods/#differences-between-zmk-qmk-and-kanata-implementations


## How to build your own

- fork this repo
- `git clone` your repo, to create a local copy on your PC (you can use the [command line](https://www.atlassian.com/git/tutorials) or [github desktop](https://desktop.github.com/))
- adjust the `config/totem.keymap` file (find all the keycodes on [the zmk docs pages](https://zmk.dev/docs/codes/))
- `git push` your repo to your fork
- on the GitHub page of your fork navigate to "Actions"
- scroll down and unzip the `firmware.zip` archive that contains the latest firmware
- connect the left half of the TOTEM to your PC, press reset twice
- the keyboard should now appear as a mass storage device
- drag'n'drop the `totem_left-seeeduino_xiao_ble-zmk.uf2` file from the archive onto the storage device
- repeat this process with the right half and the `totem_right-seeeduino_xiao_ble-zmk.uf2` file.
