# McCenter
hub for the McSmart apps (McIntyre smart home apps)

# Home hub

One page of widgets for the thermostat and the watering timer, with Pip. Neither board needs new firmware.

## Start it

Double-click `Start Home Hub.cmd` and keep its window open (minimized is fine). Then, on any
device on your home Wi-Fi, open http://hub.local/ (type the `http://`), or the number address the
window shows. This computer has to be on and awake. The boards keep running by themselves without it.

`http://hub.home.local/` is answered too, but Windows does not look up two-part names by itself,
and phones vary.

## People

Everyone signs in with their own thermostat account (Dad, Mom, Blake, Tanner, or anyone added there),
plus the watering page password. Accounts and passwords stay on the thermostat: adding, removing or
resetting someone there applies here at once. The hub never stores passwords.

Each person's widget layout is kept in `data\layouts.json` and follows them to every device they
sign in on. Admins also see a People widget.

## Desktop Pip

- The hub's Pip copies desktop Pip's colour, outfit and background within about 10 seconds. A real
  holiday wins over the picked outfit, and trouble wins over the background. The Live weather
  background is not copied: the hub has no outdoor weather, so it shows its own scenes.
- **Share with Pip** (admins, bottom of the page) makes a key for desktop Pip: Friends > Add a friend,
  address `hub.local`. The key only reads one line of house news. The hub cannot ask the boards by
  itself, so Pip hears news only while someone signed in to both boards has the page open and in view.
- **Stop sharing** erases the key, which is kept in `data\pip-link.json`.

## Its own ESP32 (later)

`HomeHub` holds the same hub as firmware for a spare ESP32-S3. **It has no desktop Pip link, and has not been compiled or tested
yet.** Run `make-web-files.ps1` after any change to `web\` before building it. Do not run it and
this computer's hub at the same time: they use the same name.

## Widgets

- **Edit widgets** moves and hides them. Your layout follows your thermostat account.
- Widgets appear for what is fitted, so the heat pump shows up once it is enabled in the thermostat.
- Turning on heat needs a second tap.
- Pip shows trouble first, then what is running. Outfits come from `buddy\pip-festive.json`.
- Everything else (Wi-Fi, users, emergency shutdown, zone schedules, calibration) is on each
  board's own page, linked at the bottom.

## If a board shows Offline

Check that it has power and is on your Wi-Fi. If its name does not work, start the hub with its
number address, which your router can reserve for it:

    powershell -ExecutionPolicy Bypass -File hub.ps1 -Watering 192.168.0.50

## Safety

- Home Wi-Fi only. It uses plain HTTP, so do not port-forward it.
- Software is not a safety device. The stove still needs its own high-limit switch.

## Test without real equipment

Run `tests\fake-boards.ps1`, then the `hub.ps1` command at the top of that file.
