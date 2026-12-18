# mutinyos

an independent linux distribution built from scratch. the kernel, busybox and
dash are compiled on the host as static musl binaries and packed into an
initramfs that boots to a shell. everything past that floor is fetched over the
network by `pkg`.

## build and boot

```
cd core && ./build all
cd ../live && ./make && ./run
```

`live/make` assembles the rootfs and packs the initramfs. `live/run` boots it
under qemu on a serial console. `build.md` has the installer and the
persistence check.

## what is in the image

- linux 7.3.9, tinyconfig plus what a boot needs, no modules
- busybox 1.38.0, static musl, applets only, ash compiled out
- dash, static musl, which is `/bin/sh` and the login shell
- the `base` tree: inittab, rc.init, rc.shutdown, fstab, passwd, group,
  os-release, hostname, issue, motd, mutiny-install
- `pkg` and the recipes from `repo`
- `/init`, four lines: mount proc, sys and dev, then exec `/sbin/init`

there is no libc file, no dynamic loader, no compiler and no man pages.

## what does not work yet

- **no bootloader.** neither syslinux nor grub is on the host, so there is no
  burnable iso and no bare disk that boots on real hardware. the demo boots the
  kernel directly with `qemu -kernel`.
- **http only.** a static busybox `wget` has no tls and there is no openssl in
  the image, so `pkg` reaches only mirrors that serve plain http.
  cdn.kernel.org and busybox.net both answer 301 to https.
- **no locales, no NSS.** musl has neither and the image has no use for them.

## further reading

- `philosophy.md` covers what each of the three philosophies cost
- `packages.md` covers recipes and what `pkg install` does
