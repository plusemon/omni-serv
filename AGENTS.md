# Agent Notes

## System install on Linux (when sudo password is required)

In this environment, interactive `sudo` may fail in non-interactive shells. If `sudo -n true` fails but a desktop session is available (`pkexec` present), use `pkexec` for privileged package install commands.

Example (Debian/Ubuntu package install):

```bash
pkexec bash -c 'dpkg -i /path/to/omniserv_<version>_all.deb && apt-get -f install -y'
```

Verify after install:

```bash
dpkg -s omniserv | grep -E 'Status|Version'
```
