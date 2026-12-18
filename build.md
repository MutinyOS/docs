# build

Everything here runs on the host. Nothing is compiled on the booted system.

The repos meet on disk through three environment variables and nothing else:
`MUTINY_ROOT` is the rootfs being assembled, `MUTINY_REPO` is a `repo`
checkout, `MUTINY_BUILD` is scratch space for downloads. No repo sources
another repo's scripts.

Build order is `core` then `base` then `live`. `pkg` and `repo` need no host
toolchain, so they can be done first and in parallel.

## host requirements

`musl-gcc` with musl 1.2.6, `gcc`, `make`, `bc`, `flex`, `bison`, `perl`,
`cpio`, `gzip`, `xz`, `bzip2`, `wget`, `qemu-system-x86_64` and `xorriso`.
One warning that costs time: musl dynamic binaries do not run on this host. A
`musl-gcc` build without `-static` dies at load with
`/usr/lib/libc.so: invalid ELF header`, because the host loader looks in the
wrong place. Every build here is `-static`, and a dynamic binary in `core/out/`
is a bug.

## the three commands

```
cd core && ./build all
cd ../base && MUTINY_ROOT=../.build/rootfs ./make
cd ../live && ./make && ./run
```

### stage 1: core

`./build` is a dispatcher. It takes `kernel`, `busybox`, `dash`, `all` or
`clean`, and each `mk/*` script under it can be run by hand too. The artifacts
land in `core/out/`, which is gitignored, and nothing in this repo touches a
rootfs.

The kernel is linux 7.3.9 from cdn.kernel.org, configured from `make
tinyconfig` plus the options a boot needs, with `CONFIG_MODULES=n`. It builds
with the host `gcc`, not `musl-gcc`, since it has its own libc. This is the
long pole of the project: a tinyconfig kernel is still a real build, and the
host has 12 cores to throw at it.

busybox 1.38.0 and dash are built with `CC=musl-gcc` and `LDFLAGS=-static`.
dash is autotools, so it is `CC=musl-gcc ./configure --enable-static
--prefix=/usr` and then `make`.

The check on stage 1, from the workspace root:

```
ls -l core/out/
file core/out/busybox
file core/out/dash
core/out/busybox --help | head -1
```

`file` has to say statically linked for both binaries. If it says dynamically
linked, the `-static` did not take and the binary will not run in the image.
The sizes:

- `core/out/vmlinuz`: 1790976 bytes
- `core/out/busybox`: 1075080 bytes, 354 applets, no shell among them
- `core/out/dash`: 194520 bytes

### stage 2: base

`base/make` copies `etc/` and `bin/` into `$MUTINY_ROOT` and refuses to run
without it set, so a stray run cannot write into the host filesystem. No
compilation happens here, it is only files: `inittab`, `rc.init`,
`rc.shutdown`, `fstab`, `passwd`, `group`, `os-release`, `hostname`, `issue`,
`motd`, and `bin/mutiny-install`.

The middle command in the three above is optional. `live/make` wipes the
staging directory and calls `base/make` itself, so running it by hand first is
only a way to look at the tree before it gets packed.

### stage 5: live

`live/make` builds `.build/rootfs` and packs `live/out/initramfs.cpio.gz`. It
copies in the busybox and dash binaries, makes `/bin/sh` a symlink to dash and
`/sbin/init` a symlink to busybox, creates the applet symlinks by hand, copies
`pkg` to `/usr/bin` with its libs in `/usr/lib/pkg`, copies the recipes to
`/var/repo`, creates the empty mount points, writes `/init`, and then packs
with `find . | cpio -o -H newc | gzip -9` from inside the rootfs.

`/init` is four lines and runs before anything is mounted, so it calls the
applets by absolute path and uses dash as the interpreter. busybox ash is
compiled out, so `busybox sh` would not work and must not be the interpreter.

`live/run` is qemu with `-kernel` and `-initrd`, `-append "console=ttyS0
quiet"`, `-m 512M` and `-nographic`. There is no switch_root and no pivot on a
live boot: the initramfs is the rootfs, unpacked into a tmpfs.

The size of the packed image:

- `live/out/initramfs.cpio.gz`: 773922 bytes, 415 entries

## what counts as a boot

A shell prompt on ttyS0, and these working inside it:

```
ls /
cat /etc/os-release
busybox
echo hi
ip link
wget -O- http://gondor.apana.org.au/~herbert/dash/
```

What that actually printed, with `eth0` brought up first:

```
# ls /
bin   dev   etc   init  proc  root  run   sbin  sys   tmp   usr   var

# cat /etc/os-release
NAME="MutinyOS"
ID=mutinyos
ID_LIKE=linux
VERSION="0.1"
PRETTY_NAME="MutinyOS 0.1"
HOME_URL="https://mutinyos.org"

# busybox
BusyBox v1.38.0 (2026-12-19 00:14:38 +06) multi-call binary.
BusyBox is copyrighted by many authors between 1998-2015.

# ip link
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN
2: eth0: <BROADCAST,MULTICAST> mtu 1500 qdisc noop state DOWN
    link/ether 52:54:00:12:34:56 brd ff:ff:ff:ff:ff:ff

# wget -O- http://gondor.apana.org.au/~herbert/dash/
Connecting to gondor.apana.org.au (216.24.177.18:80)
writing to stdout
<html>
<head>
<title>DASH</title>
```

The interface comes up `DOWN` because nothing configures it at boot. Bring it
up by hand, `ip link set eth0 up`, then `udhcpc -i eth0 -n -q`.

If the kernel panics on "no working init", then `/init` is missing, is not
executable, or was left out of the cpio.

## the installer

`live/run-disk` is `run` plus a blank 256M raw disk attached with `if=virtio`,
so the guest sees `/dev/vda`. From the live shell:

```
mutiny-install /dev/vda
```

It asks `sure? [y/n]`, makes one ext2 filesystem on the device, mounts it, and
copies `bin`, `sbin`, `etc`, `root`, `usr`, `var`, `home` and `tmp` onto it.
The copy list is explicit because a blind `cp -a /` would try to copy `/proc`
and `/dev`. It prints `done, boot it with root=/dev/vda rw` at the end.

## the persistence check

Live boot is ram only, so nothing survives a reboot and the boot medium is
read only anyway. Persistence is the installer, not a union mount.

```
cd live && ./run-installed
```

`run-installed` is qemu with `-kernel` and `-append "root=/dev/vda rw
console=ttyS0 quiet"`, no initrd, so the kernel mounts the real root and runs
`/sbin/init` off the disk. The proof is: boot the installed system, create a
file, poweroff, run it again, and the file is still there.

That was run across three boots of the same disk image. A file written in the
live system before installing survived, and files written on the installed
system survived the next two reboots:

```
# mount | head -1
/dev/root on / type ext2 (rw,relatime,errors=continue)

# cat /persist.txt
PERSIST-TEST

# cat /second.txt
NEW-FILE-AFTER-REBOOT
```

On that installed system, `pkg install <name>` from the network is the check
that fetching works. `MUTINY_BUILD` has to be a real writable directory on the
disk there, not the tmpfs.

## what is not built yet

- `live/mkiso` wraps the kernel and the initramfs in a real iso with a
  syslinux boot sector, so it can be burned and booted on hardware. It needs
  syslinux on the host, which is one `pacman -S syslinux` away, and `xorriso`
  is already there for the image itself.
- a bare disk needs a bootloader to boot on real hardware. Neither syslinux
  nor grub is on the host, so the demo boots the disk with `qemu -kernel` plus
  `root=/dev/vda`. That proves persistence without a bootloader. extlinux on
  the installed disk is a later step.

## docker

`docker/run` builds the image if it is missing and then runs it. The image is
alpine plus `qemu-system-x86_64` and nothing else, and the artifacts are
mounted in rather than baked in:

```
docker run --rm -v ../live/out:/mutiny:ro mutiny
```

There is no `-enable-kvm` inside a container, so it is tcg emulation, and
`-nographic` with `console=ttyS0` makes it a live terminal rather than a vnc
window. It builds nothing and it is the convenience path, not the product.
