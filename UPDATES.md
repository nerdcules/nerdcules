# Updates

`nerdcules-update` updates my apps that run on this computer (o-rdp, Snoopy, Ward, Fathom,
sankofa and CodeGraph), Imbizo and Halo, and Tulia on the phone connected over adb, from their own
repositories, and goes back when an update doesn't work out.
`bin/install-update` links it into `~/.local/bin`.

```bash
nerdcules-update                                 # each app: installed, channel, newest
nerdcules-update apply o-rdp                     # install the newest on o-rdp's channel
nerdcules-update rollback o-rdp                  # back to the version before
nerdcules-update install o-rdp v0.2.0-rc.1       # any tag (or main), to test it or go further back
nerdcules-update versions o-rdp                  # the tags published, and the builds kept here
nerdcules-update channel o-rdp prerelease        # stable (default) | prerelease | main
```

Versions are git tags named for [semantic versions](https://semver.org): `v1.2.0` is a release,
`v1.2.0-rc.1` a pre-release of it. The **stable** channel offers releases only; **prerelease**
offers whichever tag is newest, so it moves on from `v1.2.0-rc.1` to `v1.2.0` when that is
tagged; **main** follows every commit. A pre-release published on GitHub is marked as one
(`gh release create v1.2.0-rc.1 --prerelease`), so GitHub's "latest" is never a pre-release.

Nothing runs on its own. What goes online: `git` to each app's own GitHub repository (check,
versions, apply, install), sankofa's and CodeGraph's release downloads from GitHub, Tulia's APKs
through `gh` (its repository is private, so the download needs gh's sign-in), and pacman to your mirrors
when a build or an install needs a package you don't have. How each app installs is in
[apps.json](apps.json):

| Kind | Apps | Update | Rollback |
|---|---|---|---|
| `makepkg` | o-rdp, Snoopy, Ward, Imbizo | clones the repo into `~/.local/share/nerdcules-update/<app>/src`, builds the tag's Arch package with `pkgver` set from the tag (`v0.2.0-rc.1` becomes `0.2.0rc.1`, which pacman puts before `0.2.0`; `main` becomes `0.1.0.r5.gabc1234`), installs it with `sudo pacman -U` | reinstalls the earlier package, kept next to the clone, without building |
| `fathom-update` | Fathom, Halo | the app's own updater (`fathom-update`; Halo's `halo` answers the same commands); its channels are `releases`, `prereleases`, `main` | `fathom-update rollback`, `halo rollback` |
| `release-tarball` | sankofa | downloads the tag's release tarball, unpacks it beside the earlier ones in `~/.local/share/sankofa`, points `current` at it and runs its `install.sh` | points `current` back and runs that version's `install.sh` |
| `adb-apk` | Tulia | downloads the tag's release APK (with `gh release download` for a GitHub repository), keeps it in `~/.local/share/nerdcules-update/<app>/`, and installs it on the phone adb sees (`ANDROID_SERIAL` picks one when there are several) with `adb install -r`, which replaces the app and keeps its data; the phone's `versionName` says what is installed. Releases only, no `main` channel. It never uninstalls: an APK signed with another key than the installed app is refused, and the app is left as it was | reinstalls the kept earlier APK with `adb install -r -d` (a debug build may go back a version), without downloading |
| `install-script` | CodeGraph | downloads the app's own install script at the tag and runs it with the tag (`install.sh --version v1.6.0 --yes --no-vscode`); the app's `VERSION` file (`~/.codegraph/bin/VERSION`) says what is installed | runs the earlier tag's install script again, so it downloads that release again |

sankofa run from a clone of your own (its command a link into a git checkout, as its `./install.sh`
run from the clone leaves it) is left alone: `nerdcules-update` says to `git pull` there instead. o-rdp, Snoopy, Ward and Imbizo
installed with their own `bin/install` are ordinary packages, and an update replaces them.
A package that was renamed lists its earlier names under `formerly` in `apps.json` (Snoopy's
`snoopy`, now `snoopy-phone`; Ward's `ward`, now `nerdcules-ward`, because the AUR has an unrelated
`ward` that yay installed over it). Whatever is installed under an earlier name is offered the
update whatever its version says, since it may not be the app at all.
Fathom always updates the clone it was installed from, as `fathom-update` does; Halo likewise, from the clone its `install.sh` recorded, and an update also restarts the desktop shell to load it.
CodeGraph keeps one version in `~/.codegraph/bin`; its install script stops when an assistant session
is running `codegraph-mcp` from there, so close those sessions first. It does not update the VS Code
extension (`--no-vscode`); re-run CodeGraph's `install.sh --vscode` for that.

A new app joins with an entry in `apps.json` (its repo, its kind, and for `makepkg` its package
name and PKGBUILD folder; for `fathom-update` the command, which answers `check --json`, `apply`, `rollback` and `channel`; for `install-script` the script's URL, its arguments and the VERSION file), and by tagging its releases `vMAJOR.MINOR.PATCH`, pre-releases
`vMAJOR.MINOR.PATCH-rc.N`. Tests: `python3 -m unittest tests.test_update` (real git repos and a
real `makepkg` build of a stand-in package; a stand-in pacman, nothing installed).
