# readai.md — context for AI assistants working on this repo

## What this repo is

A documentation-only repo (no code, no build, no tests). It's a debugging writeup of one real
session getting `boltgolt/howdy` (Windows Hello–style facial auth for Linux) working with a
laptop's built-in Windows Hello IR camera, on a very recent/rolling Ubuntu release (codename
`resolute`) where the upstream PPA had no build yet, forcing a from-source Meson build.

If asked to extend or fix this repo, treat it as prose/reference material, not a codebase — the
"correctness" bar is "does this match how Howdy's build/PAM integration actually behaves,"
not "does this compile."

## Structure

- `README.md` — canonical, English. Source of truth.
- `README.ko.md` — Korean mirror. **Keep in sync with README.md** — same section structure,
  same gotchas, same code blocks. Both start with a language-switcher line:
  `[English](README.md) | [한국어](README.ko.md)`.
- `pam.d-examples/` — reference excerpts of `/etc/pam.d/{sudo,sudo-i,su,su-l,gdm-password}`
  showing exactly where the howdy line goes. These are illustrative, not meant to be copied
  verbatim onto a different system without checking the actual local file first (stock pam.d
  content varies by distro/release).
- `LICENSE` — MIT.

## Provenance / how confident to be in each claim

The structural PAM gotchas (this is the valuable part of the repo) are **verified empirically**
against real `/var/log/auth.log` output and real `cat`/`meson install` output during the
session this repo documents:

- `sudo` vs `sudo -i` using separate PAM services (`sudo` vs `sudo-i`) — confirmed via
  `pam_unix(sudo-i:session)` vs `pam_unix(sudo:session)` log lines.
- `su` vs `su -`/`su -l` using separate services (`su` vs `su-l`) — confirmed the same way.
  Note: even after fixing both files, `su` remained less reliable than `sudo` in testing; the
  repo is honest about this rather than claiming a clean fix. Don't "clean up" that caveat into
  a false claim of full reliability if editing this later.
- Meson's default `/usr/local` install prefix, and the exact resulting paths — confirmed via
  actual `meson install -C build` output on that machine.
- The missing `meson`/`ninja` packages in Howdy's own README apt-get example — confirmed by
  reading Howdy's README.md directly (raw.githubusercontent.com/boltgolt/howdy/master/README.md
  at the time of writing) and cross-checking against the prose dependency list two paragraphs
  above the code block, which does list them. This is an upstream doc bug, not something this
  repo invented — worth rechecking if Howdy's README changes.
- The `python_path` default and the dlib-not-installed-by-meson gap — confirmed by reading
  `meson.options` and `debian/postinst` directly from the upstream repo source.

Things stated as **general/hardware-dependent, not universally verified**:
- Whether a given IPU6-based camera truly can't work at all (stated based on Howdy's own
  `meson.build`/community-known limitation, not something this session tested against IPU6
  hardware directly — this session's camera was a plain dual-interface UVC device).
- The IR-illuminator-not-triggering failure mode is offered as the likely explanation for
  "camera produces no image at all," but wasn't the actual root cause hit in this session (the
  actual session's issue was `dark_threshold` being too strict for a working, lit sensor) — flag
  this distinction if editing, don't conflate the two failure modes.

## Environment specifics baked into examples (not universal)

Exact paths shown (`/usr/local/etc/howdy/config.ini`, `/usr/local/lib/x86_64-linux-gnu/security/pam_howdy.so`,
`/dev/video2`, `dark_threshold = 95`) came from one specific machine's `meson install` output and
one specific camera's darkness measurement. They're kept as concrete examples deliberately
(abstract placeholders read worse in a "here's what actually happened" guide), but any reader
following this guide needs to substitute their own discovered paths/values — the README already
says this explicitly in a few places; preserve that framing rather than letting the specific
paths read as prescriptive.

Upstream Howdy repo default branch is `master`, not `main` — relevant if scripting further
`raw.githubusercontent.com` fetches against it.

## If updating this repo

- Update both README.md and README.ko.md together. A change to one without the other is the
  single easiest way for this repo to silently degrade.
- If Howdy's upstream build system changes (e.g., they fix the missing meson/ninja doc bug, or
  change the default prefix, or ship a proper dlib postinst-equivalent for source builds), the
  corresponding "gotcha" section here becomes stale — better to prune it than leave inaccurate
  advice standing.
- No CI, no build to validate — accuracy review means re-reading against current upstream
  Howdy source, not running anything in this repo.
