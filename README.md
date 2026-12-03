# UniXNU-instantnoodlep — iOS 16.7.16 (20H392) on OnePlus 8 Pro (IN2020)

Format 2 device repository for **OnePlus 8 Pro (IN2020, kona, SM8250)** targeting
**iOS 16.7.16 (20H392), iPhone X (iPhone10,6 / D221AP) arm64** identity.

- SoC support: [zhangp996/UniXNU-sm8250-common](https://github.com/zhangp996/UniXNU-sm8250-common) @ `3481a8b`
- OS profile: `profiles/os/ios-16.7.16-20H392` (constants measured from the restore image)
- Kernel source pin (repository): `xnu-8796.141.3` (public tag closest to the 8796.142 kernel
  in the restore image); the live hybrid kernel is documented in the progress snapshot

## State

**Updated 2026-12-03.** Device-verified on the unit (serial `fa8620b3`): the BootShim + Mu
firmware chain boots, XNU starts, the kona UFS component mounts the OS, SystemOS and Data
volumes, and launchd/backboardd/SpringBoard run. The visible iOS 16.7.16 desktop is
**not** reached yet: display is a single legacy frame without a present/retire
contract, touch reports no finger coordinates, and the Metal/Vulkan device is
unavailable (accelerator client slots exhausted).

The checked-in configuration still pins the xnu-8796 host-side chain. The live build
is a local hybrid (Darwin 23.6.0 / XNU 10063.141.1 with 20H392 volumes) built from an
uncommitted working tree; the porting record was reconciled on 2026-12-03, and freezing
that build tree into the repository is the next maintenance action. See
[docs/PROGRESS-2026-12-03.md](docs/PROGRESS-2026-12-03.md) for the measured state and
[docs/PORT-STATUS.md](docs/PORT-STATUS.md) for history.

## Commands

```sh
# from the UniXNU checkout
./unixnu defconfig instantnoodlep_defconfig -D ../UniXNU-instantnoodlep
./unixnu status --json -D ../UniXNU-instantnoodlep
./unixnu tree -D ../UniXNU-instantnoodlep
python3 scripts/porting-record.py check --device ../UniXNU-instantnoodlep
```

Build inputs that are not in any repository: the restore image (`--ipsw`), the Mu-Silicium
firmware checkout (`--uefi`), and the platform seed (`--unique-chip-id`).
