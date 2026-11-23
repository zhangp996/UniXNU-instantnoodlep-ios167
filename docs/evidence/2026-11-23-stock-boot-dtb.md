# IN2020 stock boot DTB extraction

Source: `D:\IN2020domestic_11_13.1.0.185CN01_2023121122370000_MsmDownloadTool_Patched\IN2020domestic_11_13.1.0.185CN01_2023121122370000_解包\boot.img`

The stock Android boot image is 100,663,296 bytes. Its v2 header reports page size
4096, kernel size 45,099,024 bytes, ramdisk size 1,522,686 bytes, recovery DTBO size
0, and a DTB field of 11,028,247 bytes at address `0x1F00000`. The field starts at
file offset `0x02C78000`.

The raw DTB was extracted to the ignored local Mu-Silicium worktree path
`Resources/DTBs/instantnoodlep-stock-boot.dtb`. It has FDT magic `D0 0D FE ED`,
length 11,028,247 bytes, and SHA-256
`0575e440d24fb55cbb4d6bf0099fe923e9bfddec528c4655e38f5d8691e60552`.
It is a local build input and must not be committed.

This stock boot DTB is distinct from the 939,951-byte UEFI FDT recorded as
`uefi-instantnoodlep/Resources/DTBs/instantnoodlep.dtb` with SHA-256
`f7fa0c06d6719bd9a04f3a39be7fd117a527ced59904b5c76da8ae37c5de27f7`. That UEFI
FDT was not present in the supplied factory unpack directory or current device
worktree.
