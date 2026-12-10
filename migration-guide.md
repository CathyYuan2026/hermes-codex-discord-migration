# Detailed Hermes Migration Guide

By OSA CPA Professional Corporation

## 1. Inspect the Old Laptop

Run in Ubuntu:

```bash
whoami
echo $HOME
codex --version
hermes --version
hermes gateway status
ls -lah ~/.hermes
du -sh ~/.hermes/
```

Identify custom installations, memories, skills, databases,
project folders and automatic startup settings.

## 2. Export Ubuntu

Stop the Hermes gateway in Ubuntu:

```bash
hermes gateway stop
```

Save all active work. In Windows PowerShell:

```powershell
wsl --list --verbose
wsl --shutdown
wsl --export Ubuntu-24.04 D:\Hermes-Backup.tar
```

Once the export succeeds, restart the original gateway
using its existing startup method to minimize downtime.

## 3. Verify the Backup

Run on both laptops in PowerShell:

```powershell
Get-FileHash D:\Hermes-Backup.tar -Algorithm SHA256
```

Confirm that both checksums match.

Use secure storage with sufficient capacity.

## 4. Import Ubuntu on the New Laptop

Confirm WSL2 is available.

```powershell
wsl --status
New-Item -ItemType Directory -Path C:\WSL\Ubuntu-24.04
wsl --import Ubuntu-24.04 C:\WSL\Ubuntu-24.04 D:\Hermes-Backup.tar --version 2
wsl --list --verbose
```

Adjust distribution names and drive letters as necessary.

## 5. Prevent Duplicate Discord Gateways

Keep the new laptop offline during its initial startup.

Inspect and temporarily disable any Hermes login scripts,
systemd services and other automatic startup mechanisms.

Preserve the original Linux username in /etc/wsl.conf:

```ini
[user]
default=YOUR_ORIGINAL_LINUX_USERNAME
```

Restart WSL and verify that the new gateway is stopped
before reconnecting to the Internet.

## 6. Test Codex and Hermes

```bash
codex login status
codex exec --skip-git-repo-check "Say hello."
hermes
```

Check authentication, model responses, memories, skills,
conversation history and project files.

Reauthenticate securely if required.

## 7. Synchronize Recent Changes

Stop the old gateway and disable its automatic restart.

Use the SQLite backup API to create a consistent
database backup and verify its integrity.

Transfer updated sessions, memories and scheduled tasks.

Preserve a recovery copy of the new laptop's data before
replacing it. Ensure both gateways and database writers
are stopped during restoration.

## 8. Switch Discord

Start the gateway on the new laptop using the
appropriate startup method for your installation.

```bash
hermes gateway status
```

Send a Discord message and ask the bot to confirm
the current computer hostname.

Never run the same bot gateway on both laptops.

## 9. Final Verification

- Test Codex and Hermes.
- Test Discord responses.
- Verify conversation history and custom skills.
- Verify business project files.
- Restore one gateway automatic startup mechanism.
- Restart WSL and test the bot again.
- Keep the old installation as a recovery option.

## Security

Do not upload actual Ubuntu backups, database files,
authentication credentials, Discord tokens or
confidential business information to GitHub.

Use encrypted storage for sensitive backups.

## References

- https://learn.microsoft.com/en-us/windows/wsl/basic-commands
- https://learn.microsoft.com/en-us/windows/wsl/wsl-config

## Limitations

This guide describes our customized installation.
Other Hermes installations may use different paths
and startup mechanisms.

Individual scheduled tasks and external integrations
require separate testing.

Website: https://osacpa.ca
