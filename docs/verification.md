# Verify your installed media server

This checklist verifies the user's own deployment. Run only the checks applicable to the selected configuration. Use disposable, legally obtained test media. Record outcomes privately; do not upload installation evidence to the reference repository.

| Check | Expected observation |
| --- | --- |
| Exact media mount | The confirmed filesystem is mounted at the intended path; downloads are not on the system disk. |
| Service identities | Applications run under their intended non-root accounts with the required groups and creation masks. |
| Service startup | Configured services start after the required mount is available. |
| Local access | Authorized clients can open the appropriate interfaces and authenticate. |
| Download | A small authorized torrent completes in the configured category directory; incomplete files remain outside finished libraries. |
| Import | A copied or relocated finished item appears at the expected library path, with the correct group and modes. |
| Seeding continuity | Required payload remains readable at its managed path after import; a controlled sample passes recheck; real upload counters and tracker credit are checked separately. |
| Metadata identification | Correct title, artwork and season/episode structure without external renaming of a shared torrent payload; verify actual mapped paths remain readable. |
| Playback | A representative client plays a sample; actual playback mode matches expectations. |
| Permissions | The actual service accounts can read/write only as intended. A new nested directory inherits the intended group. |
| Deletion | A designated user can delete a disposable item only when enabled; a read-only user cannot. |
| Reboot | After an approved reboot, the correct media volume and services return without manual intervention. |
| Absent mount | On disposable storage or a safe test target, dependent services do not write into an unmounted directory; verify startup refusal and safe stop behavior if configured. |
| Remote access (optional) | An authorized external client succeeds; an unauthorized client and direct public origin access are denied. |
| Restore | A selected backup can be restored to an alternate location or safe environment and verified. |

## Inspect the actual configuration

Replace all placeholders before running:

```sh
findmnt --mountpoint '<MEDIA_ROOT>' -o SOURCE,TARGET,FSTYPE,OPTIONS
df -h '<MEDIA_ROOT>'
systemctl show '<QBIT_SERVICE_UNIT>' -p User -p Group -p UMask -p RequiresMountsFor
systemctl show '<JELLYFIN_UNIT>' -p User -p Group -p RequiresMountsFor
sudo ss -lntup
sudo ufw status verbose
```

A successful service status alone does not prove that the correct disk is mounted, the download category resolves correctly or a particular client can play media. Use actual operations as evidence. Follow [seeding verification](seeding.md#verify-the-ability-to-seed); a zero upload speed without peer demand is not a failure, and a Seeding label does not prove H&R compliance.

Do not unmount active production storage or deliberately break a working remote-access configuration. A test that would risk production data should be performed in a safe environment or marked not performed. Record each result as passed, failed, not applicable or not tested. If an applicable security or storage check fails, keep the affected feature disabled until corrected.

For diagnosis see [troubleshooting](troubleshooting.md).
