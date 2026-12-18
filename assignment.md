# assignment compliance notes

Working notes for the CSE 210 report. Not the report. Every number here was
measured on the workspace on 2026-12-19; the commands used are named so any of
it can be rechecked.

Read section 2 before writing anything. The project does not match the
assignment in five specific ways and the report has to account for them.

## 0. what exists, measured

Eight git repositories on disk, one workspace root that is not a repo.

| repo       | files | authored files | authored lines | shell files | shell lines | github origin           |
| ---------- | ----- | -------------- | -------------- | ----------- | ----------- | ----------------------- |
| `base`     | 14    | 14             | 236            | 4           | 68          | `MutinyOS/base.git`     |
| `core`     | 12    | 8              | 3730           | 4           | 160         | `MutinyOS/core.git`     |
| `docker`   | 5     | 5              | 158            | 2           | 33          | `MutinyOS/docker.git`   |
| `live`     | 9     | 7              | 368            | 5           | 162         | `MutinyOS/live.git`     |
| `pkg`      | 8     | 8              | 426            | 6           | 224         | `MutinyOS/pkg.git`      |
| `repo`     | 12    | 11             | 204            | 0           | 0           | `MutinyOS/repo.git`     |
| `docs`     | 5     | 5              | 781            | 0           | 0           | none                    |
| `mutinyos` | 1     | 1              | 60             | 0           | 0           | `MutinyOS/MutinyOS.git` |
| total      | 66    | 59             | 5963           | 21          | 647         | 7 of 8                  |

Authored files and authored lines exclude `core/out/`, `live/out/` and the two
verbatim GPL `LICENSE` files, none of which the team wrote. Shell files count
the 16 with a `#!/bin/sh` shebang plus the 5 `pkg/lib/pkg/*` files that are
sourced and carry no shebang.

The workspace was still being edited while this document was written: six
per-repo `README.md` files appeared in `base`, `core`, `docker`, `live`, `pkg`
and `repo` between the first survey and the last. The counts above are from
the last pass, at 01:36. If a file has appeared since, the per-repo numbers
move and the totals with them. The shell counts, the 647 shell lines and the
artifact sizes did not change.

What the 5963 authored lines are made of:

| kind                                   | lines | share |
| -------------------------------------- | ----- | ----- |
| kernel and busybox config (data)       | 3367  | 56.5% |
| markdown, all READMEs and `docs/`      | 1885  | 31.6% |
| POSIX sh, all 21 files                 | 647   | 10.9% |
| `base/etc` data, recipes, gitignores, Dockerfile | 64 | 1.1% |

That split is the single most useful fact for requirement 1. Every executable
thing in the project is shell, and shell is the smallest share of the lines.
Both framings are true and the report should pick one deliberately.

Artifacts, measured with `ls -l` and `file`:

| artifact                     | bytes   | what it is                                     |
| ---------------------------- | ------- | ---------------------------------------------- |
| `core/out/vmlinuz`           | 1790976 | linux 7.3.9 bzImage, 64-bit, no modules        |
| `core/out/busybox`           | 1075080 | static, 354 applets, no shell among them       |
| `core/out/dash`              | 194520  | static, this is `/bin/sh`                      |
| `live/out/initramfs.cpio.gz` | 773922  | gzipped cpio, 415 entries                      |
| `live/out/disk.img`          | 268435456 | 256M raw ext2, the installed system          |

## 1. requirement by requirement

### 1. Primarily implemented using Bash scripting

**Does not meet the letter. Meets the substance.** The code is shell, but it is
POSIX sh, not Bash, and no file carries a `.sh` extension. See section 2.

Evidence that the work is shell:

- 21 shell files, 647 lines, all with `#!/bin/sh` or sourced as function
  libraries.
- All 21 pass `sh -n` and all 21 pass `dash -n`. Checked with
  `for f in <21 files>; do dash -n "$f"; done`.
- A scan for `[[`, `local`, `function`, `<<<`, `&>`, `echo -e`, `declare`,
  array subscripts and `bash` across the 21 files returns nothing. The one
  grep hit is `sed '/^[[:space:]]*$/d'` in `pkg/lib/pkg/deps`, which is a
  character class, not a bash test.
- The shell is not decoration: `core/build` and `core/mk/*` compile the
  kernel, busybox and dash; `live/make` assembles the rootfs and packs the
  initramfs; `base/etc/rc.init` and `base/etc/rc.shutdown` are the init and
  shutdown path; `base/bin/mutiny-install` is the installer; `pkg/bin/pkg` is
  the package manager; `live/run`, `live/run-disk`, `live/run-installed` and
  `docker/entrypoint` are the boot path.

### 2. Solves a clearly defined problem or provides useful functionality

**Meets.** The problem is stated in `AGENTS.md` and in `docs/philosophy.md`: a
Linux distribution where the image is the floor and nothing more, and
everything past the floor is fetched over the network on demand. The three
constraints are UNIX, suckless and KISS.

The functionality is real and it runs:

- a kernel, busybox and dash built from source on the host as static musl
  binaries (`core/`)
- a rootfs tree with an init, a shutdown path, an fstab and an installer
  (`base/`)
- a package manager that resolves dependencies, fetches over http, unpacks,
  writes a manifest and removes by manifest (`pkg/`)
- a recipe tree the manager reads (`repo/`)
- an initramfs that boots to a shell, plus three qemu boot paths (`live/`)
- a container path that boots the same artifacts (`docker/`)

Measured proof that it is useful and not a mockup: an empty static `main` is
16 KB against musl and 856 KB against glibc, a 53x difference, which is the
argument for the whole design. The initramfs is 773922 bytes and contains no
`libc.so`, no dynamic loader, no compiler and no man pages.

### 3. Clear and understandable command-line interface, menu encouraged

**Partly meets.** The CLI is clear; there is no menu. See section 2.

What exists:

- `core/build` takes `kernel|busybox|dash|all|clean` and prints
  `usage: build kernel|busybox|dash|all|clean` on anything else, exit 1.
  Verified: `sh core/build bogus` and `sh core/build` both print usage, exit 1.
- `pkg` takes `install|remove|list|search|fetch` and prints
  `usage: pkg install|remove|fetch <name>, pkg list|search <word>` on a
  mistake, exit 1. The full exit-code table is in `pkg/README.md`.
- `mutiny-install` takes a device and prints `usage: mutiny-install <device>`
  with no argument, exit 1.
- `live/` has four one-word commands: `make`, `run`, `run-disk`,
  `run-installed`, plus `mkiso`.
- `base/etc/motd` is a seven line help screen printed for the user: what the
  system is, that a live boot is ram only, and the two commands worth typing.
- `docs/README.md` and `build.md` document the two-command build,
  `cd core && ./build all` then `cd ../live && ./make && ./run`.

### 4. Uses appropriate constructs: variables, conditionals, loops, functions, command-line utilities

**Meets.** Counted across the 21 files with grep, comments excluded:

| construct                     | count |
| ----------------------------- | ----- |
| `\|\|` and `&&`               | 82    |
| `return`                      | 26    |
| `exit`                        | 19    |
| `for`                         | 16    |
| `if`                          | 12    |
| `case`                        | 9     |
| `export`                      | 4     |
| `while`                       | 2     |
| `trap`                        | 1     |
| here-documents                | 4     |

Named functions: 22 in total. `pkg/bin/pkg` defines 10 (`die`, `usage`,
`lock`, `pkg_get`, `pkg_one`, `pkg_install`, `pkg_remove`, `pkg_list`,
`pkg_search`, `pkg_fetch`), and the five lib files define 12 more
(`repo_root`, `recipe_find`, `recipe_list`, `recipe_field`, `deps_of`,
`deps_resolve`, `deps_walk`, `checksum_of`, `checksum_verify`, `fetch`,
`tar_pack`, `tar_unpack`).

Parameter expansion is used for real work, not for show:
`${MUTINY_ROOT:?set MUTINY_ROOT}` refuses to run, `${MUTINY_BUILD:=/tmp/mutiny-build}`
defaults, `${u##*/}` strips a url down to a filename, `${digest%% *}` takes a
sha256 out of `sha256sum` output, `${deps_path% " $1"}` pops the dependency
chain, `${mf%/*}` takes a dirname, `${router%% *}` takes the first router from
a dhcp lease.

Command-line utilities, occurrence counts across the 21 files with comment
lines excluded:

| utility | uses | utility | uses |
| ------- | ---- | ------- | ---- |
| `mkdir` | 22   | `sort`  | 4    |
| `cp`    | 16   | `qemu-system-x86_64` | 4 |
| `tar`   | 15   | `ln`    | 4    |
| `cpio`  | 15   | `file`  | 4    |
| `mount` | 11   | `udhcpc` | 3   |
| `rm`    | 9    | `sync`  | 3    |
| `make`  | 8    | `find`  | 3    |
| `cat`   | 8    | `docker` | 3   |
| `ip`    | 7    | `rmdir` | 2    |
| `chmod` | 7    | `hostname` | 2 |
| `umount` | 5   | `grep`  | 2    |
| `sed`   | 5    | `wget`  | 4    |

Also used once each: `awk`, `comm`, `du`, `xargs`, `gzip`, `sha256sum`,
`strip`, `xorriso`, `qemu-img`, `yes`, `nproc`, `printf`.

The pipelines are the interesting part. `pkg/bin/pkg` line 45 pipes
`tar -tf` into `sed` to build the manifest, and line 56 pipes the manifest
through `xargs du -k /dev/null | awk` to print the installed size. `pkg_remove`
uses `sed '1!G;h;$!d'` to reverse a file, and `grep -hxF -f ... | sort | uniq -d`
to find a path two manifests both claim. `live/make` packs with
`find . | cpio -o -H newc | gzip -9`.

### 5. Organized into meaningful functions or separate script files

**Meets.** The split is by job, and the jobs are separated across repos, not
just across files.

- `core/build` is a dispatcher over `core/mk/kernel`, `core/mk/busybox` and
  `core/mk/dash`. Each `mk/*` script also runs standalone.
- `pkg/bin/pkg` is the only entry point and sources five library files at
  startup: `repo`, `checksum`, `fetch`, `tar`, `deps`. Each library is a set of
  functions with no shebang and no execution on source. The interface contract
  between them is written down in `docs/packages.md`.
- The repos meet only through three environment variables, `MUTINY_ROOT`,
  `MUTINY_REPO` and `MUTINY_BUILD`. No repo sources another repo's scripts.
  That is what makes `pkg` usable against any KISS style recipe tree.
- `live/make` calls `base/make` rather than copying the tree itself.

### 6. Appropriate input validation and error handling

**Meets.** Every entry point validates before it works, and the failure modes
were each run, not read.

| input                                   | result                                              | exit |
| --------------------------------------- | --------------------------------------------------- | ---- |
| `pkg` with no argument                  | usage line                                          | 1    |
| `pkg frobnicate x`                      | usage line                                          | 1    |
| `pkg install` with no name             | usage line                                          | 1    |
| `pkg install nosuchpkg`                 | `repo: no recipe for nosuchpkg`, then `pkg: cannot resolve nosuchpkg` | 1 |
| `pkg install c` where `c` has no `sources` | `pkg: cannot install c`, nothing installed       | 1    |
| `pkg remove dash` when not installed    | `pkg: dash is not installed`                        | 1    |
| `pkg` with `MUTINY_REPO` unset          | `pkg: MUTINY_REPO is not set`                       | 1    |
| dependency cycle `a` needs `b`, `b` needs `a` | `pkg: dependency cycle at a`, then `pkg: cannot resolve a` | 1 |
| `fetch` on an `https://` url            | `fetch: tls is not available, <url> is https`       | 1    |
| `fetch` where wget wrote an empty file  | file deleted, `fetch: cannot get <url>`             | 1    |
| `mutiny-install` with no argument       | `usage: mutiny-install <device>`                    | 1    |
| `mutiny-install /tmp/somedir`           | `not a block device: /tmp/somedir`                  | 1    |
| `mutiny-install` and the answer is not `y` | stops before `mkfs.ext2`                         | 1    |
| `base/make` with `MUTINY_ROOT` unset    | `MUTINY_ROOT: set MUTINY_ROOT`, exit 2 under dash, 1 under bash | nonzero |
| `core/build bogus`                      | usage line                                          | 1    |
| `docker/entrypoint` with no kernel mounted | `no kernel at /mutiny/vmlinuz, mount core/out there` | 1 |
| `docker/run` with no `core/out/vmlinuz` | `no core/out/vmlinuz, build core first`             | 1    |

Two things worth naming in the report because they are more than a bare
`exit 1`:

- **The lock.** `pkg` takes `mkdir "$MUTINY_BUILD/.lock"` and installs
  `trap 'rmdir "$MUTINY_BUILD/.lock" 2>/dev/null' EXIT`. The trap is on `EXIT`,
  so the lock is released after a success and after a failure. Verified: after
  a failed install and after a failed remove, no `.lock` directory is left.
  The honest limit, already stated in `pkg/README.md`: a `kill -9` skips the
  trap and leaves a stale empty directory that the next run reports as
  `pkg: another pkg is running`.
- **The destructive step asks first.** `mutiny-install` prints
  `this wipes /dev/vda`, then `sure? [y/n]`, and only the exact answer `y`
  proceeds to `mkfs.ext2`.

### 7. Meaningful output, and handles unexpected inputs or situations

**Meets.**

Meaningful output, all of it captured from real runs:

- `pkg install` prints one line with a measured size:
  `dash installed, 1788k` on the host, `dash installed, 2864k` inside the
  image. The number is computed from the manifest, not hardcoded.
- `pkg list` prints installed package names, one per line, or nothing when
  nothing is installed.
- `pkg search a` prints `a 1.0`, name and version.
- `core/mk/kernel` ends with `file "$out/vmlinuz"` so the build reports what
  it produced. `core/mk/dash` does the same, with the comment that a fat or
  dynamic binary must not go near the image.
- `core/build` is idempotent and says so: a second run prints
  `vmlinuz already in out/, nothing to do` and rebuilds nothing.
- `live/make` ends with `wrote <path>/out/initramfs.cpio.gz`.
- `base/etc/rc.init` prints `/etc/issue`, and `base/etc/motd` is a seven line
  screen telling the user the live boot is ram only and naming the two
  commands worth typing.
- Errors go to stderr with a short prefix. No stack traces, no colours.
  `pkg/README.md` has the full message table.

Unexpected situations, each verified:

- No network in the guest: `pkg install dash` prints
  `fetch: cannot get http://gondor.apana.org.au/...` then
  `pkg: cannot install dash`, installs nothing, and leaves no manifest. I ran
  this by booting the image with no network device attached.
- A url that redirects to https: `pkg/lib/pkg/fetch` reads wget's output,
  deletes the partial file and says which of the two cases it was. This
  matters because gnu wget upgrades to https silently while busybox wget dies
  on it.
- A dependency cycle: reported and stopped, not untangled.
- A path two manifests both claim: `pkg_remove` computes the intersection
  first and leaves those paths alone.
- A busybox applet list that drifted: `live/make` no longer keeps a hand list,
  it links whatever `busybox --list` prints, which cannot drift.
- musl ships no `linux/`, `asm/`, `asm-generic` or `mtd/` headers and busybox
  needs them, so `core/mk/busybox` symlinks exactly those four into
  `.build/kheaders` and passes `-I` on it. A bare `-I/usr/include` would let
  glibc headers shadow musl.

### 8. Executable in a Linux environment

**Meets.** Everything ran today on the build host, which is Arch Linux with
kernel 7.3.7.

- All 21 shell files pass `sh -n` and `dash -n`.
- The live image boots under qemu to a `#` prompt on ttyS0.
- The installed disk boots with `root=/dev/vda rw` and no initrd.
- The package manager installs and removes over the network, on the host and
  inside the booted image.

Host requirements are listed in `docs/README.md` and `core/README.md`:
`gcc`, `make`, `bc`, `flex`, `bison`, `perl`, `xz`, `wget`, `musl-gcc`,
`qemu-system-x86_64`, plus `cpio`, `gzip`, `bzip2`, `qemu-img` and `xorriso`.

### 9. Substantially enough to demonstrate collaborative development by a team of 3-4

**Partly meets.** The project is substantial. The collaboration is not evenly
visible. See section 2.

What supports the claim: eight repositories, 59 authored files, 5963 authored
lines, a kernel built from source, a working package manager, a bootable
image, an installer, persistence across reboots, and 74 commit entries spread
from 2026-11-01 to 2026-12-19.

What weakens it: three of the four members own 61, 10 and 2 lines
respectively, and the reflogs record 4, 1 and 1 commits for them.

## 2. the honest gaps

Five gaps. Each one is stated with the actual state, then the options and what
each option costs. The choice is the team's.

### 2.1 POSIX sh, not Bash, and no `.sh` files

**The state.** `AGENTS.md` mandates POSIX sh and forbids bash: no arrays, no
`[[`, no `local`, no `function`, no `<<<`, no `echo -e`, no `&>`. The
assignment says "primarily implemented using Bash scripting" and asks for
`.sh` files.

- **21 shell files exist. 0 of them have a `.sh` extension.**
- All 16 executable ones start with `#!/bin/sh`. None starts with
  `#!/bin/bash` or `#!/usr/bin/env bash`.
- The other 5, `pkg/lib/pkg/{checksum,deps,fetch,repo,tar}`, are sourced
  function libraries with no shebang at all.
- The scan for bash constructs across all 21 returns nothing.
- The target shell is dash, and `live/make` symlinks `/bin/sh` to the dash
  binary. The built busybox has no shell in it at all:
  `core/config/busybox` sets `CONFIG_ASH=n`, `CONFIG_SH_IS_NONE=y` and
  `CONFIG_FEATURE_SH_STANDALONE=n`, and `core/out/busybox --list | grep -cx sh`
  returns 0.

The 21 files, with line counts from `wc -l`:

| file                       | lines | file                  | lines |
| -------------------------- | ----- | --------------------- | ----- |
| `base/bin/mutiny-install`  | 27    | `live/mkiso`          | 27    |
| `base/etc/rc.init`         | 18    | `live/run`            | 14    |
| `base/etc/rc.shutdown`     | 10    | `live/run-disk`       | 19    |
| `base/make`                | 13    | `live/run-installed`  | 15    |
| `core/build`               | 26    | `pkg/bin/pkg`         | 119   |
| `core/mk/kernel`           | 39    | `pkg/lib/pkg/checksum` | 9    |
| `core/mk/busybox`          | 49    | `pkg/lib/pkg/deps`    | 32    |
| `core/mk/dash`             | 46    | `pkg/lib/pkg/fetch`   | 25    |
| `docker/entrypoint`        | 16    | `pkg/lib/pkg/repo`    | 29    |
| `docker/run`               | 17    | `pkg/lib/pkg/tar`     | 10    |
| `live/make`                | 87    | **total**             | **647** |

**Options.**

| option | what it costs | what it gains |
| ------ | ------------- | ------------- |
| A. Rename all 21 to `.sh` | `base/make`, `live/make` and `pkg/bin/pkg` reference each other by path, so every reference moves. `pkg/bin/pkg` computes its lib directory from `$(dirname "$0")/../lib/pkg`, so the five lib files would need `.sh` too or the path breaks. The names `make`, `run`, `pkg` are also the documented user-facing commands in `docs/README.md` and `base/etc/motd`, so those change too. `#!/bin/sh` stays. | Matches the assignment's file naming exactly. Nothing about the language changes. |
| B. Switch the shebangs to `#!/bin/bash` and allow bash constructs | The image has no bash. `/bin/sh` is dash and busybox has no shell. A bash shebang means either shipping bash in the initramfs, which breaks the one-shell decision, or scripts that cannot run inside the system they build. `core/mk/dash` would be building a shell the project's own scripts no longer use. | Matches the assignment's word "Bash" literally. |
| C. Keep it as is and argue the case in the report | Nothing in the code changes. The report has to carry the argument. | Keeps the design intact: one shell, dash, and a distro whose own scripts obey the same rules it imposes on packages. |

The argument for C, if the team wants it: POSIX sh is a subset of Bash, so
every one of these 21 files is valid Bash and runs under `bash` unchanged. I
checked this: all 21 pass `bash -n` as well as `sh -n` and `dash -n`, and
`base/make` under bash behaves the same as under dash apart from the exit
status on an unset variable (1 under bash, 2 under dash). The assignment asks
for shell scripting and the project delivers shell scripting that is portable
enough to run under three shells, including the one the project ships. That is
a defensible position, and it is stronger if the report says plainly that no
file is named `.sh`.

The weakest version of C is to say nothing and hope the grader does not
notice. The grader will notice, because there are no `.sh` files anywhere.

### 2.2 Eight repositories, not one

**The state.** The assignment says each team maintains a GitHub repository
containing the complete project. The workspace has eight separate git
repositories, each with its own history:

`base`, `core`, `docker`, `docs`, `live`, `pkg`, `repo`, `mutinyos`.

- Seven have a GitHub origin under the `MutinyOS` organisation:
  `base.git`, `core.git`, `docker.git`, `live.git`, `pkg.git`, `repo.git` and
  `MutinyOS.git`.
- `docs` has **no origin at all**. Its `.git/config` has no `[remote]` section,
  so the write-up is not published anywhere.
- **No single repository contains the complete project.** `mutinyos/` holds one
  file, `README.md`, 60 lines, which is an index pointing at the other seven.
- `mutinyos/README.md` lists a docs entry as
  `https://github.com/MutinyOS/mutinyos.github.io`, which is not the same as
  the `MutinyOS/MutinyOS.git` origin that directory actually has, and not the
  same as the local `docs/` repo. That table needs correcting whichever option
  is chosen.

**Options.**

| option | what it costs | what it gains |
| ------ | ------------- | ------------- |
| A. Create one repository that contains all eight trees as subdirectories | The env-var contract has to be rechecked, because `core/mk/*` computes `src="$top/../.build"` and `live/make` computes `top=$(cd "$here/.." && pwd)`. Both assume siblings one level apart, which a single repo with subdirectories still satisfies, but `docker/run` mounts `../core/out` and `../live/out`, which also still works. The eight histories would have to be merged or the new repo started fresh. | Matches the assignment exactly. One URL on the title page. |
| B. Keep eight repos and add a top-level repository that pins them | Adds a ninth repo. Needs either git submodules, which most graders will not have seen, or a script that clones all eight. | Keeps the per-repo histories and the per-repo committer spread intact. |
| C. Keep eight repos, submit `mutinyos/README.md` as the entry point, and explain the split in the report | Nothing changes in code. The report has to explain why a from-scratch distro is split this way and give all eight URLs. | Keeps the design. The split is defensible on its own terms: `pkg` works against any KISS style recipe tree precisely because it does not depend on the rest, and `repo` is data with no logic. |

Whichever is chosen, `docs` needs an origin, because right now the write-up
the report is based on exists only on this machine.

### 2.3 No menu-driven interface

**The state.** The assignment encourages a menu where appropriate. The project
has a subcommand CLI and no menu.

- `pkg install|remove|list|search|fetch`, `core/build kernel|busybox|dash|all|clean`,
  `mutiny-install <device>`, and `live/` commands `make`, `run`, `run-disk`,
  `run-installed`, `mkiso`.
- A grep for `select`, `PS3` and `read -p` across `base`, `core`, `docker`,
  `live` and `pkg` finds nothing. The only interactive prompt in the whole
  project is `read ans` in `base/bin/mutiny-install`, the `sure? [y/n]`
  confirmation before it wipes a device.

**Why it is defensible.** The interface that a user meets is a shell prompt on
a serial console, not a menu. A menu would sit between the user and the shell
that is the point of the system. `base/etc/motd` does the job a menu would do
at the top level: it names the two commands worth typing. The build and boot
commands are one word each and are documented in `docs/README.md`.

**What the team could do cheaply.** Two things, in increasing order of cost:

1. Nothing. State in the report that the interface is a subcommand CLI by
   design, and point at the usage lines and the exit-code table in
   `pkg/README.md` as evidence that it is clear.
2. Add a `pkg` with no argument that prints the five subcommands with a one
   line description each. That is a better fit than a menu and costs about ten
   lines. The current no-argument behaviour is the usage line, which is already
   close.

A real menu, with `select` and a `PS3` prompt, would mean adding an
interactive layer to a system whose stated design is that you get a shell.
That is the expensive option and it argues against the project's own
philosophy.

### 2.4 Team size and who owns what

**The state.** The assignment requires 3 or 4 members. There are 4, and they
are, from the `AGENTS.md` table:

| name             | github email              | assigned scope in `AGENTS.md`                                       |
| ---------------- | ------------------------- | ------------------------------------------------------------------- |
| Saif Shahriar    | default on the system     | most of the heavy lifting, the complex tasks, planning, architecture, most code |
| Sozib Hasan      | sozibhbd@gmail.com        | around 100 lines, medium complexity, pkg deps resolve or checksum verify |
| imamzaforsadik   | imamzaforsadik@gmail.com  | around 20 lines, easy, base rc.shutdown or the motd script          |
| MD. Yasin Arafat | yasinmridha452@gmail.com  | around 20 lines, easy, repo, the dash recipe                        |

`AGENTS.md` also states that everything not explicitly assigned to the other
three belongs to Saif Shahriar, including repo scaffolding, build glue, docs
and every remaining line in all repos.

### 2.5 Individual contributions are not distinguishable enough

**The state.** The assignment says general statements like "worked on the
whole project" are not sufficient. Here is the actual per-member breakdown,
from `wc -l` on the files each member owns. The team should fill the
contribution table from this and not from memory.

| member | files owned | lines | what the files are |
| ------ | ----------- | ----- | ------------------ |
| Saif Shahriar | 18 shell files | 576 | every script not listed below |
| Saif Shahriar | 35 non-shell files | 5314 | the two configs, the `base/etc` data files, all eight READMEs, `docs/*.md`, the busybox and linux recipes, the Dockerfile, the seven gitignores |
| Sozib Hasan | 2 | 61 | `pkg/lib/pkg/deps` (32 lines), `pkg/lib/pkg/repo` (29 lines) |
| imamzaforsadik | 1 | 10 | `base/etc/rc.shutdown` |
| MD. Yasin Arafat | 3 | 2 lines, 77 bytes | `repo/core/dash/{version,sources,depends}` |
| **total** | **59** | **5963** | |

Per file, for the three smaller members:

| file | lines | bytes | what it does |
| ---- | ----- | ----- | ------------ |
| `pkg/lib/pkg/deps` | 32 | | `deps_of`, `deps_resolve`, `deps_walk`: a depth-first walk of `depends` printed in post order, with cycle detection via two shell variables, `deps_path` and `deps_done` |
| `pkg/lib/pkg/repo` | 29 | | `repo_root`, `recipe_find`, `recipe_list`, `recipe_field`: find a recipe dir under `core/` then `extra/`, list them, read one field |
| `base/etc/rc.shutdown` | 10 | | `sync`, `umount` on `/tmp`, `/dev`, `/sys`, `/proc` by name, `mount -o remount,ro /`, `sync` |
| `repo/core/dash/version` | 1 | 9 | `0.5.13.6` |
| `repo/core/dash/sources` | 1 | 68 | the plain-http gondor url |
| `repo/core/dash/depends` | 0 | 0 | empty, and it has to exist because `pkg` reads it |

The `deps` file is the most defensible of the small contributions and the
report should say what it actually does. It is not boilerplate: it is the only
recursive function in the project, it is the only place a cycle is detected,
and its two shell variables are a hand-rolled visited set and a current path
because POSIX sh has no arrays. `deps_resolve a` where `a` needs `b` prints
`b` then `a`, which I verified. With `a` and `b` depending on each other it
prints `pkg: dependency cycle at a` and exits 1, which I also verified.

**Commit counts, from the `.git/logs/HEAD` reflog files.** I read the reflog
files directly rather than running git, so treat these as a lower bound and
recheck with `git log --format='%an <%ae>'` in each repo before putting them
in the report. Reflogs can hold entries for rewritten history.

| member | commit entries | repos touched |
| ------ | -------------- | ------------- |
| Saif Shahriar | 68 | all eight |
| Sozib Hasan | 4 | `pkg` |
| imamzaforsadik | 1 | `base` |
| MD. Yasin Arafat | 1 | `repo` |

Sozib Hasan's four, from the `pkg` reflog: `add recipe lookup` (2026-11-07),
`resolve deps depth first` (2026-11-11), `keep the walk path so cycles are
detectable` (2026-12-09), `note what a recipe dir holds` (2026-12-11).
imamzaforsadik's one: `add rc.shutdown` (2026-11-17). MD. Yasin Arafat's one:
`add the dash recipe` (2026-11-09).

**The gap, plainly.** `AGENTS.md` planned around 10 commits for Sozib Hasan
and 2 to 3 each for the other two. The reflogs show 4, 1 and 1. Two members
have a single commit each. That is thin for a contribution table, and the
report should not dress it up. Three honest ways to handle it:

1. Report the numbers as they are and let the file-level breakdown carry the
   weight. `deps` is 32 lines of real logic and the report can say exactly
   what it does.
2. Give the two smallest members more to own before submission, and commit it.
   The obvious candidates are named in `AGENTS.md` and are still unclaimed:
   `base/etc/motd`, which is 7 lines, and a second recipe in `repo`, or the
   `extra/` category that `recipe_find` already searches and which is empty.
3. Say in the report that the split was by design, with the lead taking the
   kernel and build work because it is the long pole and cannot be
   parallelised, and the other three taking self-contained pieces.

Option 1 combined with 3 is the honest version. Option 2 is better if there is
time, because a single commit is a weak data point for a graded contribution
table.

## 3. what to put in the PDF report

Ten sections, with what belongs in each and where to get it.

### 1. Title Page

Project title, the four member names, student IDs, course code CSE 210, the
submission date, and the repository URL or URLs. If the eight-repo split stays,
all eight URLs go here, not just one.

### 2. Introduction

Two or three paragraphs. What MutinyOS is: an independent Linux distribution
built from scratch, not a derivative or a remaster. The three philosophies
from `AGENTS.md` and `docs/philosophy.md`, one line each: UNIX, suckless,
KISS. Then the problem statement: a Linux system should not need thousands of
packages and layers of abstraction to do its job, so the image ships the floor
and nothing more, and everything past it is fetched over the network.

### 3. Project Features

A list of what it does, each with the number that proves it. Draw on
`docs/README.md`, `core/README.md` and `live/README.md`.

- kernel 7.3.9 built from source with a trimmed config, `CONFIG_MODULES` off,
  1790976 bytes
- busybox 1.38.0 static musl, 354 applets, no shell among them, 1075080 bytes
- dash 0.5.13.6 static musl, which is `/bin/sh` and the login shell, 194520
  bytes
- an initramfs of 773922 bytes and 415 entries, with no libc file, no dynamic
  loader, no compiler and no man pages
- a package manager: dependency resolution, fetch over http, unpack, manifest,
  remove by manifest
- three recipes in `repo/core`: busybox, dash, linux
- an installer that puts the live rootfs on a whole block device as one ext2
  filesystem
- persistence across reboots, done by installing rather than by a union mount
- a container path that boots the same artifacts without qemu on the host

The 16 KB against 856 KB static binary comparison belongs here or in the
introduction. It is the clearest single number in the project.

### 4. Implementation Details

The architecture and the shell techniques. This is the section that carries
requirement 4 and 5, so be specific.

- The repo map and the three environment variables the repos meet on,
  `MUTINY_ROOT`, `MUTINY_REPO`, `MUTINY_BUILD`. No repo sources another repo's
  scripts.
- `pkg`'s structure: `bin/pkg` as the only entry point, sourcing five function
  libraries. Name the 22 functions. Show the `deps_walk` recursion as the
  example of doing real work in POSIX sh without arrays.
- The manifest as the whole database: one path per line at
  `$MUTINY_ROOT/var/lib/pkg/<name>/files`, which is how `remove` knows what to
  delete. No sqlite, one `mkdir` lock.
- `live/make`: applet symlinks read out of `busybox --list` so they cannot
  drift, the udhcpc lease script, `/root/.profile`, `/init`, and the pack with
  `find . | cpio -o -H newc | gzip -9`.
- The initramfs is the rootfs on a live boot. No switch_root, no pivot, one
  code path for live and installed.
- Why musl and static: no dynamic loader, no `ld.so`, no `LD_LIBRARY_PATH`, no
  NSS, no locales.
- The kernel config decisions, from `core/README.md`: 64-bit after an earlier
  config had `CONFIG_X86_32=y` and could never have run the x86-64 userspace;
  `CONFIG_VIRTIO_MENU=y` before `CONFIG_VIRTIO_PCI=y` because the latter sits
  behind a menuconfig and gets silently dropped otherwise.

### 5. Screenshots

Terminal captures, not mockups. The serial console is the whole UI, so text
captures are the right format. Six worth taking:

1. `ls /` at the live prompt, showing the base tree
2. `cat /etc/os-release`
3. `udhcpc -i eth0 -n -q` then `ip route`, showing the lease and the default
   route
4. `pkg install dash`, `pkg list`, `pkg remove dash`, `pkg list`
5. `mutiny-install /dev/vda` from `sure? [y/n]` through
   `done, boot it with root=/dev/vda rw and no initrd`
6. `mount | head -1` and `cat /persist.txt` on the installed system

Do not take a screenshot of `mkiso`. It has never run.

### 6. Testing

The verified results. All of these were run; none is a claim from a plan file.

**Static checks.** All 21 shell files pass `sh -n`, `dash -n` and `bash -n`.
A scan for bash constructs across the 21 files returns nothing.

**The pkg install, list, remove cycle, on the host:**

```
$ MUTINY_REPO=repo MUTINY_ROOT=/tmp/root MUTINY_BUILD=/tmp/build sh pkg/bin/pkg install dash
dash installed, 1788k
$ ... pkg list
dash
$ ... pkg remove dash
dash removed
$ ... pkg list
```

The manifest was 82 lines. After `remove`, `find /tmp/root -type f` returned
nothing, so the removal is complete and not partial.

**The same cycle inside the booted image, with the network up:**

```
# pkg install dash
dash installed, 2864k
# pkg list
dash
# pkg remove dash
dash removed
# pkg list
```

**A non-gzip package, which exercises the tar autodetect path:**

```
# pkg install busybox
busybox installed, 115916k
# wc -l /var/lib/pkg/busybox/files
3148
```

On the host the same install reports `busybox installed, 62556k` and a 3148
line manifest. `plans/03-pkg.md` still lists gzip-only tar as an open bug; it
is fixed. `pkg/lib/pkg/tar` runs `tar -xf` with no compression flag and
`pkg/bin/pkg` runs `tar -tf`, and the busybox config has
`CONFIG_FEATURE_TAR_AUTODETECT=y`, `CONFIG_BZIP2=y` and `CONFIG_XZ=y`. Do not
copy that open bug into the report.

**Cycle detection.** With `a` depending on `b` and `b` depending on `a`:

```
$ pkg install a
pkg: dependency cycle at a
pkg: cannot resolve a
exit 1
```

Dependency order with no cycle, `a` needs `b`: `deps_resolve a` prints `b`
then `a`.

**https refusal.**

```
$ fetch "https://example.invalid/x.tar.gz" /tmp/build/x.tar.gz
fetch: tls is not available, https://example.invalid/x.tar.gz is https
exit 1
```

**Missing environment.**

```
$ pkg list          # MUTINY_REPO unset
pkg: MUTINY_REPO is not set
exit 1
```

**Other error paths, all run:** no argument prints usage, exit 1. Unknown
subcommand prints usage, exit 1. Unknown recipe prints
`repo: no recipe for nosuchpkg`, exit 1. A recipe with no `sources` file
prints `pkg: cannot install c` and installs nothing, exit 1. `pkg remove` on
something not installed prints `pkg: <name> is not installed`, exit 1. The
lock directory was released after every one of these, checked with `ls -a` on
`$MUTINY_BUILD`.

**The live boot.** Under qemu with `-kernel` and `-initrd`, on ttyS0:

```
mutinyos 0.1
# ls /
bin   dev   etc   init  proc  root  run   sbin  sys   tmp   usr   var
# cat /etc/os-release
NAME="MutinyOS"
ID=mutinyos
ID_LIKE=linux
VERSION="0.1"
PRETTY_NAME="MutinyOS 0.1"
HOME_URL="https://mutinyos.org"
# echo hi
hi
# busybox | head -1
BusyBox v1.38.0 (2026-12-19 00:14:38 +06) multi-call binary.
# cat /proc/version
Linux version 7.3.9 (saif@ipman) (gcc (GCC) 16.2.1 20260810, GNU ld (GNU Binutils) 2.47) #1 PREEMPT Fri Dec 18 23:33:46 +0600
```

Zero panics and zero `not found` on that boot.

**The network fetch of 261553 bytes.** With a virtio-net device attached:

```
# ip link set eth0 up; udhcpc -i eth0 -n -q
udhcpc: lease of 10.0.2.15 obtained from 10.0.2.2, lease time 86400
# ip route
default via 10.0.2.2 dev eth0
# cat /etc/resolv.conf
nameserver 10.0.2.3
# wget -O /tmp/d.tgz http://gondor.apana.org.au/~herbert/dash/files/dash-0.5.13.6.tar.gz
'/tmp/d.tgz' saved
# ls -l /tmp/d.tgz
-rw-r--r--    1 root     root        261553 Dec 18 19:26 /tmp/d.tgz
```

261553 bytes, which matches the host copy of the same tarball byte for byte
and matches the size `plans/00-overview.md` records for it.

**Persistence across three reboots.** `live/run-installed` boots the disk with
`root=/dev/vda rw` and no initrd:

```
# mount | head -1
/dev/root on / type ext2 (rw,relatime,errors=continue)
# ls /
bin  dev  etc  lost+found  persist.txt  proc  root  run  sbin  second.txt
sys  third.txt  tmp  usr  var  writetest
# cat /persist.txt
PERSIST-TEST
# cat /second.txt
NEW-FILE-AFTER-REBOOT
# cat /third.txt
THIRD-BOOT
```

Three files, three boots, all still there. `persist.txt` was written in the
live system before installing, `second.txt` and `third.txt` on the installed
system before the next two reboots. The root filesystem reports 247.9M with
2.6M used.

**Negative test worth including.** With no network device attached to the
guest, `pkg install dash` prints `fetch: cannot get <url>` then
`pkg: cannot install dash`, installs nothing and leaves no manifest. That is
the error handling working, not a failure.

### 7. GitHub Repository

State the URLs and the structure. If the eight-repo split stays, give all
eight, explain the split, and note that `docs` has no origin yet, which needs
fixing before submission. Include the commit spread: 74 commit entries from
2026-11-01 to 2026-12-19, per the reflogs.

Do not claim per-repo commit counts you have not checked with
`git log --format='%ad %an %s' --date=short` in each repo. The reflog numbers
in section 2.5 are a lower bound, not a verified `git log`.

### 8. Individual Contributions

Fill this from the table in section 2.5. Name files, name line counts, and for
the three smaller contributions say what the code does. The assignment
explicitly rejects "worked on the whole project", so every row needs files.

The strongest row to write is Sozib Hasan's `pkg/lib/pkg/deps`: 32 lines, the
only recursive function in the project, and the only cycle detection. The
weakest are the two single-commit members, and those rows should be honest
about being small.

### 9. Challenges and Limitations

**The four boot-time bugs, from `plans/05-live.md`.** None of these showed up
until the image actually ran, which is the point worth making: writing the
scripts was the easy part.

1. **busybox had no applets.** The in-flight config came from `make
   allnoconfig` and had 8 options set, all build plumbing. `live/make` and
   `pkg` need cpio, gzip, tar, wget, sha256sum, find, sort, comm, sed, awk,
   xargs, du and grep. Rebuilt from `defconfig` plus the deltas. The final
   binary has 354 applets.
2. **The applet symlink list drifted twice.** A hand-kept list in `live/make`
   first omitted `mkfs.ext2` and all of `pkg`'s text tools, then `head`.
   `live/make` now links whatever `busybox --list` reports, which cannot
   drift. That gives 358 entries in `/bin`: 354 applets plus `busybox`,
   `dash`, `sh` and `mutiny-install`.
3. **udhcpc applied no route and no dns.** busybox udhcpc needs
   `/usr/share/udhcpc/default.script` to act on a lease. Without it the guest
   had an address and no route, so every fetch said `Network unreachable`.
   `live/make` now writes that script, which handles `deconfig`, `renew` and
   `bound`.
4. **dash read the wrong profile.** busybox init leaves `HOME=/`, so a login
   shell looked for `/.profile` instead of `/root/.profile` and `pkg` saw no
   `MUTINY_REPO` and died with `pkg: MUTINY_REPO is not set`. `/init` now
   exports `HOME=/root`. This is also why `inittab` uses `-/bin/sh -l`: a
   non-login shell reads no profile at all.

**A fifth one found while preparing this document, which the report should
include because it is still open.**

`live/run`, `live/run-disk`, `live/run-installed` and `docker/entrypoint` all
invoke qemu with no `-device` and no `-netdev`. qemu's default NIC is e1000,
and the kernel config has no e1000 driver, only `CONFIG_VIRTIO_NET=y`. So with
`live/run` exactly as written, the guest has no network interface at all:
`ip link` shows only `lo`. The docs say to bring the network up by hand with
`ip link set eth0 up`, but there is no `eth0` to bring up.

The fix is one flag on each of the four commands:

```
-netdev user,id=n0 -device virtio-net-pci,netdev=n0
```

With that added, eth0 appears, udhcpc gets a lease and the 261553 byte fetch
works. Every network result in section 6 was obtained that way. Without it the
network half of the project cannot be demonstrated from the shipped scripts.

**The build-side challenges, from `core/README.md`.** Three that cost real
time:

- musl ships no `linux/`, `asm/`, `asm-generic` or `mtd/` headers and busybox
  needs them for `init` and `mke2fs`. `core/mk/busybox` symlinks exactly those
  four into `.build/kheaders` and passes `-I` on it. A bare `-I/usr/include`
  would let glibc headers shadow musl.
- The flag is `EXTRA_CFLAGS`, not `CFLAGS_EXTRA`. The latter is not a busybox
  variable, so make accepts it and silently ignores it, and the build then
  fails on the missing headers.
- `loadfont.o` is compiled when either `CONFIG_LOADFONT` or `CONFIG_SETFONT`
  is on, and it includes `<sys/kd.h>` which musl forwards to `<linux/kd.h>`.
  Both go off, along with the other virtual terminal applets, because this
  distro boots on ttyS0 and has no VT.

**The known limits. State all of them.**

- **No bootloader, so no burnable ISO.** Neither syslinux nor grub is on the
  host. `live/mkiso` is written and has never been run. A bare disk needs a
  bootloader to boot on real hardware, so the demo boots the kernel directly
  with `qemu -kernel` plus `root=/dev/vda`. That proves persistence without a
  bootloader. extlinux on the installed disk is a later step.
- **Plain http only for package fetching.** The static busybox `wget` has no
  tls and there is no openssl in the image, so `pkg` reaches only mirrors that
  still serve port 80. `cdn.kernel.org` and `busybox.net` both answer 301 to
  https, so the recipes use `distcache.freebsd.org` for busybox and
  `mirrors.edge.kernel.org` for the kernel. The cost, stated plainly: as more
  upstreams drop port 80, the list of reachable packages shrinks.
- **No locales and no NSS.** musl has neither, and the image has no use for
  them. Verified: `/usr/share/locale` does not exist in the image.
- **No compiler in the image.** Nothing is compiled on the booted system.
  Verified: `which gcc cc make` inside the guest returns nothing.
- **No dynamic loader.** `/lib` does not exist in the image. A binary either
  runs or it was not built for this system.
- **No kernel modules.** `CONFIG_MODULES` is not set, so there is no module
  tree and no `modprobe`.
- **No checksums in the recipes.** `pkg/lib/pkg/checksum` has working
  `checksum_of` and `checksum_verify`, but no recipe carries a checksum and
  `pkg/bin/pkg` never calls them. `tar_pack` and `repo_root` are also written
  and never called. Say this rather than implying the checksum path is
  exercised.
- **`docker/run` has never run.** The docker daemon is not reachable on the
  build host. `docker/README.md` records that the image was built and booted
  with rootless podman 6.2.1 instead, and that `run` as a script is untested
  end to end.
- **The network comes up DOWN.** Nothing configures it at boot. Even after the
  `-device virtio-net-pci` fix, the interface has to be brought up by hand
  with `ip link set eth0 up` then `udhcpc -i eth0 -n -q`.
- **`MUTINY_BUILD` defaults to `/tmp/mutiny-build` and `/tmp` is a tmpfs.** On
  the installed system, anything `pkg` downloads there is gone after a reboot.
  Point it at a directory on the disk.

**Stale statements in the docs, which matter because the report will be
written from them.** Do not copy these into the report.

| file and line | what it says | what is true |
| ------------- | ------------ | ------------ |
| `docs/build.md` 44 | busybox and dash are built with `CC=musl-gcc` and `LDFLAGS=-static` | `core/mk/busybox` passes `CC=musl-gcc EXTRA_CFLAGS="-I$kh"`; `core/mk/dash` uses `./configure --enable-static` |
| `docs/build.md` 81 | `live/make` creates the applet symlinks by hand | it links whatever `busybox --list` prints |
| `docs/build.md` 86 | `/init` is four lines | it is 8 lines |
| `docs/philosophy.md` 20 | `live/make` creates the applet symlinks by hand | same as above |
| `docs/packages.md` 56-57 | the busybox and linux recipes point at busybox.net and cdn.kernel.org | they point at `distcache.freebsd.org` and `mirrors.edge.kernel.org` |
| `docs/packages.md` 165-171 | three ways out of the http constraint and the project has not picked one | it picked plain-http mirrors; the constraint text is right, the "not picked" is not |
| `plans/03-pkg.md` 80-98 | gzip-only tar is an open bug | fixed; `tar -xf` with autodetect, verified with a bz2 install |

`docs/README.md`, `core/README.md`, `live/README.md`, `pkg/README.md`,
`repo/README.md`, `base/README.md` and `docker/README.md` are current and can
be quoted as they stand.

### 10. Conclusion

What was built, what it demonstrates, and what is left. The honest shape: a
bootable, installable, network-capable Linux distribution built from source
with 647 lines of POSIX sh, where the image is 773922 bytes and everything
past the floor is fetched on demand. What is left is a bootloader, tls for
package fetching, checksums in the recipes, and the network device flag on the
run scripts.

## 4. suggested project proposal content

Draft text for each required part. Student IDs are placeholders. Replace every
`STUDENT-ID-HERE` before submitting; there are six of them and a real ID is
easy to mistake for one.

### Project title

MutinyOS: a minimal Linux distribution built from scratch with POSIX shell

### Member names and IDs

| name             | student ID        | github email              |
| ---------------- | ----------------- | ------------------------- |
| Saif Shahriar    | `STUDENT-ID-HERE` | default on the build host |
| Sozib Hasan      | `STUDENT-ID-HERE` | sozibhbd@gmail.com        |
| imamzaforsadik   | `STUDENT-ID-HERE` | imamzaforsadik@gmail.com  |
| MD. Yasin Arafat | `STUDENT-ID-HERE` | yasinmridha452@gmail.com  |

### Problem statement and objectives

A mainstream Linux distribution ships thousands of packages, several init
systems and layers of abstraction to do a job that needs very little. Most of
that weight is inherited rather than chosen. A static binary linked against
glibc is 856 KB where the same program against musl is 16 KB, a 53x
difference, and a distribution that carries no locales and no network user
database does not need the code that makes glibc large.

MutinyOS is an independent Linux distribution, not a variant or a remaster of
another one, built from source on the host and booted from an initramfs that
ships the floor and nothing more: a kernel, busybox, one shell and a package
manager. Everything past that floor, a compiler included, is fetched over the
network when someone asks for it. Nothing is ever compiled on the booted
system.

Objectives:

1. Build a Linux kernel from source with a config trimmed to what a boot
   needs, with no modules, and boot it.
2. Build busybox and dash from source as static musl binaries, with no shell
   inside busybox, so dash is the only shell in the system.
3. Write a package manager in shell that resolves dependencies, fetches a
   source tarball over the network, unpacks it, records what it installed and
   can remove it again.
4. Write a recipe format of three plain files per package, with no metadata
   format, and a repository of recipes the manager reads.
5. Assemble the pieces into a bootable initramfs and boot it to a shell on a
   serial console.
6. Provide an installer that puts the live rootfs on a whole block device, and
   show that a file written before a reboot is still there after it.
7. Keep every script in the project POSIX sh so that the distribution obeys
   the same rules it imposes on the packages it installs.

### Main features

- **A kernel built from source.** Linux 7.3.9, `make tinyconfig` plus the
  options a boot needs, `CONFIG_MODULES` off, 1790976 bytes.
- **A userspace of static musl binaries.** busybox 1.38.0 with 354 applets and
  no shell, and dash 0.5.13.6 as `/bin/sh` and the login shell. No `libc.so`
  and no dynamic loader in the rootfs at all.
- **A package manager.** `pkg install`, `pkg remove`, `pkg list`,
  `pkg search`, `pkg fetch`. Depth-first dependency resolution with cycle
  detection, fetch over http, unpack, a flat manifest of installed paths, and
  removal by manifest that leaves alone any path another package also claims.
- **A recipe format.** Three files per package: `version`, `sources`,
  `depends`. No json, no yaml, no control file.
- **A bootable image.** An initramfs of 773922 bytes and 415 entries that
  boots to a shell on ttyS0 with no panics.
- **An installer and persistence.** `mutiny-install` makes one ext2
  filesystem on a whole device and copies the live rootfs onto it. Booting
  that device with `root=/dev/vda rw` and no initrd gives a system where files
  survive a reboot. No overlayfs and no union mount.
- **A container path.** An alpine image with qemu in it that boots the same
  artifacts, for anyone who wants to see it boot without installing qemu.

### How Bash scripting is used

Every executable part of the project is shell, and all of it is POSIX sh with
a `#!/bin/sh` shebang so it runs under dash, which is the shell the
distribution ships. 21 files, 647 lines. All 21 pass `sh -n`, `dash -n` and
`bash -n`.

- **The build.** `core/build` is a `case` dispatcher over `core/mk/kernel`,
  `core/mk/busybox` and `core/mk/dash`. Each script fetches its tarball with
  `wget`, unpacks it, configures it and builds it, and each is idempotent: it
  checks for its artifact first and prints `nothing to do` on a second run.
- **The boot path.** `base/etc/rc.init` mounts the pseudo filesystems, brings
  up loopback, sets the hostname and exports the three variables the rest of
  the system uses. `base/etc/rc.shutdown` unmounts in reverse and remounts
  the root read only. `base/etc/inittab` wires both to busybox init.
- **The image assembly.** `live/make` copies the binaries in, reads the applet
  list out of the busybox binary and links one symlink per applet, writes
  `/init`, `/root/.profile` and the udhcpc lease script with here-documents,
  and packs with `find . | cpio -o -H newc | gzip -9`.
- **The package manager.** `pkg/bin/pkg` sources five function libraries and
  defines 10 functions of its own, 22 in total. The interesting shell work is
  in `pkg/lib/pkg/deps`: a recursive depth-first walk that keeps a visited set
  and a current path in two plain shell variables because POSIX sh has no
  arrays, which is what makes cycle detection possible. `pkg_remove` reverses
  a file with `sed '1!G;h;$!d'`, finds shared paths with
  `grep -hxF -f ... | sort | uniq -d`, and walks the manifest backwards so a
  directory is empty by the time `rmdir` reaches it.
- **Input validation and error handling.** Every entry point validates before
  it works: `: "${MUTINY_ROOT:?set MUTINY_ROOT}"` refuses to run, `[ -b "$dev" ]`
  refuses a non-device, `pkg` checks its two required variables and its
  argument before it touches anything, and the lock is a `mkdir` with a `trap
  ... EXIT` so it is released on success and on failure. Errors go to stderr
  with a short prefix and a nonzero exit status.
- **Command-line utilities.** `wget`, `tar`, `cpio`, `gzip`, `find`, `sort`,
  `comm`, `sed`, `awk`, `xargs`, `du`, `grep`, `sha256sum`, `mount`, `umount`,
  `mke2fs`, `qemu-system-x86_64`, `qemu-img`, `xorriso`, `make`, `strip` and
  `file`, composed into pipelines rather than called one at a time.

### Initial responsibility distribution

| member           | repository | responsibility |
| ---------------- | ---------- | -------------- |
| Saif Shahriar    | all        | architecture and planning; `core` (kernel config, kernel build, busybox build, dash build, the dispatcher); `live` (image assembly, the four qemu paths, `mkiso`); `docker`; the `pkg` entry point, `fetch`, `tar` and `checksum`; the busybox and linux recipes; all documentation |
| Sozib Hasan      | `pkg`      | dependency resolution and recipe lookup: `pkg/lib/pkg/deps` and `pkg/lib/pkg/repo`, 61 lines. The depth-first walk, the post-order output and the cycle detection |
| imamzaforsadik   | `base`     | the shutdown path: `base/etc/rc.shutdown`, 10 lines. Unmount in reverse, remount the root read only, sync |
| MD. Yasin Arafat | `repo`     | the first real package recipe: `repo/core/dash`, three files. The version, the plain-http source url and the empty `depends`, which has to exist because `pkg` reads it |

Every file, script, config, recipe and commit not listed above belongs to Saif
Shahriar, including the repo scaffolding, the build glue and the
documentation.

## 5. what I could not verify

Stated so nobody asserts it in the report.

- **Per-repo commit counts and author lists from `git log`.** I was told not to
  run git, so the commit numbers in section 2.5 come from reading the
  `.git/logs/HEAD` reflog files. Reflogs record rewrites and can hold entries
  for history that was later replaced, and the `core` and `repo` reflogs both
  contain `filter-branch: rewrite` lines. Treat those numbers as a lower bound
  and confirm with `git log --format='%ad %an <%ae> %s' --date=short` in each
  repo before they go in the report.
- **Whether the eight origins are pushed and up to date.** I read the remote
  URLs out of each `.git/config` and did not contact GitHub. A URL existing in
  a config file is not evidence that the remote has the commits.
- **`live/mkiso`.** Never run. `/usr/lib/syslinux/bios/isolinux.bin` does not
  exist on this host and there is no `syslinux` binary. The script is written
  and untested.
- **`docker/run` end to end.** The docker daemon is not reachable, so
  `docker build` and `docker run` have never executed through the script.
  `docker/README.md` records the image being built and booted with rootless
  podman 6.2.1 instead. I confirmed podman 6.2.1 is present and that
  `docker info` fails.
- **The linux recipe from inside the guest.** The 162708736 byte kernel
  tarball was not fetched through `pkg` inside a booted image. Only dash and
  busybox were. On the host, `pkg fetch busybox` downloaded 2695723 bytes from
  the FreeBSD distcache mirror over plain http.
- **The busybox and linux mirrors from inside the guest with a fresh
  install.** The busybox install inside the guest worked, which exercises the
  mirror and the bz2 path. The linux one did not.
- **The docker image size claim.** `docker/README.md` says about 85 MB on disk
  with `apk` reporting 80 MiB across 62 packages. I did not build the image to
  check that.
- **The two-second boot claim in `docker/README.md`.** Not measured by me.
- **The 53x musl against glibc figure.** Recorded in `AGENTS.md` and
  `docs/philosophy.md` as measured on the host on 2026-12-18. I did not
  recompile the two test binaries.

## 6. how to recheck any of this

From the workspace root, `/home/saif/Projects/MutinyOS`:

```sh
# the 21 shell files and their line counts
wc -l base/bin/mutiny-install base/etc/rc.init base/etc/rc.shutdown base/make \
      core/build core/mk/busybox core/mk/dash core/mk/kernel \
      docker/entrypoint docker/run \
      live/make live/mkiso live/run live/run-disk live/run-installed \
      pkg/bin/pkg pkg/lib/pkg/checksum pkg/lib/pkg/deps pkg/lib/pkg/fetch \
      pkg/lib/pkg/repo pkg/lib/pkg/tar

# that none of them is named .sh
find base core docker docs live pkg repo mutinyos -name '*.sh' -type f | wc -l

# that none of them uses bash constructs
grep -nE '\[\[|\blocal\b|\bfunction\b|<<<|&>|echo -e|declare |bash' \
      base/make base/etc/rc.init base/etc/rc.shutdown base/bin/mutiny-install \
      core/build core/mk/* docker/entrypoint docker/run \
      live/make live/mkiso live/run live/run-disk live/run-installed \
      pkg/bin/pkg pkg/lib/pkg/*

# that all three shells parse them
for f in <the 21 files>; do sh -n "$f" && dash -n "$f" && bash -n "$f"; done

# the artifacts
ls -l core/out/vmlinuz core/out/busybox core/out/dash live/out/initramfs.cpio.gz
file core/out/busybox core/out/dash
core/out/busybox --list | wc -l
gzip -dc live/out/initramfs.cpio.gz | cpio -t | wc -l

# the boot
cd live && ./run
cd live && ./run-installed

# the network, which needs the device flag from section 9
qemu-system-x86_64 -kernel core/out/vmlinuz -initrd live/out/initramfs.cpio.gz \
    -append "console=ttyS0 quiet" -m 512M \
    -netdev user,id=n0 -device virtio-net-pci,netdev=n0 -nographic

# the package manager, on the host
mkdir -p /tmp/root /tmp/build
MUTINY_REPO=$PWD/repo MUTINY_ROOT=/tmp/root MUTINY_BUILD=/tmp/build \
    sh pkg/bin/pkg install dash
MUTINY_REPO=$PWD/repo MUTINY_ROOT=/tmp/root MUTINY_BUILD=/tmp/build \
    sh pkg/bin/pkg list
MUTINY_REPO=$PWD/repo MUTINY_ROOT=/tmp/root MUTINY_BUILD=/tmp/build \
    sh pkg/bin/pkg remove dash
```
