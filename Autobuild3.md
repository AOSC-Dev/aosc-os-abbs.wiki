# Autobuild3

Autobuild is a distribution packaging toolkit meant to carry out the following functions:

- Definition, therefore identification of source code
- Preparing and patching of source code
- Building of source code
- Quality control of built binaries
- Packaging of built binaries

Autobuild3 is essentially a set of scripts (`autobuild` is the only command script useful for invoking a build process) that works to automatically carry out the function listed above, and to simplify build configuration (build scripts in another word) using various pre-designed build routines, named `ABTYPE` or Autobuild Build Types. More will be discussed below (extensively).

Autobuild3 is a successor to the original [Autobuild](https://github.com/AOSC-Dev/autobuild) used back in 2013 when AOSC OS was initially rebooted as a independent Linux distribution. Unlike Autobuild being a distribution specific and single backend toolkit, Autobuild3 is distribution neutral and supports various backends:

- DPKG, the most "native" backend of all, using `dpkg-deb` and Autobuild variables to control the generation of DPKG control files, and henceforth building the packages.
- RPM, using Autobuild variables to generate .spec files, and invoking `rpmbuild` to build RPM packages.
- PKGBUILD (coming soon), using Autobuild variables to generate `PKGBUILD` files, using a temporary install root, to provide `makepkg` with a fake binary packaging process.

## Installing and deploying

Autobuild3 is provided in the `autobuild3` package (AOSC OS), and is provided with BuildKit. However it can be obtained as a Git checkout/snapshot or as a release at the [GitHub repository](https://github.com/AOSC-Dev/autobuild3).

### Deploying

As a Git checkout or downloaded source, Autobuild3 can be deployed with executing the following command at the source root, as superuser or root.

`./ab3.sh`

Autobuild3 is installed at `/usr/lib/autobuild3`, and this directory is known to Autobuild3 (and possibly to you) as `"$AB"`.

## General structure

Autobuild3 needs a `autobuild/` directory placed in the source root, which in most cases, is its working directory. For example, when building wget-1.17, one will unpack its source code, get into the `wget-1.17/` directory, and `autobuild/` should be put in the source root.

### The "defines" file

`autobuild/defines` is the core configurations file used by Autobuild3 to read building definitions (obviously) such as package name, version, category/section, dependencies, descriptions, etc. `defines` is meant to be a powerful configuration file, and hence supports an extensive amount of control variables. And they will be described below (essential variables are marked with an asterisk, "\*" at the end of their descriptions).

#### Package information

Here lists the variables that describes general information of the package.

**PKGNAME=** expects a string value that defines the name of the package to be built (an underscore must not be used as part of the name string). *

**PKGVER=** expects a string value that defines the version of the package to be built (an underscore must not be used as part of the version string). *

**PKGSEC=** expects a string value that defines the category/section that the package belongs in, all canonical section names are defined in `"$AB"/sets/section`. A QA (quality assurance) warning will be emitted by Autobuild3 when a non-canonical section is used as the value provided here. *

**PKGDES=** expects a string value containing the description of the package, basic writing convention is advised (capitalize the first letter, for example). *

#### Package dependencies

Here lists the variables that defines several different dependency relationships that will be carried out by the package. It is recommended that you have a good read of the [Debian Policy Manual](https://www.debian.org/doc/debian-policy/index.html) before you start.

**PKGDEP=** expects a string value that defines a list of dependencies of the package, separated with spaces.

**PKGRECOM=** expects a string value that defines a list of recommended (soft dependencies) packages that enhances the functionality of the package, separated with spaces, just like `PKGDEP`.

**PKGBREAK=** expects a string value that defines a list of packages that will be broken (ABI breakage, dependency breakage) by the package or one of its updates, separated with spaces.

**PKGCONFL=** expects a string value that defines a list of packages that conflicts with the package (file conflict is the main usage of this variable), separated with spaces.

**PKGREP=** expects a string value that defines a list of packages that are replaced/obsoleted by the package, separated with spaces.

#### Build-time environment

Here lists variables that serves as options during build-time that may alter build results. Some times they are used to workaround FTBFS (fail to build from source, essential vocabulary, Cadet) situations. Workaround-oriented usage of some of the variables listed below will the discussed in the [Tips and Tricks](https://github.com/AOSC-Dev/aosc-os-abbs/wiki/Autobuild3-Tips-and-Tricks) section.

**AB_FLAGS_PIE=** expects a binary value (0/1) that switches compiler and linker flags needed to build PIE (Position Independent Executables), contributing to a hardened binary build (Defaults to 1 or "on").

**AB_FLAGS_PIC=** expects a binary value (0/1) that switches compiler and linker flags needed to build PIC (Position Independent Code) for both executables and shared objects, contributing to a hardened binary build (Defaults to 1 or "on").

**AB_FLAGS_SSP=** expects a binary value (0/1) that switches compiler flags needed to enable/disable stack smash protection for shared objects and executables, contributing to a hardened binary build (Defaults to 1 or "on").

**AB_FLAGS_FTF=** expects a binary value (0/1) that switches code preprocessor (cpp) to fortify source code before compilation, contributing to a hardened binary build (Defaults to 1 or "on").

**AB_FLAGS_RRO=** expects a binary value (0/1) that switches linker flags needed to link executables and shared objects with read-only relocations, contributing to a hardened binary build (Defaults to 1 or "on").

**AB_FLAGS_RRO=** expects a binary value (0/1) that switches linker flags needed to link executables and shared objects with **full** read-only relocations, contributing to a hardened binary build (Defaults to 1 or "on").

**NOLTO=** expects a binary value (0/1) that switches compiler and linker flags needed to disable/prevent LTO (Link Time Optimization) during build time (Defaults to 1 "on").

**USECLANG=** expects a binary value (0/1) that decides whether to use Clang (part of LLVM) for the build (Defaults to 0 or "off").

**ABSHADOW=** expects a binary value (0/1) that decides whether to perform a "shadow build", or building the source from a separate directory (outside the source root), some sources likes it, some not so much (Defaults to 1 or "on").

**ABCLEAN=** expects a binary value (0/1) that decides whether to perform cleaning before a repeated build (removing packaging root, build directory, source root; defaults to 1 or "on").

**ABTHREADS=** expects a positive integer that defines the threads to be used when building (used by make; defaults to `$(nproc) + 1`, or number of processor cores plus one).

**NOPARALLEL=** expects a binary value (0/1) that decides whether to disable parallel build (equivalent to `ABTHREADS=1`; defaults to 0 or "off").

#### Additional variables

Additional variables can be included inside `autobuild/defines` as well, as this file is basically "sourced" by the Unix Shell (Bash in this case).
