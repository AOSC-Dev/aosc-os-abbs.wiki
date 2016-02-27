# AOSC Cadet Training

## Welcome

Welcome, and here is a brief introduction to AOSC OS packaging using our [Autobuild3](https://github.com/AOSC-Dev/autobuild3) package manager abstraction toolkit, and [ABBS](https://github.com/AOSC-Dev/abbs), or AutoBuild Build Service to maintain Autobuild3 build configurations/manifests in a tree-like manner.

## Table of Content

### introduction

- [Preparing a build environment](Preparing.md)
	- [What is BuildKit?](Preparing-What-is-BuildKit.md)
	- [Getting BuildKit](Preparing-Getting-BuildKit.md)
	- [Deploying BuildKit](Preparing-Getting-BuildKit.md#Deploying)
		- [Chroot](Preparing-Getting-BuildKit.md#Chroot)
		- [systemd-nspawn](Preparing-Getting-BuildKit.md#systemd-nspawn)
		- [Docker](Preparing-Getting-BuildKit.md#Docker)
- [Grab the tools](Preparing-Grab-the-Tools.md)
	- [Autobuild3](Preparing-Grab-the-Tools.md#Autobuild3)
	- [ABBS](Preparing-Grab-the-Tools.md#ABBS)

### Autobuild3

- Specifications
- General structure
	- The "defines" file
	- Preparing the source
	- Building the source
	- Packaging
	- Extra notes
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
