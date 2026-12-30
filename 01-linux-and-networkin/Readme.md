# Project 1: Linux and Networking (Server Hardening)

## Overview

I hardened SSH access to an Ubuntu server, using Kali Linux as the client. Each ran in its own virtual machine.

```mermaid
flowchart LR
    A["Kali Linux (client)<br/>private key"] -->|SSH| B["UFW firewall"]
    B --> C["Ubuntu (server)<br/>public key"]
```

## Summary of the procedure

1. Backed up the SSH configuration and took a VM snapshot
2. Set up SSH key authentication
3. Hardened the SSH configuration
4. Configured the UFW firewall
5. Validated the configuration and restarted SSH
6. Checked the connection and scanned ports with Nmap

The commands are in [procedure.md](procedure.md), and the full problem-solving notes are in [troubleshooting.md](troubleshooting.md).

## Challenges and solutions

| Challenge | Cause | Solution |
|---|---|---|
| A new client user could log in with a password | The server still allowed passwords | Disable password and keyboard-interactive authentication on the server |
| Configuration changes did not apply | Settings were still commented out with `#` | Removed `#` and restarted SSH |
| SSH failed and refused connections | `AllowUsers` and `DenyUsers` had no usernames | Found the lines with `sudo sshd -t` and corrected them |

## What I learned

- The private key stays on the client; the server holds the public key.
- Allowing a port in the firewall does not make a service listen on it.
- Validate the configuration before restarting.
- Backups help with recovery, but they do not prevent attacks.
