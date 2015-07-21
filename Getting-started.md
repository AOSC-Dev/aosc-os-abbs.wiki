Know you should have just sufficient knowledge in both "abbs tree" and "Git" to get started with getting the tools necessary for development in the "abbs tree".

## Environment necessities

You would need a copy of AOSC OS to start your development. You may download a copy of the minimal "BuildKit" release from the repository server.

```Bash
# With the download tool of your choice, the following example uses "wget"
wget http://repo.anthonos.org/os3-releases/01_Beta-2/02_BuildKit/aosc-os-buildkit_dpkg_20150611.tar.xz
# Let's be root.
sudo su
tarballhere="$PWD"
# Create a directory and cd into it.
mkdir -p /aosc-workspace/os3
cd /aosc-workspace/os3
# Unpack the tarball
tar xf "$tarballhere"/aosc-os-buildkit_dpkg_20150611.tar.xz
# Something important
cp /etc/resolv.conf ./etc/
# It's recommended to use systemd-nspawn, here we are running the whole
# init process with -b so we have a nice environment with all the services
systemd-nspawn -bD . # Well, username is root and password is anthon
# If you want to chroot, do some prepearations
for i in dev proc sys; do mount --rbind /"$i" "$i"; done
chroot . /bin/bash -il
```

### Environment checklist (MUST DO)

- Check that your system is fully updated to the newest packages (using apt);
- Check that you are clear that the environment is not the one that you are using on a daily basis;
- Check that you have Git installed in the environment;

## The tools

There are two development tools that you would need for development in-the-tree. 

- [Autobuild](https://github.com/AOSC-Dev/autobuild3): automatic source building tool that uses configuration files/manifests to control the abstraction in build process and package management;
- [ABBS](https://github.com/AOSC-Dev/abbs): a management service for "Autobuild", namely "AutoBuild Build Service", it provides the basic frameworks for tree-based source configuration management, and various other features necessary to "abbs tree" development;

### Getting and installing the tools

The tutorial below supposes that you are in a chroot environment.

#### Autobuild

Firstly, fetch a copy of Autobuild from Git (currently "autobuild3" is the choice for development).

```Bash
# If you find it slow, add --depth=1. If it's still slow, buy a proxy.
git clone https://github.com/AOSC-Dev/autobuild3
```

When you are done, install "autobuild3" with the following commands.

```
# Get into the source tree
cd autobuild3

# Consider checking out to a stable version
# git checkout tags/blahblah

# And install like a boss
./ab3.sh
```

Additionally, configure your copy of "autobuild3" (I used nano but you are welcome to use anything you like...).

```
# nano /usr/lib/autobuild3/etc/autobuild/defaults/pm
```

**EDIT THE "MTER" VARIABLE TO YOUR NAME AND EMAIL ADDRESS, WE NEED SOMEONE TO BLAME WHEN BAD THINGS HAPPEN!!**

#### ABBS

Fetch the "abbs" tool from Git.

```
# Again, consider the depth and proxy stuffs.
# What, branches? You can edit .git/config later.
# Eat the depth apple and call me a snake.
sudo git clone https://github.com/AOSC-Dev/abbs /usr/lib/abbs
```

Configure it.

```
mkdir /etc/abbs
echo /usr/lib/abbs > /etc/abbs/prefix

mkdir -p /var/lib/abbs/{build,tarballs}

ln -sv /usr/lib/abbs/abbs-build /usr/bin/abbs-build
```

## Get the tree

Now you are ready to get the full "abbs tree" from Git.

```
# cd /usr/lib/abbs/
# git clone https://github.com/AOSC-Dev/aosc-os-abbs repo
```

And there you have it. 

Do not use ```--depth``` parameter on the tree as it will prevent you from pulling all the branches.