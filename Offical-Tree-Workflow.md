> TL;DR: make all changes away from the "master" branch, or fork it if you need to.

The official tree represents the real-time progress of AOSC OS ports and packaging. Not to say AOSC OS is perfect on package quality, but it is a must for us developers to keep everything neat and tidy.

## Branched work

We are using Git as the VCS for the tree development, so please make good use of the collaborative features of it. **USE THE GOD FORSAKEN BRANCH** when you are trying to make changes to the tree.

If you are not a member of [AOSC-Dev](https://github.com/AOSC-Dev), and you would like to contribute (try your hand on) some new packages or updates/fixes, Do it in the easiest Fork & PR way.

We use a (maybe) simplfied version of The **Git Workflow**:

- The messages should still follow the `module[, module]: changes` syntax, but the 50-72 stuff can be looser. Changes irrevelant to each other should definitely not be in the same commit or even the same working branch.
  - The `module` name should be `pkgname`, not the fully-qualified `category/pkgname`.
- The branching system is still there and quite important, but there are no branches for some versions — we are all going fast. So you will have this:
  - `master` - Well that's master, and people always clone it, so we have to keep it working.
  - `staging` - Main staging area. main branch for the unstable times, and that's what people actually clone now.
  - `new/$pkgname` - Wow a new package.
  - `edit/$pkgname` - Wow such updates. Don't forget to bump the `REL` version.
  - `test/$pkgname` - Sometimes people give weird PRs so we may test them here.

All merges should undergo the quality control terms, which means that at least it should build on your latest BuildKit. It should also be able to merge sucessfully, so you may want to manually merge from master first.

### Merging Hell

We want you to keep the tree neat, so we want you to let `git pull` go with `--rebase=preserve`. The `.gitconfig` already provides an example, and you only need to append it to `.git/config`.

However, you should always keep in mind that you shouldn't be rewriting *our* commits even if there are conflicts in rebasing, or you get a force push, and nobody like that. Just quit what you are doing, and do `git pull --rebase=false`. You can also write a custom function in your shell like:

```Bash
# git pull --rebase=preserve function
gpr(){ git pull --rebase=preserve "$@" || { git rebase --abort; git pull --rebase=false "$@"; }; }
```

## Quality control

There is really no specific rule for quality of the packages, you may simply get your packages in, and **STOP RIGHT THERE**, people from the Core Team will start reading through your changes, and we will handle them properly.

### Guidance?

Yes, there are some experienced packagers here, find anyone from the Core Team.

- Jeff (Mingcong) Bai \<jeffbaichina@gmail.com\>, or @JeffBai on Telegram.
- Icenowy Zheng \<icenowy@members.fsf.org\>, or @Icenowy on Telegram.
- Arthur Wang \<arthur200126@gmail.com\>, or @arthur2e5 on Telegram.
- Tom Bu \<tombu@outlook.com\>, or @azu_nyan on Telegram.

#### Groups to find those people

- "安同开源社区 (AOSC)" on Telegram.
- #aosc at Freenode.

//TODO: Tox?