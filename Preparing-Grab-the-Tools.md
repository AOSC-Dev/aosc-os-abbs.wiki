# Grab the tools

The two basic tools needed when packaging for AOSC OS is Autobuild3 and ABBS (AutoBuild Build Service).

## Autobuild3

Autobuild3 is a distribution-neutral packaging toolkit, that takes care of everything from preparing the source code, building the source code, and packaging the resulting binaries. Autobuild3 currently supports DPKG and RPM (.specs), and a planned Pacman/Makepkg (PKGBUILD) backend.

More will be discussed in the [Autobuild3](https://github.com/AOSC-Dev/aosc-os-abbs/wiki/Autobuild3) chapter.

## ABBS

ABBS is an upper strcture of Autobuild3, providing a way to manage Autobuild3 packaging configurations and manifests in a tree-like manner. ABBS uses `spec` file to define package versions and source code locations (tarballs, binaries, Git/SVN/BZR/Mecurial checkouts, etc.).

ABBS provides a way for AOSC OS, and other Linux distributions to build and manage third-party software packages.

**ABBS is still a very early work and contains a large amount of annoyances.**
