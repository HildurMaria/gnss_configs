# Installing GAMIT/GLOBK 10.71 on Ubuntu 24.04 LTS

## Contents

1. [Overview](#overview)
2. [Prerequisites](#prerequisites)
3. [Fix /bin/csh → tcsh (CRITICAL)](#fix-bincsh--tcsh-critical)
4. [Download GAMIT](#download-gamit)
5. [Symlink ~/gg](#symlink-gg)
6. [Apply the incremental update](#apply-the-incremental-update)
7. [Configure the compiler](#configure-the-compiler)
8. [Build](#build)
9. [EarthScope CLI](#earthscope-cli)
10. [Environment variables](#environment-variables)
11. [Diagnostics: when something crashes](#diagnostics-when-something-crashes)
12. [Known build failures (non-essential)](#known-build-failures-non-essential)
13. [Summary](#summary)

For processing-time configuration (ITRF2020 reference frame, ionosphere corrections, atmospheric pressure loading), see the separate doc: [GAMIT_PROCESSING_CONFIG.md](GAMIT_PROCESSING_CONFIG.md).

## Overview

Stock GAMIT/GLOBK 10.71 will not install cleanly on Ubuntu 24.04. There are two distinct problems and the order in which you fix them matters:

1. **`/bin/csh` is `bsd-csh`** on Ubuntu 24.04 once you install the `csh` package. `bsd-csh` segfaults when running `make_gamit`, presenting as a mysterious crash immediately after the SOFA library builds. Fix: point `/bin/csh` at `/usr/bin/tcsh` via `update-alternatives`.
2. **gfortran 13** (the default) treats Fortran rank mismatches as hard errors, and stock 10.71's `Makefile.config` predates the Linux 6.x kernel series. Fix: use `gfortran-12` everywhere, apply the latest incremental update, and add `-fallow-argument-mismatch -std=legacy` to FFLAGS in every gfortran block.

Once those are sorted, the standard `install_software` script works end-to-end. The per-module manual build workflow that used to be the fallback is no longer needed.

## Prerequisites

```bash
sudo apt install build-essential gfortran-12 gcc g++ make csh tcsh \
    libx11-dev libxaw7-dev libxt-dev systemd-coredump gdb
```

Notes:
- `gfortran-12`, not the default `gfortran` (which is 13 on Ubuntu 24.04).
- `libxaw7-dev` is easy to forget but required for `cview`.
- `systemd-coredump` + `gdb` are not strictly required for the install, but invaluable when diagnosing the next surprise segfault.

## Fix /bin/csh → tcsh (CRITICAL)

Installing the `csh` package on Ubuntu 24.04 brings in `bsd-csh` and points `/bin/csh` at it via `update-alternatives`. `bsd-csh` segfaults on longer GAMIT shell scripts (notably `make_gamit`), so it must be replaced before running the installer.

```bash
sudo update-alternatives --config csh
```

Pick the `/usr/bin/tcsh` option. Verify:

```bash
ls -la /bin/csh
/bin/csh -c 'echo $shell'    # should print /bin/tcsh
```

**If you skip this step**, the install will segfault right after the SOFA library builds, with the only useful diagnostic being `bsd-csh` showing up in `coredumpctl list`. The crash will look like a gfortran/SOFA problem but it is not.

## Download GAMIT

Register with MIT to get your GAMIT download credentials and license (see http://geoweb.mit.edu/gg/ for contact details and current license terms). Then from your chosen install root — example uses `/usr/local/gamit/gamit_10.71/`:

```bash
sudo mkdir -p /usr/local/gamit/gamit_10.71
sudo chown -R $USER:$(id -gn) /usr/local/gamit/gamit_10.71  # adjust to GAMIT user if different
cd /usr/local/gamit/gamit_10.71

curl -k -R -O -u <username>:<password> \
  'https://chandler.mit.edu/gps/source/{com,gamit,help,kf,libraries,tables,test_install}.10.71.tar.gz'
```

Then grab the latest monthly incremental. Replace `YYYYMM01` with the most recent month — MIT publishes a new tarball on the 1st of each month (e.g. `20260501` for May 2026, `20260601` for June 2026). If the current month's hasn't been published yet, walk back one month at a time:

```bash
curl -k -R -O -f -u <username>:<password> \
  'https://chandler.mit.edu/gps/source/incremental_updates.YYYYMM01.tar.gz'
```

The brace-globbing in the first URL relies on curl's URL globbing — keep the URL single-quoted so the shell doesn't expand the braces first.

Then extract just `install_software`:

```bash
tar xfzv com.10.71.tar.gz com/install_software
```

Do **not** extract any other tarballs yourself — `install_software` will do that. If you do, you'll get confused layouts and partial installs.

## Symlink ~/gg

GAMIT convention is that `~/gg` is the install root (either as a directory or a symlink). Mirror the old-server layout:

```bash
ln -s /usr/local/gamit/gamit_10.71 ~/gg
ls -la ~/gg    # should show: gg -> /usr/local/gamit/gamit_10.71
```

If the install user is different from the user running `apt` (sudo), have the sudo user chown the install dir to the GAMIT user — using the right primary group, which on AD/LDAP-managed accounts may not match the username:

```bash
id <gamit-user>                                              # find the actual primary group
sudo chown -R <gamit-user>:<gamit-group> /usr/local/gamit/gamit_10.71
```

## Apply the incremental update

The base 10.71 release predates Ubuntu 24.04 by years. The monthly incremental tarball brings in critical fixes:

- Extends the Linux OSID range (stock supports 0001–5580; the update covers up to 7030, i.e. kernel 7.x).
- Adds `-fallow-argument-mismatch` to gfortran FFLAGS.
- Adds `-fcommon` to gcc CFLAGS.
- Removes the broken `-mcmodel=large` flag.
- Bumps `MAXSAT` 35 → 45.
- Brings updated per-module `Makefile.generic` templates (notably `gamit/solve`).

Extract it — it creates `.new` companion files rather than overwriting:

```bash
cd ~/gg
tar xzvf incremental_updates.YYYYMM01.tar.gz
```

Swap the `.new` files into place:

```bash
# Master compiler config
cp libraries/Makefile.config libraries/Makefile.config.orig
cp libraries/Makefile.config.new libraries/Makefile.config

# Every module-level Makefile.generic that has a .new sibling
find ~/gg -name "Makefile.generic.new" | while read f; do
    orig="${f%.new}"
    cp "$orig" "${orig}.orig"
    cp "$f" "$orig"
done
```

For 10.71 with the 2026 incrementals, the only module with a `.generic.new` is currently `gamit/solve/`. Expect more in future incrementals.

## Configure the compiler

Even after the incremental update, you still have to switch every gfortran block from `gfortran` (= gfortran-13 on Ubuntu 24.04) to `gfortran-12`, and ensure each block's FFLAGS contains `-fallow-argument-mismatch -std=legacy`.

Find all FTN assignments — do not rely on absolute line numbers, they shift between releases:

```bash
grep -n "^FTN" ~/gg/libraries/Makefile.config
```

You'll see roughly four matches inside the Linux OS block — typically three labeled `gfortran` and one labeled `g77`. For each match, locate the surrounding flag block in the file and set:

```
FTN = gfortran-12
FFLAGS = -O3 -Wuninitialized -fno-f2c -ffast-math -fno-automatic -fno-backslash -m64 -fallow-argument-mismatch -std=legacy
```

The `g77` block is critical even though g77 isn't installed: portions of its FFLAGS get inherited into some module Makefiles (the entire `kf/` GLOBK tree among them), and if it doesn't have `-fallow-argument-mismatch -std=legacy`, those modules fail with `Error: Rank mismatch...` at compile time. Apply the same `FTN = gfortran-12` + modern FFLAGS to it too.

The solve module ships its own `Makefile.generic` that overrides the libraries config. After the `.new` swap above it has `-fallow-argument-mismatch` but still lacks `-std=legacy`. Add it:

```bash
sed -i '/^FFLAGS = .*#gftn/ s/$/ -std=legacy/' ~/gg/gamit/solve/Makefile.generic
```

Verify before building:

```bash
grep -n "^FFLAGS" ~/gg/libraries/Makefile.config
# Every active (uncommented) FFLAGS line should include -fallow-argument-mismatch -std=legacy

grep -E "^FFLAGS.*gftn" ~/gg/gamit/solve/Makefile.generic
# Should end with: -fallow-argument-mismatch -std=legacy #gftn
```

`gamit/Makefile.config` and `kf/Makefile.config` are symlinks to `libraries/Makefile.config`, so the libraries edit propagates everywhere.

## Build

Run the installer from the install root (`~/gg`), not from inside `com/`:

```bash
cd ~/gg
ulimit -s unlimited                                          # GAMIT Fortran needs unlimited stack
rm -f libraries/Makefile gamit/Makefile kf/Makefile Makefile  # purge any stale generated Makefiles
com/install_software 2>&1 | tee install.log
```

You can run `com/install_software` directly (no `tcsh` prefix) now that `/bin/csh` is fixed.

Answer the prompts:

- **Continue?** → `y`
- **Install location** → accept default (the cwd, e.g. `/usr/local/gamit/gamit_10.71`)
- **Dimensions** (`maxsit/maxepc/maxatm/maxsat`) → accept defaults, or bump `maxsit` to ≥100 if you process >70 stations per session (Iceland rapidlist is 74)
- **`Makefile.config` paths OK?** → `y` (we already verified)
- **X11 paths** → should auto-detect; `y` to continue
- **Create `~/gg` symlink** → `n` (you already created it)
- **NASA Earthdata account?** → `y`, provide credentials → writes `~/.netrc`
- **EarthScope account?** → `y`, provide credentials
- **Email for anonymous CDDIS/SOPAC FTP** → any plausible email; no registration required, use a role/job address
- **EarthScope CLI installed?** → `n` (install separately, see below; not blocking)

Expected runtime on a modern server: ~10 minutes of compilation.

## EarthScope CLI

EarthScope deprecated anonymous FTP/HTTPS in 2023. Install the `es` CLI for any tooling that may fall back to EarthScope:

```bash
sudo apt install pipx
```

Then as the GAMIT user:

```bash
pipx ensurepath
source ~/.bashrc
pipx install earthscope-cli
es login                                # one-time auth — opens browser or device-code URL
```

On a headless server, copy the device-code URL to your laptop's browser. The "Operation not supported" `gio` line is harmless (no GUI on the server).

## Environment variables

Add to `~/.bashrc` for the GAMIT user:

```bash
export PATH="/usr/local/gamit/gamit_10.71/com:/usr/local/gamit/gamit_10.71/gamit/bin:/usr/local/gamit/gamit_10.71/kf/bin:$PATH"
export HELP_DIR="/usr/local/gamit/gamit_10.71/help"
export INSTITUTE="XXXX"    # your 4-letter institute code; required to match output headers across servers if migrating
ulimit -s unlimited
```

`INSTITUTE` is a 4-letter code embedded in GAMIT/GLOBK output headers. If you're migrating from an existing install, mirror what that server uses (check its `.bashrc` or any recent processing output header) so headers stay consistent across servers.

The `ulimit -s unlimited` line prevents segfaults in Fortran programs that allocate large stack arrays.

Source and verify:

```bash
source ~/.bashrc
which sh_gamit globk sh_glred autcln solve model arc
echo "HELP_DIR=$HELP_DIR  INSTITUTE=$INSTITUTE"
ulimit -s
```

All the `which` paths should resolve under `/usr/local/gamit/gamit_10.71/`.

## Diagnostics: when something crashes

If a build step segfaults and the cause isn't obvious, `systemd-coredump` is the fastest path to the answer:

```bash
coredumpctl list | tail -5
sudo coredumpctl info <PID>      # shows the executable + a short stack trace
sudo coredumpctl gdb  <PID>      # full gdb session if you need a deeper backtrace
```

This is how the `bsd-csh` culprit was identified for the original Ubuntu 24.04 SOFA-stage segfault. If `coredumpctl` is missing, `sudo apt install systemd-coredump` and re-run.

## Known build failures (non-essential)

These two components fail to build but are not needed for standard GAMIT/GLOBK processing:

- **cview** (`gamit/clean`) — interactive observation editor GUI. Fails because it looks for compiler-specific C source files (`csubs_gfortran-12`) that don't exist. Only needed if you want to manually edit observations with a graphical tool.
- **cplotx** (`kf/plot`) — X11 plotting tool. Fails due to multiple-definition linker errors in the x1000 graphics library. GLOBK time series can be plotted with other tools (GMT, matplotlib, plot-gps-timeseries).

The install script will report these as failures but the rest of GAMIT/GLOBK installs and runs correctly.

## Summary

| Issue | Cause | Fix |
|-------|-------|-----|
| Mysterious segfault right after SOFA build | `/bin/csh` → `bsd-csh` on Ubuntu 24.04 | `sudo update-alternatives --config csh` → `/usr/bin/tcsh` |
| `OSID Linux NNNN not found` | Stock 10.71 OS_ID range stops at Linux 5580 | Apply incremental update; `cp libraries/Makefile.config.new libraries/Makefile.config` |
| `Error: Rank mismatch...` in solve/GLOBK | Missing `-fallow-argument-mismatch -std=legacy` | Add to FFLAGS in ALL gfortran blocks (and the g77 block) of `libraries/Makefile.config`; swap `gamit/solve/Makefile.generic.new` and add `-std=legacy` |
| `MAXSAT` too low | Stock value of 35 | Incremental bumps it to 45; sufficient for GPS-only with headroom for multi-GNSS |
| Build crashes from stack overflow | Default 8MB stack | `ulimit -s unlimited` before running install, and add to `.bashrc` for future runs |
| Missing `libxaw7-dev` | Not installed by default | `sudo apt install libxaw7-dev` |
| Can't fetch from EarthScope | Anonymous FTP deprecated 2023 | `pipx install earthscope-cli`, `es login` |
