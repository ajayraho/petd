# petd 🐣

A tiny virtual pet that lives on a Linux machine. Its mood follows the machine's
**CPU and disk usage**: it gets sleepy when the system is idle, stressed when it's
busy, and sick (and eventually faints) when it's overloaded for too long.

| Sleepy (idle) | Happy |
|---|---|
| ![sleepy](images/sleepy.png) | ![happy](images/happy.png) |

The pet itself is a vehicle. This is a **learning project** about how software is
shipped on Ubuntu/Debian: packaging it as a proper `.deb` and running it as a
hardened **systemd** service. I built it with AI guidance, typing, running and
debugging every step myself.

## How it works

Two programs, split into two packages:

- **`petd`**: the daemon (system service). Every few seconds it measures CPU usage
  (from the counters in `/proc/stat`, sampled twice and compared) and disk usage,
  decides the pet's mood and saves its state to `/var/lib/petd/state.json`.
- **`pet-gui`**: a small borderless, always-on-top window that reads the state and
  shows the pet. Drag to move, right-click to close.

| Mood | When |
|---|---|
| 😴 sleepy | CPU under 5% |
| 😊 happy | normal |
| 😣 stressed | CPU or disk above the warn threshold |
| 🤢 sick | CPU or disk above the sick threshold (health drains) |
| 😵 fainted | health reached 0 |

Settings (pet name, tick interval, thresholds) live in `/etc/petd.conf`.

## Build and install

On Ubuntu/Debian:

```bash
cd petd
sudo apt build-dep ./          # installs debhelper etc. from debian/control
dpkg-buildpackage -us -uc      # .deb files appear in the parent directory
sudo apt install ../petd_*_all.deb ../pet-gui_*_all.deb
```

Then:

```bash
systemctl status petd          # the service is enabled and started on install
journalctl -u petd -f          # watch mood changes
pet-gui &                      # or open "petd Pet" from the app menu
```

Remove with `sudo apt remove petd` (keeps the pet's state and config) or
`sudo apt purge petd` (deletes everything, including `/var/lib/petd`).

## What's in the repo

```
petd/
├── src/petd, src/pet-gui      the two programs (Python, standard library + Tk)
├── petd.conf                  default config → /etc/petd.conf (a conffile)
├── man/                       man pages petd(8), pet-gui(1)
├── data/pet-gui.desktop       app-menu entry
└── debian/                    Debian packaging
    ├── control                source + two binary packages
    ├── changelog              version history (the version comes from here)
    ├── rules                  `dh $@` + a hook to run dh_installsysusers
    ├── petd.service           hardened systemd unit
    ├── petd.sysusers          creates the unprivileged `petd` user
    ├── petd.postrm            deletes /var/lib/petd on purge only
    └── *.install, *.manpages, copyright, source/format
```

## Design notes

- **Runs as an unprivileged `petd` user**, created declaratively via sysusers.d.
- **`StateDirectory=petd`** lets systemd create `/var/lib/petd` with the right owner
  and pass it to the daemon as `$STATE_DIRECTORY`; the code reads paths from
  environment variables, never hard-coded.
- **Sandboxed**: read-only filesystem (`ProtectSystem=strict`), no network, no
  devices, no capabilities, a system-call filter. `systemd-analyze security petd`
  rates it "OK".
- **`Restart=on-failure`**: restarted after a crash, but not after a clean stop.
  The daemon handles SIGTERM, saves state and exits with code 0.
- **Atomic state writes** (write a temp file, then rename), so the GUI never reads
  a half-written file.
- **Config is a conffile**: an admin's edits to `/etc/petd.conf` survive upgrades.

## Things I learned the hard way

- dpkg tracks packages by **version, not content**: rebuilding a fix with the same
  version number doesn't replace an already-unpacked package. Always bump the version.
- debhelper matches files to packages **by name**, so a typo like
  `petd-gui.install` is silently ignored.
- `dh_installsysusers` isn't in the compat 13 sequence. The package built and passed
  lintian but would have failed on every **fresh** install. Only testing a clean
  install (not an upgrade on my own machine) caught it.
- Every line in a control file, including the last, needs a trailing newline.

I also packaged the same app as a **snap** (strict confinement, `core24`) to compare
the two formats; that recipe isn't in this repo.

## License

MIT, see `petd/debian/copyright`.
