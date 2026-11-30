# The seed package set

Why each package is in the seed, and why the things that are not in it are not.

Decided in [atomic#144](https://forge.fedoraproject.org/atomic/tracker/issues/144).
The seed exists to be **grown**, not to be a product: it is the bottom of an
inheritance chain that continues through a server-shaped layer and a CoreOS
layer. Everything below is argued from that.

## The seed must boot

[atomic#144](https://forge.fedoraproject.org/atomic/tracker/issues/144) was
opened with "base does not have to boot" as a key decision. The meeting on
2026-10-22 reversed that: the seed is bootable, kernel plus bootloader, so it
is usable in CI the day it exists. This repository is the result.

That reversal is the reason the boot-path cluster — `grub2`/`shim` per
architecture, `bootupd`, `microcode_ctl`, the dracut configuration,
`kernel-install` `layout=ostree` — is present rather than deferred. It costs
packages. The trims below are argued against a seed that already pays that
cost, so the net story is "offset the boot path", not "shrink a 204-package
seed".

## The admission test

A package belongs in the seed if and only if **every descendant would
otherwise add it**, *and* removing it from a descendant is harder than adding
it to one.

The second clause is the one that bites. Under layer inheritance a descendant
cannot compose away unwanted content, so **a wrong inclusion costs more than a
wrong omission**. When in doubt, leave it out — growing is the cheap
direction.

This rule does not have a home in an accepted record yet. It is written here
because something has to arbitrate additions, and it is the rule the trims
below are judged by.

## What is in the seed

The content set is `seed-default/manifest.yaml` plus the fragment files it
includes. Read the manifest for the list; this document records the arguments.

Packages fall into four groups:

| Group | Why it cannot be deferred |
|---|---|
| Kernel, systemd, bootc, SELinux policy | Nothing boots without them, and none can be added to a running descendant that failed to boot. |
| `/usr/bin/dnf` | Without it, nobody can derive from the seed with `RUN dnf install`, which is most of the reason to publish a base. |
| `container-selinux` | Layering it after the fact currently breaks, so it has to be present at base-build time. |
| `systemd-pam`, `dbus`, `coreutils` | Mechanically required; `systemd-pam` in particular is a demoted dependency and will not come back on its own under `recommends: false`. |

## Applied trims

Three changes, all measured on this repository's content set on aarch64
rawhide on 2026-11-30. Each is a small change with a comment in the manifest.
Together they take the image from **256 packages / 941 MiB to 250 packages /
773 MiB**, a 168 MiB (18%) reduction, and `bootc container lint` still reports
14 passed, 1 skipped, 0 warnings.

| Trim | Packages | Image | Installed |
|---|---|---|---|
| baseline (as merged) | 256 | 941 MiB | 1011 MiB |
| `documentation: false` + `kernel-core` | 254 | 827 MiB | 939 MiB |
| above, plus dropping `python3` | 250 | 773 MiB | 888 MiB |

Attribution, measured one change at a time:

| Change | Saved |
|---|---|
| `kernel-core` instead of `kernel` (drops `kernel-modules`, 72.0 MiB) | ~72 MiB |
| `documentation: false` (man/info/doc, 28 MiB → 2 MiB) | ~26 MiB |
| drop `python3` (drops `python3-libs` 49.9 MiB, `mpdecimal`, `python-pip-wheel`) | ~57 MiB |

The individual figures sum to slightly more than the combined delta because
the trims overlap at the file level; the combined build is the number to
quote.

### `kernel-core` instead of `kernel`

`kernel` is a 0-byte metapackage that pulls `kernel-core`, `kernel-modules`
and `kernel-modules-core`. Asking for `kernel-core` drops `kernel-modules`:
the bulk of the hardware driver tree.

What remains boots a VM, a cloud instance, and the virtio model that both
`bcvk` and `image-builder` use. A bare-metal or IoT descendant adds
`kernel-modules` back at its own layer, which is exactly the direction the
admission test says to prefer.

**This is a policy decision, not just a size win.** If the seed is ever
promoted to something that must run on arbitrary hardware, this line has to be
revisited. It is called out in the PR for that reason.

### `documentation: false`

Drops man, info and doc files. `/usr/share/licenses` is unaffected, so license
compliance is unchanged. Nothing reads documentation out of a base image, and
a descendant that wants it installs it.

This is not a novel position: `fedora-coreos-config` already sets both
`recommends: false` and `documentation: false` in
`manifests/fedora-coreos.yaml`.

### No `python3`

`python3` was in the package list with nothing in the image using it. Inside
the built image, `rpm -q --whatrequires python3` and
`rpm -q --whatrequires python3-libs` both return nothing: no installed package
needs either one. It is the single largest avoidable package in the seed,
because `python3-libs` alone is 49.9 MiB.

It is genuinely needed in the **builder** stage — `bootc-base-imagectl` is a
python script — which is probably why it was added to the content set as well.
The builder stage installs it independently and is unaffected.

**This one has a condition attached.** Secondary container builds execute
`/usr/libexec/bootc-base-imagectl` inside the final image, and that needs
python3. That path is currently commented out in the `Containerfile`, so today
the package is pure cost. Re-enable `python3` at the same time as
`install-manifests`/`--reinject`, and not before.

Dropping `python3` also silently dropped `tzdata`, which arrived only as a
dependency of `python3-libs`. `tzdata` is therefore now listed explicitly: a
bootable image with no `/usr/share/zoneinfo` cannot set a timezone. It is
listed for the same reason in base-images `minimal-plus`.

### A note on `kernel-modules` and snapshot determinism

Whether `kernel-modules` lands in the image depends on the rawhide snapshot:
it was absent from a 2026-11-25 build of the unmodified tree and present in a
2026-11-30 build. `kernel` requires it through a versioned
`kernel-modules-uname-r = <uname -r>` provide, so the compose resolves it
inconsistently as the kernel moves.

Asking for `kernel-core` directly makes the content set deterministic instead
of snapshot-dependent. That is worth having on its own, separate from the
72 MiB.

## Measured baseline

Built from this tree on 2026-11-30, aarch64, rawhide:

| | Packages | Image | Installed |
|---|---|---|---|
| Before these changes | 256 | 941 MiB | 1011 MiB |
| After these changes | 250 | 773 MiB | 888 MiB |

`bootc container lint` on the trimmed image: 14 passed, 1 skipped, 0 warnings.

Prior measurement of a smaller content set, for context (aarch64 rawhide,
2026-10-21): 204 packages, 637 MiB, with `kernel-core` and
`documentation: false` already applied and no boot path. It is not comparable
to the table above, which includes the boot cluster.

## Candidates rejected on measurement

| Candidate | Saving | Verdict |
|---|---|---|
| Drop `dnf` | ~11 MiB | **No.** Costs `RUN dnf install` in derived builds. Removes 10 packages: `dnf5 fmt libdnf5 libdnf5-cli libmodulemd librepo libsolv libyaml sdbus-cpp zchunk-libs`. |
| `microdnf` instead of `dnf5` | negative | **No.** Requires the legacy `libdnf` (dnf4) stack plus `libpeas`. |
| Drop the kernel entirely | ~377 MiB | **Not possible.** rpm-ostree fails the compose with `/usr/lib/modules is empty`. A kernel can be swapped in a descendant; starting without one is not reachable through `bootc-base-imagectl`. |
| Orphan/unreferenced packages | ~5 MiB | **Nothing to take.** An orphan analysis over provides and file-provides found only `pam`, `dbus-broker`, `passt-selinux` and `rpm-plugin-selinux` unreferenced, and all four are wanted. The closure is tight. |
| `/usr/share/locale` | ~58 MiB | **Open.** Spread thin across many packages with no single owner; `documentation: false` does not touch it. An `install-langs` key may work and has not been tested. Largest remaining single win. |

Two things that look like waste and are not — real dependency chains, present
in `minimal-plus` too, so they are upstream's closure rather than anything the
seed introduced:

```
ostree → dracut → kbd → libxkbcommon → xkeyboard-config   (~6 MiB)
bootc  → skopeo                                            (~24 MiB)
```

## Candidates that need a decision

These are in the seed today and are not on the boot path. None of them is a
mechanical trim: each is a question about what the seed is for.

| Package | Size | Question |
|---|---|---|
| `kmscon` | 1.6 MiB | KMS VT console, pulled from `fedora-includes/generic.yaml`. A CI or cloud seed never uses a VT. Removing it means the seed has no console on bare metal. |
| `tpm2-tools` | 1.7 MiB | Present for TPM2-bound LUKS. A seed with no encryption story arguably defers this to the layer that has one. |
| `iptables-nft` | 1.4 MiB | NetworkManager already pulls nftables. This is the legacy-compat CLI. |
| `openssh-clients` | 2.6 MiB | An outgoing client. Nothing in the seed calls out. |
| `openssh-server` | 2.0 MiB | **Keep for now.** CI connects to the built VM over ssh (`bcvk libvirt ssh`). If the seed is meant to be minimal rather than testable, this moves to a `seed-ci` overlay instead — that is a policy call, not a cleanup. |
| `rpm-ostree`/`ostree` | — | atomic#144 says try to build without rpm-ostree, timeboxed. The builder still bootstraps with it and `ostree` remains in the image for composefs. Documenting the shortcoming is the expected outcome if the timebox expires. |

The first four are worth ~7 MiB together. They are listed as decisions rather
than applied as trims because each one removes a capability rather than an
unused dependency, and the saving is small enough that the argument needs to
be about intent, not bytes.

## Where this sits in the hierarchy

The inheritance chain this seed is the bottom of already exists upstream. It
does not need to be invented:

```
seed  ⊂  server  ≈  standard  ⊂  CoreOS
             (base-images)      (fedora-coreos-config)
```

| Level | Defined by | Notes |
|---|---|---|
| seed | this repository | below `minimal` |
| server | base-images `standard` | upstream summary: "roughly similar to a headless server installation" |
| CoreOS | `fedora-coreos-config` `manifests/fedora-coreos.yaml` + `coreos-bootc-delta.yaml` | the delta file already exists and is titled "override some key settings from bootc minimal-plus" |

Measured anchors, aarch64 rawhide:

| Content set | Packages | Compressed size |
|---|---|---|
| seed (this repo, after trims) | 250 | ~773 MiB |
| base-images `minimal-plus` | 291 | ~970 MiB |
| `fedora-bootc:rawhide` (`standard`) | 538 | ~982 MiB |

The useful property is that each level is a strict superset of the one below.
That makes the relationship **testable**: a derivative build that asserts every
package of the level below is present is a cheap regression test, and it is
what the harness work in atomic#149 and atomic#151 should start from.

## Known gaps

Wrong on purpose right now, and must be fixed before the seed is an interface
anyone depends on.

1. **No uid/gid stability promise.** `check-passwd` and `check-groups` are not
   pinned the way base-images pins them against committed `passwd` and `group`
   files. Nothing derives from the seed yet, so nothing is broken — but this
   has to land before anything does.
2. **No package budget enforcement.** `just count` prints a number; nothing
   records or enforces it. The budget should be a checked-in number that a PR
   has to argue against.
3. **No test policy.** atomic#144 lists it as its own checkbox. The two cheap
   checks are an inheritance assertion (level ⊂ level above) and a
   no-provisioning-in-base assertion, which the manifest already encodes via
   `exclude-packages` for `ignition`, `cloud-init` and `afterburn`.
4. **Derived builds are unsupported.** The `Containerfile` comments out
   `install-manifests` and `--reinject`, so "build on top of the seed" has no
   manifest mechanism yet. This blocks any documentation of how to derive from
   the seed, and it blocks testing the hierarchy above.

## Changing this set

Add the package to the manifest **with the argument next to it**, link the
tracker issue that asked for it, and expect the addition to be judged against
the admission test. Removing a package is always cheaper to argue than adding
one.
