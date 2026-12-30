# CorneDog

42-key wireless Corne, two nice!nano v2 controllers, nice!view displays on both halves. Left is the central half. Firmware and reusable build workflow are pinned to ZMK v0.3.0; update both pins together when upgrading.

## Build and flash

1. Open [Actions](https://github.com/calebbratton/zmk-config-corne/actions), select a successful **Build ZMK firmware** run for the intended commit, and download the `firmware` artifact. Unzip it.
2. Plug the left half into a computer with a USB data cable. Double-tap reset to enter the UF2 bootloader. Copy `corne_left.uf2` to the bootloader drive and wait for it to disappear automatically.
3. Repeat with the right half, using `corne_right.uf2`. Use files from the same build. Do not erase Bluetooth settings unless troubleshooting requires it.
4. Power on both halves and test typing, layer access, Bluetooth and both displays.

## ZMK Studio

Studio is enabled on the left (central) half. Connect that half by USB and use the native app or Chrome/Edge at [zmk.studio](https://zmk.studio/). The native app also supports BLE.

Hold the **middle left thumb key (Raise)** and press:

- **A** — unlock Studio.
- **S** — prefer USB output (use for USB Studio connection).
- **D** — prefer Bluetooth output (use for BLE Studio connection).

These are maintenance shortcuts on the Raise layer only; the base typing layout, number and symbol keys, Enter, Space and modifiers are preserved. Bluetooth profiles remain assigned to the Lower layer (Lower + Esc clears the active host profile; Lower + A/S/D/F/G select profiles 1–5).

The repository keymap is the baseline. Studio stores edits on the keyboard and they can override later flashed keymap changes. Use Studio's Restore Stock Settings when you intentionally want to replace on-device keymap edits with the firmware's default keymap.

If a display is still blank while the keyboard responds after flashing, do not assume a missing display driver. This build uses the official nice!view shield and disables ordinary idle blanking. Check physical connections with power and USB disconnected before manipulating the display, or contact the keyboard vendor.

References: [ZMK Studio](https://v0-3-branch.zmk.dev/docs/features/studio), [stable version pinning](https://v0-3-branch.zmk.dev/blog/2025/06/20/pinned-zmk), [output selection](https://v0-3-branch.zmk.dev/docs/keymaps/behaviors/outputs).
