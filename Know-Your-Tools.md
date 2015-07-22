This page will explain the basic functions of both "abbs" and "autobuild" used in the "abbs tree" development.

## Autobuild

### The files

> FYI, we developers call all the configuration files "Autobuild manifests".

#### "defines"

Autobuild uses file-based configuration for each package to be built. Everything that controls the configurations of Autobuild will be put in the ```autobuild``` directory. The basic configuration file is the ```autobuild/defines``` file. Here below is a basic example of the ```autobuild/defines``` file.

```
PKGNAME=bash
PKGSEC=shell
PKGDEP="glibc readline"
PKGDES="Bourne Again SHell"
```

In this example, there are four essential variables used.

- `$PKGNAME` defines the name of the package;
- `$PKGSEC` defines the section of the package;
- `$PKGDEP` defines the dependencies of the package;
- `$PKGDES` defines the description of the package;

The stuff not included in the example are listed below.

**String based**

- `$PKGVER` defines the package version (not included because abbs spes uses $VER in the spec file to define it);
- `$PKGREL` defines the release version, or revision of the package (not included because abbs spes uses $REL in the spec file to define it);
- `$BUILDDEP` defines the extra dependencies used in building the package (you should list everything you need, but not including the compiler, or C libraries);
- `$ABTYPE` defines the type of building used by Autobuild, [RTFSC for more information](https://github.com/AOSC-Dev/autobuild3/tree/master/build);
- `$AUTOTOOLS_AFTER` defines extra parameters to pass to ```./configure```, pre-defined parameters can be found [here](https://github.com/AOSC-Dev/autobuild3/blob/master/etc/autobuild/defaults/offical_builds);
- `$CMAKE_AFTER` defines extra parameters to pass to ```cmake```, pre-defined parameters can be found [here](https://github.com/AOSC-Dev/autobuild3/blob/master/etc/autobuild/defaults/offical_builds);
- `$ABMK` defines extra parameters to pass onto ```make```;

**Boolean based**

Autobuild's *Boolean* is `([TtYy1]|true|yes)` and `([FfNn0]|false|no)`. This is defined in `base::bool($1)`, which is used for reading user input. A stricter Boolean consisting of C-style numerics and lowercase-only `true`, `false`, `yes`, `no` is more recommended.

Note that the internally-used bash C-expr `(( foo ))` boolean and the `base::bool` is diffferent in handling with numerics that are neither `1` nor `0`. The `base` one will return a value 2 which shows ‘wrong format’ (and therefore we got `false`), and the C-expr one will give a more resonable result. So don't use those without luking.

- `$ABSHADOW` defines whether "shadow build" should be used (building from off the source root);
- `$NOPTYHON{2,3}` defines the Python version **NOT** to build against;
- `$NOSTATIC` defines that whether static objects (.a) should be kept in the package;
- `$NOLIBTOOL` defines that whether libtool archives (.la) should be kept in the package;
- `$NOLTO` defines that whether LTO (link-time optimization) should be used when building;
- `$ABSTRIP` defines that whether ELF files/objects/executable should be stripped when packaging;
- `$USECLANG` defines that whether Clang should be used instead of GCC;

#### Other files/directories in autobuild/

- ```patches``` is a directory that contains all the patches needed to be applied before the build (they will be automatically applied given that all patches are stripped 1 level prior to the source root, and no ```autobuild/patch``` is found);
- ```overrides``` is a directory that contains extra files that need to ship with the package, arranged according to the actual directory tree in the package;
- ```patch``` is a Bash script containing operations that need to be invoked before the build;
- ```build``` is a Bash script used when the source building does not fit in any of the $ABTYPE supported (basically a build script);
- ```beyond``` is a Bash script containing extra steps to be applied after the compilation/build;
- ```conffiles``` is a plain-text list of configuration files in the package that needs to be handled by the package managers supported;

## ABBS

ABBS is a much, much more simple tool to be used on top of Autobuild. With a simple configuration structure, as following.

- ABBS is managed in a tree with specifically **TWO** depths, like ```extra-editors/nano```;
- Within ```extra-editors/nano``` there is a ```spec``` file;
- With the ```spec``` file in the directory, sets the ```autobuild``` directory used by "Autobuild";

### The spec file

The spec file includes information about the version, revision, source of the package to be built. A simple ```spec``` file looks like the one below.

```Bas
VER=4.2.1
SRCTBL="http://pkg-shadow.alioth.debian.org/releases/shadow-$VER.tar.xz"
```

So that ```abbs-build``` will know that you are building a package with version ```4.2.1``` and to fetch the source tarball from the specified ```$SRCTBL``` variable. 

> With that being said, you don't need to specify (or much rather that you shouldn't) ```$PKGVER```, or ```$PKGREL``` in the ```autobuild/defines``` file. Instead, put in your ```$VER``` and ```$REL``` in the ```spec``` file.

#### Limitations

However, ```abbs-build``` assumes that the sub-directory for the source tree will look something like ```shadow-4.2.1```, or ```${PKGNAME}-${VER}```. To work around that, there's solution for two of the scenarios.

- ```$SRCNOSUBDIR``` specifies that the source tarball extracts into the current directory with no specific sub-directory. Or when you need to do a shadow build for, say, a Python package with two different versions.
- ```$SUBDIR``` specifies any sub-directory not  in the ```${PKGNAME}-${VER}``` form.

#### Other forms of source code

- ```$GITSRC``` specifies the Git address for ```git``` to clone from, and ```$GITCO``` specifies the commit/tag to checkout.
- ```$SVNCO``` specifies the SVN address for ```svn``` to clone from, and ```$SVNCO``` specifies the commit to checkout.
- ```$BZRSRC``` specifies the BZR address for ```bzr``` to "branch" from.

### To build a package

When a package is written into a "tree" form, you are now able to build the package. The example below builds the ```shadow``` package from the official "abbs tree".

```
# abbs-build base-admin/shadow
```

Good?