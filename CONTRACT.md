# Proxmox host-tools configuration contract v2

This contract coordinates the independent Proxmox addons that may manage the
same host and the same VMs: `realpc-clean-build`, `pve-intel-gpu`,
`viogpu-custom`, and `osx-proxmox-addon` (wrapping upstream osx-proxmox-next).

Each addon is independently installable and removable and must not require any
other addon to be present. Coordination happens only through the shared
primitives below.

## Ownership marker (VM tags)  — new in v2

Addon ownership of a VM is recorded as a Proxmox tag in the `ht-` namespace,
written only to the main section (before the first `[snapshot]`).

- **Identity tags are mutually exclusive:** `ht-realpc` XOR `ht-osx`. A VM has
  at most one identity owner; an addon refuses to claim a VM that already
  carries the other identity tag.
- **Modifier tags stack:** `ht-vgpu` (pve-intel-gpu), `ht-viogpu`
  (viogpu-custom) may be present alongside an identity tag.
- **Unclaimed = untouched:** a VM with no `ht-*` tag is an ordinary VM; no addon
  reads or writes its configuration. Bringing a VM under an addon is an explicit
  claim.
- **Discovery** is by tag scan (`qm` / config), not by VMID ranges.

Tag writes preserve all existing tags (ht-* and foreign) and run under the lock.

## Locking

Every modifying operation takes the shared exclusive lock
`/run/lock/pve-host-tools.lock`. A tool waits at most 60 seconds and fails
without changing configuration when the lock cannot be acquired.

## Main configuration and snapshots

Only the main VM section before the first `[snapshot]` section may be changed.
Snapshot sections are never rewritten. `update` does not change VM
configurations; `configvm` is a separate explicit operation.

## Arguments

Fragments live in `/etc/pve-host-tools/args.d/<vmid>/NN-<tool>.args`.
`pve-intel-gpu` uses `50-pve-intel-gpu.args`. realpc may add `60-ast-vga.args`
(the bounded ast-vga display device, written by `configvm --ast-vga`).
`osx-proxmox-addon` may add `70-osx.args` (e.g. verbose-boot `-v`) on its own
`ht-osx` VMs.

realpc rebuilds its main `args:` value and then appends every fragment in
filename order. A fragment contains one line of QEMU arguments. Repeated
application is idempotent and does not duplicate fragment arguments.

Ownership is limited to the following settings:

- realpc: `machine`, `bios`, `localtime`, `tablet`, its base `args:` value,
  and normally `vga`;
- pve-intel-gpu: its `hostpciN` entries and corresponding
  `-set device.hostpciN.*` arguments for host devices `00:02.x` and `00:1f.3`;
- osx-proxmox-addon: `smbios1` (Apple identity), `vmgenid`, the NIC MAC and
  model, the OpenCore disks (`ide0`/`ide2`), boot order, and `70-osx.args`
  — only on VMs it owns (`ht-osx`).

realpc does not change those vGPU-owned entries. When a main-section
`hostpciN` entry contains host `00:02.0`, realpc leaves `vga` unchanged;
full IGD passthrough requires `vga: none`. Ordinary realpc VMs use a
non-VMware VGA adapter by default.

Because `ht-realpc` and `ht-osx` are mutually exclusive, realpc and
osx-proxmox-addon never both write identity (`smbios1`) to the same VM.

## GPU mode exclusivity (host device 00:02.0)

pve-intel-gpu drives host IGD `00:02.0` in exactly one mode at a time:

- **mediated** (`--mode vgpu`): `i915` keeps `00:02.0`; guests receive mdev
  (GVT-g `i915-GVTg_V5_*`) or SR-IOV VF children.
- **passthrough** (`--mode passthrough`): `00:02.0` is bound to `vfio-pci`
  and assigned whole to one VM; requires `vga: none`.

The two are mutually exclusive. `osx-proxmox-addon` never touches `00:02.0`:
macOS VMs run headless (noVNC, software framebuffer), and upstream's host-GPU
operations (`gpu-setup`, `igpu-install`) are disabled on hosts running this
contract. Upstream's Intel iGPU path supports only Tiger Lake and
Alder/Raptor Lake, so UHD 630 / Comet Lake is out of scope regardless.

## Host kernel, cmdline and KVM module

- realpc owns the host `kvm.ko` on disk
  (`/lib/modules/<rel>/kernel/arch/x86/kvm/kvm.ko`): strong mode installs the
  patched module there, keeps a `.realpc-orig` backup, and updates the initramfs.
- pve-intel-gpu owns GVT-g (`kvmgt`), which depends on and pins `kvm`.
- `osx-proxmox-addon` makes **zero** host kernel-cmdline, KVM-module-parameter
  (e.g. `ignore_msrs`) or vfio changes. Upstream host-check auto-fixes are not
  applied.

Because only one `kvm.ko` file exists on disk, realpc and GVT-g coexist by load
order: at boot the patched `kvm.ko` loads first and `kvmgt` loads on top of it.
A live swap (`rmmod kvm`) is impossible while `kvmgt` (or any
non-`kvm_intel`/`kvm_amd` module) holds `kvm`. Strong mode detects holders via
`/sys/module/kvm/holders`: no extra holder -> live swap; an extra holder present
-> staged install (write module + initramfs, require reboot; `install-kvm.sh`
returns exit code 10).

## State and rollback

Each tool writes `CONTRACT_VERSION=2` in its own state. realpc state is
`/root/realpc/.realpc-state`; vGPU state is `/var/lib/pve-intel-gpu/state`;
osx-addon state is `/var/lib/osx-addon/state`.

A full VM-config rollback is allowed only while the configuration hash still
matches the hash recorded after that tool's own write. If another tool has
changed the file, rollback restores only the rolling-back tool's own keys and
preserves the current fragments, other tools' `hostpciN`/identity entries, tags,
and snapshot sections.
