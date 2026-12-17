# packages

Two repos do this job. `repo` is data and no logic, `pkg` is the code that
reads it. `pkg` works against any KISS style recipe tree, which keeps it
standalone. `repo` never sources `pkg` and `pkg` never ships recipes of its
own; the only thing between them is `MUTINY_REPO`, which points at a `repo`
checkout.

## what a recipe is

A recipe is a directory with three files and nothing else.

```
version     one line, the upstream version number
sources     one url per line, plain http, no trailing junk
depends     one package name per line, may be empty
```

No json, no yaml, no control file, no maintainer field. A recipe that
genuinely has to unpack and build something gets a `build` script and a
`patches/` directory. Most do not, and the three in `repo/core` do not.

The tree is flat and shallow:

```
repo/
  core/busybox/{version,sources,depends}
  core/dash/{version,sources,depends}
  core/linux/{version,sources,depends}
  extra/...
```

`extra/` stays empty until someone asks for a package. An empty repo with a
fake package in it would be worse than an empty one.

There is no musl recipe. musl is already linked into every static binary in the
image and nothing is compiled on the system, so the recipe would never be used.

## one full recipe

`repo/core/dash`, which is the first real package, so `pkg` has something to
fetch, install and remove on day one:

```
# version
0.5.13.6

# sources
http://gondor.apana.org.au/~herbert/dash/files/dash-0.5.13.6.tar.gz

# depends
(empty)
```

The other two are the same shape. busybox 1.38.0 points at
`http://busybox.net/downloads/busybox-1.38.0.tar.bz2` and linux 7.3.9 at
`http://cdn.kernel.org/pub/linux/kernel/v7.x/linux-7.3.9.tar.xz`. `depends` is
empty in all three because nothing in the image needs anything else. The file
is still there, and `pkg` still reads it, so the mechanism is in place for the
first recipe that does have a dependency.

The upstream tarballs, checked on the host on 2026-12-18:

| recipe  | version  | tarball bytes |
| ------- | -------- | ------------- |
| linux   | 7.3.9    | 162708736     |
| busybox | 1.38.0   | 2695723       |
| dash    | 0.5.13.6 | 261553        |

## the pkg interface

`bin/pkg` is the only entry point and it sources the five files in `lib/pkg`:

```
pkg install <name>
pkg remove <name>
pkg list
pkg search <word>
pkg fetch <name>
```

`repo` finds recipes, `deps` resolves them, `checksum` does sha256 through
busybox `sha256sum`, `fetch` downloads with `wget -O`, `tar` packs and
unpacks. Each lib file is a set of POSIX sh functions with no shebang and no
execution on source. The contract between them is fixed:

```
lib/pkg/repo
  repo_root                 -> prints $MUTINY_REPO
  recipe_find <name>        -> prints the recipe dir, or fails
  recipe_list               -> prints one package name per line
  recipe_field <dir> <file> -> prints the file contents

lib/pkg/deps
  deps_of <name>            -> prints direct deps, one per line
  deps_resolve <name>       -> prints install order, deps first

lib/pkg/checksum
  checksum_of <file>        -> prints the sha256 of a file
  checksum_verify <file> <sum> -> exit 0 if it matches

lib/pkg/fetch
  fetch <url> <dest>        -> downloads to dest, fails on http error

lib/pkg/tar
  tar_pack <dir> <out>      -> makes out.tar.gz from dir
  tar_unpack <tarball> <dest> -> unpacks into dest
```

The three variables are required. `bin/pkg` refuses to run without
`MUTINY_REPO` and `MUTINY_ROOT`, and defaults `MUTINY_BUILD` to
`/tmp/mutiny-build`.

## what pkg install does, step by step

1. `recipe_find` the name and fail if it is not there.
2. `deps_resolve` and install anything missing first, deepest first. The walk
   is depth first and printed in post order. A cycle is an error and it stops,
   it does not try to break the cycle.
3. read `sources` and `fetch` each url into `$MUTINY_BUILD/<name>/`.
4. if the recipe has a `build` script, unpack into `$MUTINY_BUILD/<name>/src/`
   and run it with `MUTINY_ROOT` set. Most recipes have no build script.
5. otherwise unpack the tarball straight into `$MUTINY_ROOT` and record the
   list of paths it created.
6. write the manifest to `$MUTINY_ROOT/var/lib/pkg/<name>/files`, one path per
   line.
7. print one line saying what was installed and how big it is.

There is one lock: `mkdir "$MUTINY_BUILD/.lock"`, refuse if it exists, `rmdir`
it at the end. No pid files. Errors go to stderr with a short prefix, no stack
traces, no colours.

## what pkg remove does

1. read the manifest.
2. delete the paths in reverse order and ignore the ones already gone.
3. drop the empty directories left behind.
4. delete the manifest directory.
5. leave any path that another package also claims. A `grep -qx` over the
   other manifests is enough to decide that.

The manifest is the whole database. There is no sqlite and no lock file beyond
the `mkdir` above.

## the http constraint

A static busybox `wget` speaks http, not https, and a minimal musl image has
no openssl, so `CONFIG_FEATURE_WGET_HTTPS` stays off in the busybox config.
Recipes therefore carry an `http://` mirror url.

That is a real limit on which mirrors work. Two of the three upstream sources
answer `301 Moved Permanently` to their https url:

```
http://cdn.kernel.org/pub/linux/kernel/v7.x/linux-7.3.9.tar.xz
  -> 301 https://cdn.kernel.org/...
http://busybox.net/downloads/busybox-1.38.0.tar.bz2
  -> 301 https://busybox.net/...
```

A busybox `wget` with no tls cannot follow that. gondor, which serves dash,
serves real plain http. So inside the image, `pkg install` reaches dash and
anything else whose mirror still answers on port 80, and it does not reach
kernel.org or busybox.net. On the host the fetch uses https and follows
redirects, which is why the builds work.

There are three ways out and the project has not picked one yet: find plain
http mirrors for kernel.org and busybox.net, turn on
`CONFIG_FEATURE_WGET_HTTPS` and accept openssl in the image, or have
`pkg fetch` refuse a url that 301s to https and say so while the recipe keeps
the url for the record. The third is the least work and the most honest. None
of this blocks the boot, it only limits what the guest can install.

## no checksums yet

The recipes carry no checksums for now. `pkg` already has
`checksum_of` and `checksum_verify` in `lib/pkg/checksum`, so a `checksums`
file can be added to the recipe format later without changing anything else.
