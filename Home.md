# AOSC Cadet Training

## Welcome

Welcome, and here is a brief introduction to AOSC OS packaging using our [Autobuild3](https://github.com/AOSC-Dev/autobuild3) package manager abstraction toolkit, and [ABBS](https://github.com/AOSC-Dev/abbs), or AutoBuild Build Service to maintain Autobuild3 build configurations/manifests in a tree-like manner.

## Table of Content

### Introduction

- [Preparing a build environment](https://github.com/AOSC-Dev/aosc-os-abbs/wiki/Preparing)
	- [What is BuildKit?](https://github.com/AOSC-Dev/aosc-os-abbs/wiki/Preparing-What-is-BuildKit)
	- [Getting BuildKit](https://github.com/AOSC-Dev/aosc-os-abbs/wiki/Preparing-Getting-BuildKit)
	- [Deploying BuildKit](https://github.com/AOSC-Dev/aosc-os-abbs/wiki/Preparing-Getting-BuildKit#deploying)
		- [Chroot](https://github.com/AOSC-Dev/aosc-os-abbs/wiki/Preparing-Getting-BuildKit#chroot)
		- [systemd-nspawn](https://github.com/AOSC-Dev/aosc-os-abbs/wiki/Preparing-Getting-BuildKit.md#systemd-nspawn)
		- [Docker](https://github.com/AOSC-Dev/aosc-os-abbs/wiki/Preparing-Getting-BuildKit.md#docker)
- [Grab the tools](https://github.com/AOSC-Dev/aosc-os-abbs/wiki/Preparing-Grab-the-Tools)
	- [Autobuild3](https://github.com/AOSC-Dev/aosc-os-abbs/wiki/Preparing-Grab-the-Tools#autobuild3)
	- [ABBS](https://github.com/AOSC-Dev/aosc-os-abbs/wiki/Preparing-Grab-the-Tools#abbs)

### Autobuild3

- [Introduction](https://github.com/AOSC-Dev/aosc-os-abbs/wiki/Autobuild3)
- General structure
	- The "defines" file
	- Build Types
		- Build types?
		- autotools
		- cmake
		- waf
		- plainmake
		- haskell
		- perl
		- python
		- qtproj
		- ruby
	- The "prepare" file
	- The "patches" directory
	- The "patch" file
	- The "build" file
	- The "beyond" file
	- The "overrides" directory
- Architectural manipulation
- Quirks
- Scriptlets
- File filters/manipulators
- Package manager
- Variable dictionary
- Tips and tricks

### ABBS

- Trees?
- Management
	- Planting a tree
	- Building from a tree
	- Maintaining a tree
- The AOSC OS tree
	- Rationale
	- Importance
	- Routines and protocols
	- Contributing
		- Conventions
		- Regulations

### Practices
