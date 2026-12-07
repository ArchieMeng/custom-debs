# pdx206 graphics stack build sources

`package_repos` now includes the bot fork of wlroots with the pdx206 M0–M5
dmabuf/zero-copy/acquire-fence build. Existing entries keep bringing the tested
kernel (ArchieMeng/kernel_sony_sm8250), Mesa (ArchieMeng/debian-mesa) and the
pdx206 adaptation package.

Pending before adding to `package_repos`:
- `archie-partner-bot/libhybris`: source branch is pushed, but a release with a
  built arm64 `.deb` is still required.
- `archie-partner-bot/debian-mesa`: source branch is based on the current
  `droidian` branch (`5e2e3e9c`), not the old 25.3.3 baseline; a release is
  required if this fork is to replace the existing ArchieMeng/debian-mesa entry.
  The wlroots release asset version is `0.17.4-1`, which sorts higher than
  Droidian's `0.17.4-1~git…`; this is intentional for the pdx206 channel but
  must be called out before enabling the channel for all users.
- `archie-partner-bot/kernel_sony_sm8250`: the bot fork is created; the local
  kernel branch needs a bounded rebuild/release step before adding it here.

The repository workflow downloads `*.deb` assets from GitHub releases listed in
`package_repos`; only add a repo after its release has the actual deb assets.
