# Windows Activation Failure, System Recovery & Windows 11 Upgrade

**Status:** Resolved · **Focus:** Windows support, data recovery, UEFI boot repair, OS migration

## Summary

A Windows 10 Pro gaming PC failed activation despite a matching product key and exhibited corruption across update, licensing, and boot components. I recovered the partition structure and EFI boot environment, then completed an in-place upgrade to Windows 11 Pro. The system returned to normal operation with files and applications preserved, activation restored, and system-integrity checks passing.

## Environment and constraints

- Windows 10 Pro → Windows 11 Pro; UEFI/GPT storage environment.
- Data preservation and restoration of normal boot behavior were primary requirements.
- Tools: TestDisk, Ubuntu Live, Ventoy, Rufus, Windows Setup, `diskpart`, `bcdboot`, SFC, DISM and `slmgr`.

## Investigation

I verified the edition and license-key match, reproduced the activation failure, and used SFC and DISM to investigate component corruption. The previous owner reported an incomplete Windows update preceding the failure. Activation and update service errors made a supported OS migration preferable to continued repair attempts.

| Subsystem | Recorded findings |
|---|---|
| Activation | `0xC004F002`, `0xC0000022`; licensing-service and DLL problems |
| Windows Update | Update checks stalled; servicing-stack damage suspected |
| Boot | EFI structure required reconstruction |
| Storage | Partition table required recovery after an inadvertent disk-clean operation during troubleshooting |

## Intervention

1. Communicated the partition-table incident and changed the immediate objective from installation to recovery.
2. Booted an Ubuntu Live environment and used TestDisk to identify and reconstruct the NTFS, recovery and EFI partitions.
3. Attempted an external file backup; the inconsistent NTFS state prevented a conventional mount. Built persistent recovery media for repeatable testing.
4. Recreated Windows installation media using Rufus in GPT/UEFI mode, rebuilt EFI boot files with `bcdboot`, and verified that Windows 10 booted again.
5. Completed an in-place Windows 11 upgrade to restore servicing and licensing components while retaining the recovered installation.
6. Re-entered the original Windows Pro key and verified activation.

## Validation and results

- Normal boot restored after partition and EFI reconstruction.
- Windows 11 Pro activated successfully.
- Files and installed applications preserved, as documented in the original case.
- Windows Update and driver functionality restored.
- `sfc /scannow` and `DISM /Online /Cleanup-Image /CheckHealth` reported healthy results.

## Lessons and safeguards

The partition-table incident reinforced the importance of explicit target verification and preserving data before disk operations. The recovery demonstrated the value of changing course immediately when a new failure mode appears, communicating the incident, and validating each restored subsystem before proceeding. Future work should use an independently verified backup and a separate confirmation for destructive operations. The supporting scripts are historical tooling, not a substitute for confirming the target disk.

## Supporting documentation

- [Troubleshooting workflow](docs/troubleshooting.md)
- [TestDisk recovery-media notes](docs/tools/testdisk-media.md)
- [Windows Setup storage drivers](docs/windows/driver-loading.md)
- [Historical session notes](docs/notes/session-notes.md)
- [USB preparation scripts](scripts/usb/)
- [Repository safety and tooling notes](AGENTS.md)

Client-identifying details omitted. Historical notes may contain early hypotheses or plans superseded by the final recovery workflow.
