# AI connection limit screenshots

PR: https://github.com/t8y2/motty/pull/2311
Source commit: `5fc633233780badb4085f2276c8c0ecc75389a26`
Viva: CI-pinned `0e48832c0f541e955550178018015127b57b24e4`
Captured: 2026-12-04

The PNGs render the actual Motty application using Viva's headless application
renderer on macOS. They are application captures, not mockups. Each capture uses
an isolated MOTTY_DATA_DIR. The picker example uses ten disposable local terminal
sessions renamed Connection 01 through Connection 10; no model is configured.

- settings-default-en.png: English settings, default connection limit 7.
- settings-limit-10-zh.png: Simplified Chinese settings after entering 10.
- selected-10-connections-en.png: Limit 10 and all ten connections checked in the picker.

The application was built with `go build -tags vivahead` and the CI-pinned Viva
checkout via a temporary modfile. Captures use the existing
`tools/headless_drive.py` driver and `shot` command. Viewports are 1440x1100 for
the settings screenshots and 1700x1100 for the selection screenshot, at scale 2.
