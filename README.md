<div align="center">

yap
===

[![Latest release][release badge]][releases]
[![AUR: yap-bin][aur badge]][aur]
[![Built with Go][go badge]][go]
[![License: GPL-3.0][license badge]][license]

**Y**et **A**nother **P**ackage-frontend: plain-English commands for [yay](https://github.com/Jguer/yay),
the popular AUR helper for Arch Linux. Type `yap install` instead of `yay -S`.

```console
$ yap install firefox
```

</div>

## Why yap?

`pacman` and `yay` are powerful, but their flags (`-Syu`, `-Rns`, `-Qm`…) are hard to remember. yap
gives every common task a verb and hands the real work to `yay`.

- **Readable.** `yap remove`, `yap search`, `yap list aur`: the command says what it does.
- **Transparent.** Every command is passed straight to `yay`, so you keep its interactive prompts,
  colours and behaviour.
- **Safe.** No clever internal logic, just simple argument mapping. Flags that would turn a command
  into a different operation (e.g. `yap info -R pkg`) are rejected, so each command only does what
  its name says.

## Commands

| Command | Runs | Description |
| :--- | :--- | :--- |
| `yap update` | `yay -Syu` | Update all packages (repos and AUR) |
| `yap install <pkg>` | `yay -S <pkg>` | Install packages |
| `yap remove <pkg>` | `yay -Rs <pkg>` | Remove packages and unneeded dependencies (modified config files are kept as `.pacsave`) |
| `yap purge <pkg>` | `yay -Rns <pkg>` | Like `remove`, but without keeping `.pacsave` backups (files in `~` are never touched) |
| `yap search <query>` | `yay -Ss <query>` | Search for packages |
| `yap info <pkg>` | `yay -Si <pkg>` | Show package info from the repositories or AUR |
| `yap info --local <pkg>` | `yay -Qi <pkg>` | Show info for an installed package |
| `yap clean` | `yay -Sc` | Clean the package cache |
| `yap autoremove` | `yay -Yc` | Remove unneeded dependencies |
| `yap list` / `yap list all` | `yay -Q` | List all installed packages |
| `yap list explicit` | `yay -Qe` | List explicitly installed packages |
| `yap list native` | `yay -Qn` | List native repository packages |
| `yap list aur` | `yay -Qm` | List AUR packages |
| `yap version` | | Show the yap version |

Extra options such as `--needed` or `--noconfirm` are passed straight through to `yay`. Arguments
after `--` are passed through untouched.

## Install

**AUR (Arch Linux)**

```bash
yay -S yap-bin
```

> [!NOTE]
> `yap-bin` conflicts with the unrelated [`yap`](https://aur.archlinux.org/packages/yap) package
> (YAP Prolog), since both install `/usr/bin/yap`.

**From source**

```bash
git clone https://github.com/michaelmassoni/yap.git
cd yap
make build
sudo install -Dm755 yap /usr/local/bin/yap
```

## Good to know

- **Dry run.** Add `--dry-run` to any command to print the `yay` command without running it:

  ```console
  $ yap install firefox --dry-run
  yay -S firefox
  ```

- **Shell completion** for fish, bash and zsh:

  ```bash
  yap completion fish > ~/.config/fish/completions/yap.fish
  yap completion bash > ~/.local/share/bash-completion/completions/yap
  yap completion zsh > "${fpath[1]}/_yap"   # any directory in your $fpath
  ```

- **Verifiable releases.** Release binaries are built by GitHub Actions from the tagged source. Each
  release includes a `SHA256SUMS` file and a signed build provenance attestation:

  ```bash
  sha256sum -c --ignore-missing SHA256SUMS
  gh attestation verify yap_x86_64 --repo michaelmassoni/yap
  ```

## Contributing

Bug reports and ideas are welcome in [Issues](../../issues).

```bash
make test        # go vet + unit tests
make build       # build ./yap for this machine
make build-all   # cross-compile release binaries into bin/
```

**Releasing:** push a `v*` tag and the [release workflow](.github/workflows/release.yml) tests,
builds all architectures, generates checksums and provenance, and publishes the GitHub release:

```bash
git tag v1.1.0 && git push origin v1.1.0
```

Then update the [`yap-bin`][aur] PKGBUILD with the new version and the checksums from `SHA256SUMS`.

## License

[GPL-3.0](LICENSE). yay is a separate project with its own license.

[release badge]: https://img.shields.io/github/v/release/michaelmassoni/yap?style=for-the-badge&color=1793D1
[releases]: https://github.com/michaelmassoni/yap/releases
[aur badge]: https://img.shields.io/aur/version/yap-bin?style=for-the-badge&logo=archlinux&logoColor=white&label=AUR&color=1793D1
[aur]: https://aur.archlinux.org/packages/yap-bin
[go badge]: https://img.shields.io/badge/Built%20with-Go-00ADD8?style=for-the-badge&logo=go&logoColor=white
[go]: https://go.dev/
[license badge]: https://img.shields.io/badge/License-GPL--3.0-blue.svg?style=for-the-badge
[license]: LICENSE
