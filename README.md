# Base Jumper

A NextUI pak that updates BaseOS and FlipBase over WiFi on:

- Anbernic RG XX devices (`h700`): [BaseOS](https://github.com/pvaibhav/BaseOS)
- the Miyoo Flip (`my355`): [FlipBase](https://github.com/apommel/FlipBase), formerly BaseOS for the Miyoo Flip.

It checks for a newer release, downloads your model's `.bosupd` to the root of the SD card, verifies it against the release's `SHA256SUMS` when there is one, and restarts. The system applies the update at boot and deletes the file.

## Install

Get it from the Pak Store, or download `Base.Jumper.pak.zip` from [Releases](https://github.com/SundownerSport/nextui-base-jumper/releases), unzip it into a folder named `Base Jumper.pak` and copy that folder to `Tools/h700/` or `Tools/my355/` on your SD card.

## Use

Connect to WiFi, then open **Tools > Base Jumper**. Keep the device charged or plugged in while the update installs.

Log: `.userdata/<platform>/logs/Base Jumper.txt`

## Credits

Screens use [minui-presenter](https://github.com/josegonzalez/minui-presenter) (MIT, see `bin/minui-presenter.LICENSE`). The `my355` build comes from [PR #77](https://github.com/josegonzalez/minui-presenter/pull/77), until it is merged upstream.
