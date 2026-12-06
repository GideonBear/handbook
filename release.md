## Breaking changes

1. Edit (push a new commit to) the release-plz PR, in which you, for each breaking change, elaborate on the change and
   provide a clear migration option.

## glibc

```md
This release upgrades the Ubuntu version used to build the binaries from 22.04 to 24.04, as GitHub is retiring the ubuntu-22.04 runners.
This means the `x86_64-unknown-linux-gnu` and `amd64.deb` release assets now require **glibc 2.38 or newer**.
(They previously required glibc 2.34 or newer).

These distros can no longer run the GNU builds:
* Ubuntu 22.04 and derivatives such as Linux Mint 21.x
* Debian 12 (bookworm), including Raspberry Pi OS bookworm
* RHEL / AlmaLinux / Rocky Linux 9

What you can do if you are on one of these distributions:
* Upgrade your distribution
* Switch to the `-linux-musl` build (Topgrade's self-update will keep you on the musl build)
* Build Topgrade from source
```

- [ ] Make sure the cargo-deb dependency on `libc6` is correct
- [ ] Change the deb-get supported versions

## MSRV

```md
Topgrade v17.0.0 bumps the MSRV (minimum supported Rust version) from 1.84.1 to 1.88.0. This is not a breaking changes for users.

If the bumped MSRV hinders you in using or packaging Topgrade, please let us know by opening an issue!
```

- [ ] [OpenBSD](https://www.openbsdhandbook.com/package-search/?q=rust&branch=release)
- [ ] RHEL
- [ ] Repology check all
