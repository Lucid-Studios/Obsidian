# Moving the runtime and choosing a storage target

[Obsidian](README.md) / Prototype notes · 16 December 2026

A drive letter can point to a different disk tomorrow. A copied runtime can also look complete until it tries to load a missing dependency. We tested how the host detects a changed storage target and an incomplete copy.

## What moves with the environment?

| Item | How the prototype handles it |
| --- | --- |
| Runtime files | Copy the approved set, including the kernel, virtual machine monitor, guest images and storage tools. Compare every file with its expected digest before and after copying. |
| Host prerequisites | The lab checked for the virtualization device and required software. Driver compatibility and a successful boot still need testing on each new host. |
| Storage selection | The operator chooses a directory on a local NTFS volume. The host records the volume and directory identities locally and checks them again before use. |

For example, suppose you select a folder on a removable drive, unplug it and connect another drive with the same letter and folder name. The path looks familiar, but the volume identity has changed. The intended response is to stop and ask for review. We tested that decision by substituting an identity in a test record.

## What we observed

We used two test environments on the **same physical computer**. The storage tool ran on the host. The guest had no drive attached and stayed on the same boot throughout the transfer test.

| Check | Result |
| --- | --- |
| Runtime transfer | All 32 files matched the expected digests. The checks also rejected a simulated missing kernel and a mismatched monitor digest. |
| Storage exercise | Each environment passed 30 checks using synthetic records, including encrypted writes, reads, signature checks and replacement of a writer key. |
| Refusal tests | Each environment rejected 24 invalid cases, including a changed volume identity, an edited receipt and a stale observation. |
| Repeat installation | A second attempt to install over the existing destination stopped without replacing it. |

A separate process compared the saved files with the digests in a retained receipt. The test worker had already discarded its temporary keys. That comparison showed that the files still matched. It did not demonstrate that another machine could decrypt them.

## When the clocks disagree

Some follow-up status checks returned no current result. In one measurement, the observation timestamp was slightly ahead of the clock checking it. The checker declined to treat that observation as current. We have yet to establish whether clock differences explain every occurrence.

An unavailable status leaves the guest's state uncertain. It gives the supervisor no reason to repeat a write.

## Next tests

- Move the runtime to a second physical host and verify that it boots with the required drivers.
- Attach a test volume to a guest and check what survives a host restart.
- Recover encrypted synthetic records on another machine and verify that revoked access stays revoked.

The project remains experimental. These results cover host-side testing with synthetic data. They do not establish production isolation or recovery of customer files.

[How the original empty environment handles stops](PROTOTYPE.md)
