# The AOSC OS Tree

Packages of AOSC OS are stored in a single repository [aosc-os-abbs](https://github.com/AOSC-Dev/aosc-os-abbs). This is a tree with thousands of package configurations for AOSC OS.

Multiple packagers work on a daily basis to maintain this tree.

## Rationale

For more than three years (from late 2011 to currently season 2 of 2015), AOSC OS has been built with Autobuild - however - without any recording and enforcement of build process. The worst of all, although patches and source modifications are recorded, no source link was provided. And consequently raises skepticism from our users and inside of the development team.

### To amend the issue

With this repository, all packages in AOSC OS will be recorded in the new "abbs tree" model that includes source code specs (that includes download link for the source code, and the versions), and unified configurations for various architectural ports.

## Routines and protocols

Unlike an ABBS tree one may plant for their own packages, the AOSC OS tree is the key of maintaining AOSC OS to ensure that:

- Packages are up to date and ready for users of AOSC to use.
- Packages have a high quality standard.
- Security updates may be provided in a timely manner.

Certain routines and protocols specific to the AOSC OS tree are described here.

### Who can push to the repository

[AOSC-Dev](https://github.com/AOSC-Dev) members with writing access to the  [aosc-os-abbs](https://github.com/AOSC-Dev/aosc-os-abbs) repository. However, third-party contributions are welcome as Pull Requests, as they will be reviewed by developers to the tree, and merged when all criterion are met according to the developers.

### Branches

There are two branches in the repository, the `staging` branch and the `master` branch.

- The `staging` branch contains to-second updates to the tree, where changes were only built but **not tested** of their usabilities. Security updates are also first pushed to this branch.
- The `master` branch contains **built**, and **tested** packages and changes to the packages. Changes must be merged to this branch from `staging` **before** packages are pushed to the community repository - therefore available to AOSC OS users.

### Grabbing the tree

As usual, you will clone the [aosc-os-abbs](https://github.com/AOSC-Dev/aosc-os-abbs) repository with the command below:

```bash
git clone https://github.com/AOSC-Dev/aosc-os-abbs "$ABBS"/repo
```

Where `"$ABBS"` stands for the directory you have set up for ABBS, please refer back to the [ABBS Introduction](https://github.com/AOSC-Dev/aosc-os-abbs/wiki/ABBS) chapter. And you are good to go.

### When committing / submitting a PR

Contributors are expected to use the following format for their commit messages.

`package: description of commit`

Description of commit should include whether the commit consists of:

- A bug fix;
- An update, security updates should be marked as "security update";
- A release version bump;
- An import from the repository;

All commits/PRs must be pushed to `staging` first, any commit/PRs pointing directly at `master` will be discarded or disregarded.

#### What happens next?

Due to limitations of our package submission routine (should be addressed and resolved at AOSCC 2016), all committed changes will be built and uploaded by [Mingcong (Jeff) Bai](https://github.com/MingcongBai).

Nudge him at the IRC channel #aosc (freenode.net), or create an issue if he didn't get his arse moving in two days' time.

## Get in touch

The AOSC OS tree is open for participation, and it is easy to gain your permission to push to the repository. Get in touch with us at our IRC channel #aosc.

Mingcong (Jeff) Bai is currently the most active developer of this repository, call for `JeffBai` or `@JeffBai` to find him; or simply send him an e-mail at `jeffbai@aosc.xyz`.
