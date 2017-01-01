# Contributed scripts

Various contributed helper scripts are provided with Autobuild3, and here below
is a brief description of all the scripts currently available.

## autobuild-2to3

Converts old autobuild (autobuild2) configurations to the new autobuild3 format.

Usage: `autobuild-2to3`

Used outside of `autobuild/` directory.

## autobuild-aoscarchive

Arranges built packages, along with an archive of autobuild configurations into
the standard AOSC repository format. This is used as the default archiving
backend.

Usage: set `ABARCHIVE=autobuild-aosc-archive` in `autobuild/defines`.
