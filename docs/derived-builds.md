# Deriving an image from the seed

How a descendant image gets built, and what it does and does not need from the
seed. This is a work map for deferring build tooling out of the seed rather
than shipping it.

## The short version

The seed ships **no build tooling**: no `python3`, no `rpm-ostree`. It ships
`dnf5` (a C++ binary, not a python tool) and `ostree`. Derivation is expected
to happen in a *container build stage*, not inside the running image.

Two modes are viable today, one is our own Containerfile's existing pattern,
and one should be formally dropped rather than left commented out.

## Why `python3` is not in the seed

Two separate findings, both measured:

1. **Nothing in the image requires it.** `rpm -q --whatrequires python3` and
   `--whatrequires python3-libs` both return nothing inside the built image.
   `python3-libs` alone is 49.9 MiB, the largest avoidable package in the seed.

2. **Shipping it would not buy the capability it appears to buy.** The only
   candidate consumer is `bootc-base-imagectl`, and that tool is not
   self-contained:

   | Call site | Needs |
   |---|---|
   | `build-rootfs` | `rpm-ostree compose rootfs`, `ostree init/commit`, `dnf repolist` |
   | `list` | `rpm-ostree compose tree --print-only` |
   | `--reinject` | copies the manifests and the tool into the target |

   The seed deliberately carries no `rpm-ostree` (tracker #144, timeboxed).
   So `python3` alone would ship a tool that cannot run. Keeping it "for
   derived builds" is paying 50 MiB for an unusable interpreter.

## The four ways to derive, and which ones are real

| | Mode | What runs where | Target needs python3? | Status |
|---|---|---|---|---|
| **A** | Layer | `FROM <seed>` + `RUN dnf install ...` in the descendant's Containerfile | No | **Verified working**, see below |
| **B** | Rebuild in a builder stage | `bootc-base-imagectl build-rootfs` runs in a `FROM fedora-bootc AS builder` stage; target is `FROM scratch` + `COPY --from=builder /target-rootfs/ /` | No | This is what base-images' own `tests/Containerfile.test-derive` does, and what this repo's Containerfile already does |
| **C** | Reinject, then rebuild in-image | tool and manifests copied into the target so a *second generation* can rebuild | **Yes, plus `rpm-ostree`** | Currently commented out in the Containerfile, and not achievable without re-adding rpm-ostree |
| **D** | `bootc` grows the capability | `build-rootfs`/reinject implemented in `bootc` (Rust) instead of python | No | Does not exist; upstream work |

Mode C is the only one that would put python3 in the seed, and it needs
`rpm-ostree` too. Since #144 commits to trying to remove rpm-ostree from the
build path, **C and the python3 requirement fall together**. That is the
workaround: not "python3 is fine, defer it", but "the capability that would
need python3 is the capability we are trying to delete".

## Verified today

- **Mode A works without python3.** In the trimmed image (no python3,
  no rpm-ostree): `dnf -y install strace` completes normally, installing
  `strace`, `elfutils-libs`, `elfutils-debuginfod-client`, `yama-ptrace-enable`.
  DNF5 is C++, so the layering path is unaffected by the trim.
- **Mode B is already our build shape.** The seed's own `Containerfile` is a
  builder stage plus `FROM scratch`, with `bootc-base-imagectl build-rootfs`
  running in the builder.

## Work map

Ordered, with the dependency that makes each item possible.

| # | Work item | Who decides | Notes |
|---|---|---|---|
| 1 | **Pick the supported modes.** Recommendation: A and B now, C dropped, D tracked upstream. | Team | Everything below depends on this |
| 2 | **Retire mode C explicitly.** Delete the commented-out `install-manifests`/`--reinject` block instead of leaving it as dead code, and record the decision in #144 or a tracker issue. | Team | Dead code currently implies a supported path that isn't |
| 3 | **Decide where descendant manifests come from.** Either each descendant vendors the seed's manifest fragments into its build context, or we publish a thin `atomic-seed-builder` image carrying the tool plus the manifests. | Team | 4 depends on this |
| 4 | **If publishing a builder image:** add a `seed-builder` stage to the `Containerfile`, a Konflux pipeline pair, and a tagging policy. | jligon | Mirrors how `fedora-bootc` itself is used as a builder |
| 5 | **Document derivation (#147).** Two sections, one per supported mode, each with a runnable example; an explicit "reinject is not supported and why" note. | jligon | Cheap, and unblocks users immediately |
| 6 | **Test harness (#151).** Build one descendant each way, assert it boots, assert its package set is a superset of the seed's. | jligon | Also gives the hierarchy work its first test |
| 7 | **Package budget check.** Assert the seed's package count in CI so a re-added `python3` fails a test rather than passing review. | jligon | Closes "known gap 2" in `docs/package-set.md` |
| 8 | **Upstream: `bootc` absorbs `build-rootfs`.** File it, don't schedule it. | Team | Removes the python dependency from the build path entirely if it lands |

## What each level carries

The point of deferring is that a level that wants in-image tooling can add it.
Suggested contract:

| Level | Ships | Derivation it supports |
|---|---|---|
| seed | `dnf5`, `ostree`, no python, no rpm-ostree | A (layer) and B (builder stage) |
| server | `dnf5`, no python unless something at this level calls for it | A and B |
| coreos | whatever CoreOS needs, including provisioning tooling if it keeps it | A and B; C only if CoreOS re-adds `rpm-ostree` + python3 |

Any level that wants mode C adds `python3` and `rpm-ostree` together. Neither
alone is useful, which is why they should be argued for as a pair.

## Open questions

1. Does any planned descendant actually need in-image rebuild capability, or is
   that a capability nobody has asked for? If nobody has asked, drop C outright
   rather than keeping it as a commented-out aspiration.
2. Should `bootc-base-imagectl` be rewritten as a shell script rather than
   python? It is 239 lines and mostly argument assembly around `rpm-ostree`
   invocations. That would remove the python dependency from the *builder* path
   too, though builders have python anyway — so this is hygiene, not a blocker.
3. Where do descendant manifests live: vendored per-repo, or one published
   builder image? Vendoring duplicates; a builder image adds a publishing
   burden and a version to pin.
