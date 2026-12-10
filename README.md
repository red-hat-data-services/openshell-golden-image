# SAW golden image

Source of truth for the SAW (Secure Agent Workspace) golden VM image: the
bootable RHEL 9 disk that per-user Agent and Integration VMs boot on
OpenShift Virtualization.

## Artifact chain

```
Containerfile.saw ──(Konflux build)──> bootc container
                └─(bib-saw.yaml, build-vm-image task)──> qcow2
                        └─(Containerfile.saw-disk-image)──> disk-image container (released artifact)
```

The bootc container is the source of truth. One `build-vm-image` run
produces the qcow2; a disk-image container wrapping it is the released
artifact, imported into the `openshell-gateway` DataSource via CDI. SAW
ships one qcow2 per architecture (x86_64, arm64) — no ISO or cloud formats.

## What is in the image — and what is not

In: RHEL 9 base, podman (the openshell-gateway sandbox driver; Docker CE
is dropped), python3 (the in-guest installer is Python), cloud-init,
qemu-guest-agent, ssh, the disconnected-registry template under
`context/saw/etc/containers/registries.conf.d/`, the installer trust-root
directory `/etc/saw/trust`, and the `saw-install`/`saw-apply` systemd
units.

OpenShell is baked in by design: the four RPMs are installed at build time
from the RHEL AI layered el9 repo — a version bump in the lockfile, and each
bump produces a new golden image; the consumer side shuts off dynamic
OpenShell installation in production. Base decision (2026-10-22): RHEL 9,
because el10 OpenShell RPMs will not be available any time soon.

The installer's role is reduced accordingly: it creates sandboxes and
applies per-user config (via the saw-* units), it no longer installs
OpenShell in production. The units ship disabled; the installer package
(apply_bom.py, verify-bundle, trust roots) comes from the OpenShell team.

## Build inputs

- `argfile-saw.conf` — base image (`tag@digest`), vendor, version for
  `Containerfile.saw`. The tag names the RHEL EUS build for a person and
  for Renovate. The digest fixes the exact content, so the container build
  and `rpms.lock.yaml` resolve the same bytes on every run.
- `bib-saw.yaml`, `config/config-saw-qcow2.toml` — bootc-image-builder
  inputs for the qcow2 (source-image digest updated by Konflux nudge MRs).
- `argfile-saw-disk-image.conf` — shared inputs for the multi-arch
  disk-image container: the list of per-architecture digest files and the
  version.
- `argfile-saw-disk-image-amd64.conf`, `argfile-saw-disk-image-aarch64.conf`
  — one qcow2 digest per file, one owner each. The Konflux nudge MRs of
  `saw-qcow2-disk-image` and `saw-qcow2-disk-image-aarch64` touch only their
  own file, so two parallel nudge MRs merge without reverting each other
  (issue #21).

## Hermetic build (RHAI-15892)

The `saw-bootc` build is hermetic: the Konflux `prefetch-dependencies` task
downloads every RPM pinned in `rpms.lock.yaml` (Hermeto) and the build
itself runs without network. The activation key (`rhel-ai-activation-key`)
is used only by the prefetch task, which registers to fetch the entitled
cdn.redhat.com content (RHEL 9.8 EUS BaseOS/AppStream + RHEL AI 3.6).

- `rpms.in.yaml` — package list and repo sources; resolved by
  `rpm-lockfile-prototype` into `rpms.lock.yaml`, which pins exact
  versions. Packages already in the base image are excluded.
- `repos/` — repo files for lockfile generation and MintMaker refresh;
  they use `$SSL_CLIENT_CERT`/`$SSL_CLIENT_KEY` so MintMaker injects the
  activation-key credentials.
- `bin/generate-rpms-lockfile.sh` — regenerates `rpms.lock.yaml` when the
  package list changes (needs a registered host or activation key).
- MintMaker refreshes `rpms.lock.yaml` automatically on drift. It also
  regenerates the lockfile inside the base image PR: the `packageRules`
  entry in `renovate.json` calls `rpm-lockfile-prototype rpms.in.yaml`
  as a post-upgrade task, so `argfile-saw.conf` and `rpms.lock.yaml`
  change together. The `refresh-rpm-lockfiles` preset cannot do this: it
  matches upgrades to lockfiles by containerfile name, and `BASE_IMAGE`
  lives in the argfile.

For the RHEL AI productization team this is also the prototype for
hermetic builds in the RHEL AI bootc components, which are larger and more
complex.

## Release

Every disk-image-container build publishes automatically: the Konflux
ReleasePlan (`saw-disk-image-containers-stage`) auto-releases each arch's
wrapper to `quay.io/aipcc/saw-golden-image/`, tagged from the image
version label plus timestamp. The trigger is a merge to `main` touching
the component's files — no release branches, no tags. The bootc source
container is published alongside (`saw-bootc-stage`), tagged in lockstep
and referenced from the disk image's labels: it is what makes the disk
reproducible and keeps bootc upgrade open as an update path for running
VMs. Nothing in SAW consumes it today — only the disk-image containers
are imported by the `openshell-gateway` DataSource.

## Open items

- Konflux secrets: the activation key (`ai-aipcc-cicd/rhel-ai-activation-key`)
  and the registry pull secret are synced into `ai-incubator-tenant` from
  corp Vault by External Secrets Operator — no manual secret copies. The
  `vault-approle` secret-id and `trusted-ca` ConfigMap the SecretStore
  needs are applied out-of-band, as in every other tenant using this
  pattern.
- Per-arch artifact-pull secrets (`saw-qcow2-disk-image-image-pull`,
  `-aarch64`): required by the wrapper builds to pull their qcow2
  artifacts from the tenant workloads registry; credentials pending.
- `.tekton/` pipelineruns: land with Konflux onboarding (branch
  RHAI-10799/tekton-pipelines).
- nodejs/nmap-ncat: pending confirmation against the installer package.
- Falcon/Vector: not included; decision pending.

## References

- Tracking: [RHAI-10799](https://redhat.atlassian.net/browse/RHAI-10799)
- Repo scaffold: [RHAI-5877](https://redhat.atlassian.net/browse/RHAI-5877)
- Assignment: [RHAIRFE-3509](https://redhat.atlassian.net/browse/RHAIRFE-3509)
- Build pattern: `redhat/rhel-ai/containers/bootc`
- Architecture: "SAW Golden Image & Installer Architecture"
