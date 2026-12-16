# the three philosophies and what they cost

AGENTS.md says MutinyOS follows three philosophies. A philosophy that never
costs anything is decoration, so this file lists what each one forced: what
was given up, and what had to be built to live without it.

## the UNIX principle: do one thing and do it perfectly

The decision: there is exactly one shell, and it is dash.

busybox ships a shell as an applet. It is turned off. `core/config/busybox`
sets `CONFIG_ASH=n`, `CONFIG_SH_IS_NONE=y` and `CONFIG_FEATURE_SH_STANDALONE=n`,
so no applet in the image answers to `sh` and busybox cannot run a script on
its own. What is kept from busybox is the applets: `mount`, `umount`,
`switch_root`, `mke2fs`, `mkfs.ext2`, `dd`, `sync`, `sleep`, `wget`, `ip`,
`udhcpc`, `ifconfig`, `route`, `tar`, `gzip`, `gunzip`, `cpio`, `init`,
`halt`, `poweroff`, `reboot`, and the file utilities `mkdir`, `mknod`, `ln`,
`cp`, `mv`, `rm`, `cat`, `ls`. That is the whole of what busybox contributes.

The cost is that `live/make` creates the applet symlinks by hand, one
`ln -sf busybox` per applet, and that `/init` has to call the applets by
absolute path because it runs before anything is mounted.

The second half of the decision is that dash is the shell everywhere. It is
`/bin/sh` in the initramfs and on the installed system, it is the login shell
in `/etc/passwd`, and it is the rescue shell: boot with `init=/bin/sh` on the
kernel cmdline and you land in the same binary. `/etc/passwd` has two lines,
`root` and `nobody`, and `nobody` gets `/bin/false`. There is no second shell
to fall back to.

## the suckless philosophy: minimal code, minimal complexity

The decision: every binary in the image is static musl, so there is no dynamic
loader at all.

Measured on the host, an empty static `main`:

| libc  | static binary |
| ----- | ------------- |
| musl  | 16 KB         |
| glibc | 856 KB        |

That is a 53x difference, and it is the reason for the choice. A static busybox
against glibc drags in an NSS and locale pile that a distro with no network
user database and no locales does not need. Against musl the whole userspace is
a fraction of the size.

What that decides, one line each:

- no `/lib/ld-musl-x86_64.so.1`, no `ldconfig`, no `LD_LIBRARY_PATH` to get
  wrong. A binary either runs or it was not built for this system.
- no `libc.so` in the image. The initramfs is one binary per command, which is
  also why it stays small enough to unpack into a tmpfs.
- there is no musl recipe in `repo`. musl is already linked into every static
  binary, so the recipe would never be used. `musl-gcc` is a host build tool
  and nothing else.
- the kernel is unaffected. It has its own libc and it only needs to run static
  binaries, which is the default.

The cost, stated plainly: musl has no locale support, no NSS, and its `malloc`
is slower under heavy load. For a system with no locales and no name service
lookups in the image to begin with, that is a simplification rather than a
tradeoff.

The other suckless consequence is the kernel. `CONFIG_MODULES=n`, so there is
no module tree to ship, no `modprobe`, no `/lib/modules`. The config is
tinyconfig plus only what a boot needs: initrd, gzip, devtmpfs, proc, sysfs,
tmpfs, ELF and script binfmts, printk, tty, unix98 ptys, the 8250 serial
console, virtio with virtio-blk and virtio-net, ext2, and the network stack.
No sound, no usb, no graphics, no wireless, and no filesystem past ext2 and
tmpfs. Every option is weight.

A kernel built that way is still a real build, and that is the long pole of the
whole project. See `build.md`.

## KISS: keep it stupid simple

The decision: a recipe is three plain files and there is no metadata format.

```
version     one line, the upstream version number
sources     one url per line
depends     one package name per line, may be empty
```

No json, no yaml, no control file, no maintainer field, no checksums file yet.
A recipe that genuinely has to unpack and build something gets a `build` script
and a `patches/` directory, and the three in `repo/core` do not need either.

`pkg` is the other half of it. The design is POSIX sh, a few hundred lines,
sourced from `bin/pkg`: `repo`, `checksum`, `fetch`, `tar`, `deps`. There is no
dependency solver, only a depth-first walk of `depends` printed in post order,
and a cycle is an error rather than something to untangle. Installed files are
tracked in a flat manifest at `$MUTINY_ROOT/var/lib/pkg/<name>/files`, one path
per line, which is how `remove` knows what to delete. No database, no sqlite,
no lock file beyond one `mkdir` lock.

The cost is that persistence is done by installing, not by a union mount.
Overlayfs is the usual live usb answer, but it wants `CONFIG_OVERLAY_FS`, a
writable image on the boot medium and a union mount in the init script. The
installer is less code and it gives the project a real install path:
`mutiny-install /dev/vda` makes one ext2 filesystem and copies the live rootfs
onto it.

## what was measured and what was not

- the 16 KB and 856 KB numbers are measured on the host and are facts
- the pinned versions were checked against the host on 2026-12-18
- the kernel, busybox, dash and initramfs sizes are not in this file, see
  `build.md`, where they are marked
