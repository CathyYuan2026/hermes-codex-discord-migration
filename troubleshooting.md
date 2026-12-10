# Troubleshooting and Migration Checklist

## Common Problems

| Problem | Solution |
|---|---|
| USB cannot hold the backup | Use exFAT or NTFS instead of FAT32. |
| USB is not visible in Ubuntu | Check its Windows drive letter and mount it. |
| Export reports socket warnings | Verify successful export and backup integrity. |
| SHA256 checksums do not match | Transfer the backup again. |
| Ubuntu starts as root | Configure the original default Linux user. |
| Duplicate Discord gateways | Stop the old gateway and disable automatic startup. |
| Codex authentication fails | Reauthenticate using your OpenAI account. |
| Recent conversations are missing | Synchronize sessions and the SQLite database. |
| Hermes does not start automatically | Check the configured startup mechanism. |

## Migration Checklist

- [ ] Inspect the original environment.
- [ ] Prepare secure backup storage.
- [ ] Export Ubuntu successfully.
- [ ] Restart the old Hermes service.
- [ ] Verify SHA256 checksums.
- [ ] Import Ubuntu on the new laptop.
- [ ] Disable duplicate gateway startup.
- [ ] Verify Codex functionality.
- [ ] Verify Hermes functionality.
- [ ] Synchronize recent data.
- [ ] Stop the old Discord gateway.
- [ ] Start the new Discord gateway.
- [ ] Test automatic restart.
- [ ] Test scheduled tasks and external integrations.
- [ ] Retain a secure recovery option.

## Key Lesson

Back up first, test before switching, and synchronize
again before the final migration.

Never publish credentials or confidential backup data.

OSA CPA Professional Corporation
https://osacpa.ca
