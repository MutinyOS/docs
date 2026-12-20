# MutinyOS

MutinyOS is an independent Linux distribution, not a derivative or a remaster of
another one. The kernel, busybox and dash are compiled on the host as static
musl binaries and packed into an initramfs that boots to a shell. Everything
past that floor is fetched over the network by `pkg`.

## The seven repositories

| repo     | what it does                                                   | what it produces                                                     |
| -------- | -------------------------------------------------------------- | -------------------------------------------------------------------- |
| `core`   | builds the three binaries the image is made of, on the host    | `core/out/vmlinuz`, `core/out/busybox`, `core/out/dash`              |
| `base`   | the file tree that makes this MutinyOS, not busybox on a kernel | no artifacts; `base/make` copies `etc/` and `bin/` to `$MUTINY_ROOT` |
| `pkg`    | the package manager: fetch from the network, install, remove   | `bin/pkg` and `lib/pkg/*`, which land in the image as `/usr/bin/pkg` |
| `repo`   | the recipes `pkg` reads, data and no logic                     | `core/<name>/{version,sources,depends}`, copied in at `/var/repo`    |
| `live`   | turns the pieces into something bootable                       | `live/out/initramfs.cpio.gz` and `live/out/disk.img`                |
| `docker` | an alpine image with qemu in it, to boot MutinyOS without qemu | a docker image named `mutiny`; it builds nothing of the distribution |
| `docs`   | this write up                                                  | the pages listed at the end of this file                             |

No repo sources another repo's scripts. They meet on disk through three
environment variables: `MUTINY_ROOT` is the rootfs being assembled,
`MUTINY_REPO` is a `repo` checkout, `MUTINY_BUILD` is scratch space for
downloads.

## Requirements

A Linux host with:

- `gcc`, `make`, `bc`, `flex`, `bison`, `perl`, `xz`, `wget`, `curl`,
  `musl-gcc`, `qemu-system-x86_64`

Three more that the scripts call: `live/make` packs with `cpio` and `gzip`,
`core/mk/busybox` unpacks a `.tar.bz2`, and `live/run-disk` calls `qemu-img`.
`curl` is not used by the build itself; it is how a recipe url is checked for a
plain http 200 before it goes into a `sources` file.

Roughly 2 GB of free disk. `.build/` holds the three source tarballs, the
unpacked trees and the rootfs staging directory, and measured 2.1 GB on the
build host. `live/out/disk.img` adds 256M on top of that.

One warning that costs time if it is missed: musl dynamic binaries do not run on
the build host. A `musl-gcc` build without `-static` dies at load with
`/usr/lib/libc.so: invalid ELF header`, because the host loader looks in the
wrong place. Every build here is `-static`, and a dynamic binary in `core/out/`
is a bug.

## Build it

```
cd core && ./build all
cd ../live && ./make && ./run
```

### step 1, `core`

`./build` is a dispatcher over `mk/kernel`, `mk/busybox` and `mk/dash`, and
`all` runs the three in that order, saying which one it is on. Sources are
fetched into `.build/` and the artifacts land in `core/out/`. Each script skips
when its artifact is already there, so a second run prints `nothing to do` and
rebuilds nothing. `./build clean` removes `core/out` and the unpacked source
directories but keeps the tarballs, since they are slow to get.

The downloads show a progress bar. The kernel tarball is 162708736 bytes, so
it is worth watching rather than staring at a blank terminal. Each download
goes to a `.part` file and is checked against the size upstream says it should
be before it is moved into place.

What step 1 produces, measured:

| artifact           | size    | what it is                                          |
| ------------------ | ------- | --------------------------------------------------- |
| `core/out/vmlinuz` | 1790976 | bzImage, linux 7.3.9, 64-bit, no modules            |
| `core/out/busybox` | 1075080 | static, 354 applets, and no shell applet among them |
| `core/out/dash`    | 194520  | static musl, and this is `/bin/sh`                  |

The kernel is built with the host `gcc`, not `musl-gcc`, since it has its own
libc. It is configured from `make tinyconfig` plus the options a boot needs,
with `CONFIG_MODULES` off. This is the long pole of the project: a tinyconfig
kernel is still a real build.

busybox 1.38.0 and dash 0.5.13.6 are built with `CC=musl-gcc`. busybox has ash,
hush and every other shell compiled out, so no applet in the image answers to
`sh`; dash owns that name. dash is autotools, so it is
`CC=musl-gcc ./configure --enable-static --prefix=/usr`, then `make`, then
`strip`.

### step 2, `live`

`live/make` wipes and rebuilds `.build/rootfs`, calls `base/make` itself, copies
in the two binaries, makes `/bin/sh` a symlink to dash and `/sbin/init` a
symlink to busybox, links one symlink per applet that `busybox --list` reports,
copies `pkg` and the recipes, writes `/root/.profile`, the udhcpc lease script
and `/init`, and then packs with `find . | cpio -o -H newc | gzip -9` from
inside the rootfs.

What step 2 produces, measured:

| artifact                     | size   | what it is                |
| ---------------------------- | ------ | ------------------------- |
| `live/out/initramfs.cpio.gz` | 773922 | gzipped cpio, 415 entries |

Running `base/make` by hand first is optional. `live/make` calls it, so doing it
separately is only a way to look at the tree before it gets packed.

## Run it

`./run` is qemu with `-kernel core/out/vmlinuz`, `-initrd
live/out/initramfs.cpio.gz`, `-append "console=ttyS0 quiet"`, `-m 512M` and
`-nographic`. It adds `-enable-kvm` when `/dev/kvm` is readable.

The boot is quiet, so what you get is the banner from `/etc/issue` and a dash
prompt on the serial console. The banner is tux drawn in white and red with a
yellow beak, then the system information:

```
Run /init as init process

                              ██▄▄
                              ██████▄▄
                              ██▀▀▀▀
                              ██
          ████████████████████████████         .--.
          ████████████████████████████        |o_o |
          ██████    ████████    ██████        |:_/ |
          ██████    ████████    ██████       //   \ @
          ██████    ████████    ██████      (|     | )
          ██████    ████████    ██████     /'\_   _/`\
============================================\___)=(___/====
~                                                         ~
~                   Welcome to MutinyOS                   ~
~                                                         ~
============================================================

  TTY: console
  Time: Sun Dec 20 06:07:51 UTC 2026
  Kernel version: 7.3.9

mutinyos 0.1
# ls /
bin   dev   etc   init  proc  root  run   sbin  sys   tmp   usr   var
```

There is no switch_root and no pivot on a live boot. The initramfs is the
rootfs, unpacked into a tmpfs, and `/init` mounts proc, sysfs and devtmpfs and
then execs `/sbin/init`.

Quit qemu with `ctrl-a x`.

The alternative path is `cd docker && ./run`, which builds an alpine image with
qemu in it if it is missing and mounts the two artifacts in read only. There is
no kvm inside a container, so that is tcg emulation, and the console is the same
serial console.

## Operate it

### bring up the network

Nothing configures the network at boot, so `eth0` comes up `DOWN` and has to be
brought up by hand:

```
ip link set eth0 up
udhcpc -i eth0 -n -q
```

What that printed on the build host:

```
udhcpc: lease of 10.0.2.15 obtained from 10.0.2.2
# ip route
default via 10.0.2.2 dev eth0
```

The default route and `/etc/resolv.conf` are written by
`/usr/share/udhcpc/default.script`, which `live/make` puts in the image. Without
that script busybox udhcpc takes an address and applies no route, and every
fetch then fails with `Network unreachable`.

### use pkg

`pkg` reads `/var/repo`, which is the `repo` tree copied into the image. The
variables it needs come from two places. `/etc/rc.init` exports `PATH`,
`MUTINY_REPO`, `MUTINY_ROOT` and `MUTINY_BUILD` and init passes them on to the
shell it respawns. `/root/.profile` sets the same four plus `PS1`, and dash
reads it because inittab starts a login shell with `::respawn:-/bin/sh -l` and
`/init` exports `HOME=/root` before it execs init.

```
pkg install <name>
pkg remove <name>
pkg list
pkg search <word>
pkg fetch <name>
```

What that printed inside the booted image:

```
# pkg install dash
dash installed, 2864k
# pkg list
dash
# pkg remove dash
dash removed
```

A plain http fetch with the busybox `wget` inside the image was also checked
against the host copy of the same tarball: 261553 bytes, identical byte for
byte.

`MUTINY_BUILD` defaults to `/tmp/mutiny-build`, and `/tmp` is a tmpfs on both
the live and the installed system, so on the installed system point
`MUTINY_BUILD` at a directory that is really on the disk.

### install to disk

```
cd live && ./run-disk
```

That is `run` plus a blank 256M raw disk attached with `if=virtio`, so the guest
sees `/dev/vda`. It creates `live/out/disk.img` if it is not there yet. From
the live shell:

```
mutiny-install /dev/vda
```

It prints `this wipes /dev/vda`, asks `sure? [y/n]`, makes one ext2 filesystem
on the device, mounts it, copies the tree across, syncs and unmounts. It ends
with `done, boot it with root=/dev/vda rw and no initrd`. Then power off and:

```
./run-installed
```

## Persistence

Live boot is ram only. The initramfs is unpacked into a tmpfs, the root is never
written back, and the boot medium is read only, so nothing survives a reboot.

Persistence is done by installing, not by a union mount. There is no overlayfs
and no extra kernel config for one. `mutiny-install` takes a whole device, makes
one ext2 filesystem on it, mounts it at `/tmp/mutiny-install` and copies `bin`,
`sbin`, `etc`, `root`, `usr`, `var`, `home` and `tmp` onto it, then makes empty
`proc`, `sys` and `dev` directories. The copy list is explicit on purpose,
because a blind `cp -a /` would walk into `/proc` and `/dev`.

`live/run-installed` boots that device with `-kernel` and
`-append "root=/dev/vda rw console=ttyS0 quiet"` and no initrd, so the kernel
mounts the real root and runs `/sbin/init` off the disk. It is the same code
path as the live boot, which is the point.

To verify it, boot the installed system, write a file, power off, boot it again
and read the file back:

```
# mount | head -1
/dev/root on / type ext2 (rw,relatime,errors=continue)
# cat /persist.txt
PERSIST-TEST
# cat /second.txt
NEW-FILE-AFTER-REBOOT
```

That was run across three boots of the same disk image. A file written before
installing survived, and a file written on the installed system survived the
next two reboots.

## What does not work yet

- **No bootloader.** Neither syslinux nor grub is on the host, so `live/mkiso`
  is written but has never been run. There is no burnable iso and no bare disk
  that boots on real hardware. The demo boots the kernel directly with
  `qemu -kernel`, and the installed disk the same way.
- **http only.** A static busybox `wget` has no tls and there is no openssl in
  the image, so `pkg` reaches only mirrors that still serve plain http.
  cdn.kernel.org and busybox.net both answer 301 to https, so the recipes use
  `distcache.freebsd.org` for busybox and `mirrors.edge.kernel.org` for the
  kernel. The host build is unaffected, since host `wget` follows the redirect.
- **No locales, no NSS.** musl has neither, and the image has no use for them.
- **No compiler in the image.** Nothing is compiled on the booted system.

Three smaller gaps, stated so they are not a surprise later. Only the dash
recipe has been installed from inside a booted image; the busybox and linux
recipe urls were checked from the host with `wget` and `curl`, not from the
guest. The recipes carry no checksums yet, although `pkg` already has the sha256
helpers to read one. The kernel has `CONFIG_MODULES` off, so there is no module
tree and no `modprobe`.

## Where to read more

- `build.md` covers the stage by stage build, the installer and the persistence
  check, with the sizes and the boot output.
- `packages.md` covers what a recipe is and what `pkg install` does, step by
  step, including the http constraint.
- `philosophy.md` covers the three philosophies and what each one actually cost.
- `repo/README.md` covers the recipe format and how to add a package.
- `docker/README.md` covers the container path.
