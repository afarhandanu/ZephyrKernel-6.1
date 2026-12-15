# ZephyrKernel 6.1

ZephyrKernel's mirror of Google's Android Common Kernel (ACK) for
Android 14 / Linux 6.1 GKI.

This repository exists for branding and backup: a stable GitHub home for the
exact ACK source ZephyrKernel builds from, independent of any third-party
mirror.

## Branches

| Branch | Contents |
| --- | --- |
| `android14-6.1-lts` | Pure mirror of ACK `android14-6.1-lts` |
| `android14-6.1` | Pure mirror of ACK `android14-6.1` |
| `zephyr` | This README and the mirror-sync automation (default branch) |

The two kernel branches are **pure mirrors**: no ZephyrKernel commits are
added to them, so their commit hashes match upstream ACK exactly.

Upstream: <https://android.googlesource.com/kernel/common>

## Sync

The `Sync ACK mirror` workflow runs daily and can also be triggered manually.
It fast-forwards the kernel branches from ACK and refuses to rewrite them:
if upstream ever force-pushes, the workflow fails instead of silently
replacing the backup.

## Builds

Kernel builds, patches, and releases live in
[ZephyrKernel-test](https://github.com/afarhandanu/ZephyrKernel-test).
Builds pin an exact commit from this mirror rather than following a branch
tip.
