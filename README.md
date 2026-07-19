[English](README.md) | [한국어](README.ko.md)

# Windows Hello IR Camera → Linux Face Login (Howdy) Guide

A field-tested guide to using a laptop's built-in **Windows Hello–compatible IR camera** as a
Linux authentication factor via [Howdy](https://github.com/boltgolt/howdy), including every
non-obvious gotcha encountered while doing this on a bleeding-edge Ubuntu release where the
official PPA wasn't available yet and a from-source build was required.

This is not a Howdy tutorial rehash — it's the accumulated debugging knowledge from a real,
messy setup session: dependency gaps in the official build instructions, silent PAM
misconfigurations, and two separate "it looks broken but isn't" traps in `sudo`/`su`.

## Is this for you?

You have a laptop marketed with "Windows Hello face authentication," and you want that same
IR camera to authenticate you on Linux — for `sudo`, `su`, and/or the login/lock screen.

**Check hardware compatibility first.** Howdy (and its dependency stack) only works with
cameras exposed through the standard V4L2 kernel interface (i.e. plain USB UVC devices). Many
recent laptops instead use an **Intel IPU6** camera over MIPI CSI, which requires a proprietary
Intel camera HAL + libcamera stack that Howdy does not support yet. If your dark_threshold
adventures go nowhere, this is the first thing to rule out.

```bash
lsusb
sudo dmesg | grep -iE "ipu6|uvcvideo|camera"
```

- If you see **two `uvcvideo` "Found UVC device" lines with the same vendor:product ID** (e.g.
  one at UVC spec 1.10, one at 1.50) — that's the classic signature of a combo color+IR UVC
  camera module. Good sign, keep going.
- If you see **`ipu6` anywhere** in the dmesg output, or no `uvcvideo` lines at all for your
  camera — this guide (and Howdy, currently) won't help you.

Confirm which `/dev/videoN` node is the actual IR stream (not just a metadata node) by pixel
format — IR streams show up as `GREY` (8-bit greyscale), color streams as `YUYV`/`MJPG`:

```bash
sudo apt install v4l-utils
v4l2-ctl --list-devices
for d in 0 1 2 3; do echo "=== /dev/video$d ==="; v4l2-ctl -d /dev/video$d --list-formats-ext; done
```

Modern kernels create a capture node **and** a metadata node per UVC interface, so a two-stream
(color + IR) camera typically shows up as 4 `/dev/videoN` nodes total — 2 of them will report no
formats at all (metadata-only, ignore those).

## Installation

### Try the PPA first

```bash
sudo add-apt-repository ppa:boltgolt/howdy
sudo apt update
sudo apt install howdy
```

This is the easiest path **if it's available for your Ubuntu release**. It's a single-maintainer
PPA, so very new/rolling releases frequently aren't built yet — you'll get a `404 Not Found`
on the `Release` file. That's not a config problem on your end; the PPA maintainer just hasn't
published a build for that suite yet. Remove the broken source before continuing so it doesn't
keep failing every `apt update`:

```bash
sudo add-apt-repository --remove ppa:boltgolt/howdy
```

### Fallback: build from source

The current Howdy repo builds with **Meson**, not the old `install.sh` script some older guides
(including Howdy's own README in a couple of places) still reference.

**Gotcha #1 — the documented `apt-get install` line is missing two packages.** Howdy's own
README lists `meson` and `ninja` as required dependencies in prose, but the copy-paste `apt-get
install` example right below it omits them. Install everything explicitly, and run `update` and
`install` as **separate commands** — chaining them with `&&` means a single transient repo error
in `update` silently skips the entire `install` step, which is exactly what happened here and
cost the most debugging time of anything in this guide:

```bash
sudo apt-get update
sudo apt-get install -y \
  meson ninja-build cmake make build-essential \
  libpam0g-dev libinih-dev libevdev-dev \
  python3-opencv python3-dev libopencv-dev
```

**Gotcha #2 — `python_path` defaults to a path that doesn't exist on modern Debian/Ubuntu.**
The build hardcodes `/usr/bin/python` as its default Python interpreter path, but current
Debian/Ubuntu ship only `/usr/bin/python3` unless you separately install `python-is-python3`.
Rather than installing that system-wide symlink package, override the build option directly:

```bash
cd howdy   # the cloned repo
meson setup build -Dpython_path=/usr/bin/python3
meson compile -C build
sudo meson install -C build
```

`meson compile` can appear to hang for a while during dlib-adjacent steps — that's normal,
just wait.

**Gotcha #3 — meson's default prefix is `/usr/local`, not `/usr` or `/etc`.** Every doc
(Howdy's own README, the ArchWiki page) assumes config lives at `/etc/howdy/config.ini` and the
PAM module at `/lib/<arch>/security/pam_howdy.so`. A plain `meson install` instead puts these
under the `/usr/local` prefix:

- Config: `/usr/local/etc/howdy/config.ini`
- PAM module: `/usr/local/lib/<arch>/security/pam_howdy.so`

Don't assume — check where things actually landed:

```bash
sudo find /usr/local -iname "config.ini" -path "*howdy*"
sudo find /usr/local -iname "pam_howdy.so"
```

The PAM module path matters a lot later (see [PAM integration](#pam-integration) below) — since
it's not in a directory PAM searches by default, you'll need to reference it by full path in
your `/etc/pam.d/*` entries.

### The dlib gap

Howdy's official `.deb` package has a `postinst` script that automatically downloads and
compiles `dlib` after install. **A manual `meson install` does not run this script at all** —
you have to install `dlib` yourself, or `howdy add`/`howdy test` will fail with an import error.
Don't follow the packaging script's approach of building an ancient hardcoded `dlib` release
from source; just use pip, which pulls a current, properly-Python-version-matched release:

```bash
sudo apt install libopenblas-dev
sudo pip3 install dlib --break-system-packages
```

(`--break-system-packages` is needed on any Debian/Ubuntu release with PEP 668 enforcement,
which is the default on anything reasonably current.)

You also need the pretrained model data files, which ship as a separate downloader script
(Howdy's CLI will tell you this explicitly if you skip it):

```bash
cd /usr/local/share/dlib-data   # adjust prefix if yours differs
sudo ./install.sh
```

This just fetches three `.dat.bz2` files from `davisking/dlib-models` (the canonical dlib model
repo) and decompresses them — nothing exotic, safe to run.

## Configuration

Edit `config.ini` at whatever path you found above. Two settings you'll likely need to change
from their defaults:

```ini
[video]
# The IR device node identified above via GREY pixel format
device_path = /dev/video2

# Default (60) rejected every frame on one specific IR camera whose
# "average darkness" measured ~85. Raise until frames stop being rejected;
# add margin above whatever "Average darkness: [...]" value you saw fail.
dark_threshold = 95
```

If `howdy add` reports all frames as too dark, the error message includes the actual measured
darkness value — set `dark_threshold` comfortably above it rather than guessing. If your camera
otherwise seems totally unresponsive (no image at all, not just "too dark"), that's more likely
the IR emitter never being triggered — Linux's generic `uvcvideo` driver doesn't send whatever
vendor-specific control command Windows uses to turn on the illuminator LED on some modules.
There's no universal fix for that; it's hardware/firmware dependent.

## Registration and testing

```bash
sudo howdy add     # registers a face model, prompts for a label
sudo howdy test    # recognition test — no PAM/login involved, safe to retry freely
sudo howdy snapshot # saves a raw camera frame to disk, useful to eyeball what the sensor sees
```

Get `howdy test` reliably succeeding before touching any PAM configuration — it isolates camera
and recognition issues from PAM issues, and there's no risk of anything auth-related breaking
while you iterate here.

## PAM integration

**Read this whole section before editing anything.** The single biggest source of "it's not
working" in this whole setup was PAM service-name splitting: several commands you'd expect to
share one config file actually don't.

### General pattern

For every file below, add this line **immediately above** the `@include common-auth` (or
`auth include su`) line, adjusting the `.so` path to match what you found during installation:

```
auth sufficient /usr/local/lib/x86_64-linux-gnu/security/pam_howdy.so
```

Using `sufficient` (not `required`) is what makes this safe: if the module fails to load, times
out, or doesn't recognize a face, PAM just falls through to the normal password prompt. It does
not lock you out. Full example files, based on stock Debian/Ubuntu `pam.d` configs, are in
[`pam.d-examples/`](pam.d-examples/) in this repo.

### The `sudo` / `sudo-i` trap

`sudo -i` and plain `sudo <command>` use **two different PAM service names** — `sudo-i` and
`sudo` respectively — backed by **two different files**, `/etc/pam.d/sudo-i` and
`/etc/pam.d/sudo`. Editing one has zero effect on the other. If you only test with `sudo -i`
after editing `/etc/pam.d/sudo`, you'll conclude (incorrectly) that nothing works.

You can confirm which service a given invocation used after the fact:

```bash
sudo tail -f /var/log/auth.log
# then in another terminal, run `sudo -i` or `sudo whoami` and watch for
# "pam_unix(sudo-i:session)" vs "pam_unix(sudo:session)"
```

**Edit both files** if you want both invocation styles to work.

### The `su` / `su-l` trap (same shape, less reliable fix)

The same split exists for `su` vs `su -`/`su -l` (`su` vs `su-l` service files). Debian's stock
`/etc/pam.d/su-l` uses `auth include su`, which *should* transitively pull in whatever you add
to `/etc/pam.d/su` — in practice this was unreliable in testing (the module clearly loaded,
confirmed via syslog, but didn't consistently produce a successful login). Adding the `auth
sufficient pam_howdy.so ...` line **directly** to `su-l` as well, rather than relying on
`include`, is more robust. Even with that, `su` overall behaved less reliably than `sudo` in
testing — since most Ubuntu workflows use `sudo` anyway, treating `su` support as
best-effort (it safely falls back to password either way) is a reasonable place to stop.

### GDM (login screen and lock screen)

For GNOME/GDM, `/etc/pam.d/gdm-password` handles **both** the graphical login screen and the
lock-screen unlock dialog in current versions — you don't need a separate file for "unlock."
Confirm your display manager first (don't assume GDM):

```bash
cat /etc/X11/default-display-manager
systemctl status display-manager
```

Other display managers (LightDM, SDDM) use their own service files (`/etc/pam.d/lightdm`,
`/etc/pam.d/sddm`) with a similar structure — same general approach applies.

**Safety practice for this one specifically:** test by locking the screen
(`loginctl lock-session`, or your desktop's lock shortcut), *not* by logging out completely. A
broken lock screen still has password fallback and, worst case, a TTY escape hatch
(`Ctrl+Alt+F3` → log in there → fix the file). A broken full login flow is a more confusing
place to debug from. Keep an existing terminal session open as a safety net while testing any
PAM change, regardless of which file you're editing.

## Debugging technique that actually worked

Two config options make Howdy describe exactly what it's doing, which is far more useful than
guessing from an instant password prompt:

```ini
[core]
detection_notice = true   # prints "Attempting facial authentication" before it tries

[debug]
end_report = true         # prints timing, resolution, and match certainty after every attempt
```

Turn these off again once things work (`false` for both) — the report is genuinely noisy for
daily use.

**If neither message appears at all**, the module likely isn't even being reached — recheck
which PAM service file the specific command you're testing actually uses (see the traps above)
before assuming anything about the camera or recognition logic.

**One more trick**: syslog identity persists across modules within a single PAM stack
evaluation. Howdy's PAM module calls `openlog("pam_howdy", ...)` — if you see a **later**
module's log line (e.g. `pam_unix`) prefixed with the `pam_howdy:` tag in
`/var/log/auth.log`, that's proof `pam_howdy.so` ran earlier in that same process, even if you
never saw any of its own messages on screen. Useful for confirming "did it even load" separately
from "did recognition succeed."

## Security notes

Howdy is a convenience factor, not a security-hardened one — say so explicitly, this isn't
false modesty in the upstream README:

- The recognition model is a **generic dlib face-embedding model**, trained on ordinary
  visible-light photos. Feeding it grayscale IR frames instead of color doesn't make it
  IR-aware; there is no depth or 3D shape verification anywhere in the default pipeline. The
  actual advantages of using the IR sensor at all are (a) it works in the dark, and (b) printed
  photos/screens reflect IR differently than skin, which incidentally makes naive spoofing
  somewhat harder — neither is a deliberate anti-spoofing algorithm.
- Genuine Windows Hello uses a dedicated depth sensor (dot projector) for real 3D liveness
  verification and a hardware-backed secure enclave for matching. Howdy has neither.
  `[rubberstamps]` in `config.ini` (e.g. requiring a head-nod) is the closest thing to a
  liveness check, and it's off by default.
- Keep `sufficient` (never `required`) so password authentication always remains available.
  Never disable your password entirely in favor of this.

## License

MIT — see [LICENSE](LICENSE).
