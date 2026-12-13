# ExtremeKernel for the Galaxy Note10 5G Korea (d1xks) — One UI 9

Unofficial branch of `Ocin4ever/ExtremeKernel` `sixteen`, used by the unofficial
Impulse ROM One UI 9 port for SM-N971N
(<https://github.com/flex1137/ImpulseROM/tree/d1xks-oneui9>).

## Changes from `sixteen`

- `kernel/cgroup/cgroup.c`: `cgroup_sk_clone()` also takes a
  `cgroup_bpf_get()` reference, matching the `cgroup_bpf_put()` in
  `cgroup_sk_free()`. Without it, One UI 9 / Android 17 eventually crashes on
  this 4.14 kernel (the same fix the Impulse ROM d2s kernel carries).
- KernelSU-Next stays at the submodule commit `2241696` (tag v1.0.9). Clone the
  submodule with **full history**: its version is computed from
  `git rev-list --count`, and a shallow clone yields 10201 instead of 12797,
  which the v1.0.9 manager rejects.

## Build

```sh
git clone -b d1xks-oneui9 --recurse-submodules https://github.com/flex1137/ExtremeKernel
cd ExtremeKernel
git -C KernelSU-Next fetch --unshallow --tags 2>/dev/null || true   # version 12797
./workflows.sh -m d1xks -k y -r n     # Neutron clang 18 (fetched by antman), KernelSU on
# output: build/out/d1xks/{boot.img,dtb.img,dtbo.img} and an ExtremeKRNL-layout zip
```

The build log should show `-- KernelSU-Next version: 12797`.

## License

GPLv2, as the Linux kernel (`COPYING`). Original work by ExtremeXT, Ocin4ever
and contributors; this branch only adds the change listed above.
