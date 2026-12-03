# Kernel build #21 — host summary (2026-11-20)

> **Provenance.** The raw `logs/kernel.log` from build #21 was produced outside this
> repository and is not preserved here. This file transcribes the result recorded in
> `porting.toml` for revision `b24b1145b0b025fc3728a03db1aa829b7d3ef752`; treat it as a
> summary, not as a raw build log. The raw artifacts remain on the build host.

## Inputs

- Toolchain: fresh `/opt/unixnu-fresh` (Linux host), full `installhdrs` plus the
  private-header sync.
- Sources: xnu-8796.141.3 at `1b191cb5…` with the resolved device/OS patch series.
- Configuration: `instantnoodlep_defconfig` with `CONFIG_XNU_NATIVE_UFS=y`,
  `CONFIG_XNU_VERIFIED_ROOT_PROBE=y`, and `CONFIG_XNU_BUILD_ARCHIVES=y`.

## Result

All 13 archives build, including the device-owned `build-verified-root.py` (real kit
crypto, two header-only owner policies, boot probe) and `build-board-services.py`.
The final link gap was narrowed to four categories:

1. 11 `IOBlockStorageDevice` symbols imported by `libShengUfs.a`
   (`gMetaClass`, vtable, C2/D2, `requestIdle`, `doSetPriority`, `setProperties`,
   `doGetProvisionStatus`, `init`, `doUnmap`, `getProperty`) — the storage ABI
   binding;
2. `_arm64_platform_sleep_hook`;
3. `_boot_progress_poll`;
4. `_native_verified_root_probe`.

Items 2–4 were closed by `package/PlatformStubs.c` and
`package/VerifiedRootProbe.c`. Item 1 required the measured 20H392 storage ABI
(190 slots / 176 bindings), which was completed later the same day; the storage
binding layer and the first full `kernel.macho` were produced afterwards.

## Related records

- `porting.toml` (`storage` area, second host evidence entry).
- `docs/PROGRESS-2026-12-03.md` for the later device results.
