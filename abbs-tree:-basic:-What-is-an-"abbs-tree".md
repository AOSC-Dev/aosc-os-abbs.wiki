# What is an "abbs tree"?

An "abbs tree" is a category-based, tree-mapped catalog for packages that are shipped by AOSC OS developers to the official system release. 

## Sectors

An "abbs tree" is divided into two major sectors, ```base``` and ```extra```.

- ```base``` contains basic system user/administrative utilities/libraries/development-kit for AOSC OS. ```base``` contains packages like ```apt```, ```dpkg```, and ```coreutils```;
- ```extra``` contains, well, basically everything else, from development tools to your multimedia or gaming packages, everything that is not essential to a "base system";

### Core

AOSC OS Core is not included in the "abbs tree", instead, it is managed in a different repository [https://github.com/AOSC-Dev/aosc-os-core](aosc-os-core), maintained in a single branch for near-absolute uniform for different ports and branches, or even derivatives of AOSC OS.

## Sections

In the two major sectors, various sections (yes, sectors are not sections) that further categorizes different packages are listed in the tree. Here's some examples.

- ```base-utils``` contains basic utilities for the "base system";
- ```extra-android``` contains extra tools for android development;
- ```extra-gnome``` contains everything from and for the GNOME desktop environment, while belonging to the ```extra``` sector, because it is not a part of the "base system";

### What if my package does not merely fit in any of the sections?

Simply leave a message in the [https://github.com/AOSC-Dev/aosc-os-abbs/issues](Issue) section, and we will talk (like a mafia group).