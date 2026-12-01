# Windows 11 couldn't access a CasaOS Samba share (0x80004005)

**Symptom:** Opening `\\192.168.1.207\supreme files` in Explorer showed
"Windows cannot access…", error code **0x80004005**. `net view \\192.168.1.207`
returned **System error 53** (network path not found).

## Investigation

Worked up the stack from network to authentication:

| Check | Command | Result |
|---|---|---|
| Is the server reachable? | `ping 192.168.1.207` | Replies, so the network is fine |
| Is Samba listening? | `Test-NetConnection 192.168.1.207 -Port 445` | `TcpTestSucceeded : True` |
| How is the share configured? | `testparm -s` (on the server) | `guest ok = Yes`, `map to guest = Bad User` |

The share was set up for **guest-only access** by CasaOS, which writes its own
config to `/etc/samba/smb.casa.conf`.

## Root cause

Two things combined:

1. **Windows 11 blocks unauthenticated guest SMB access by default.**
2. When connecting with a username, the login failed with **System error 86**
   (wrong password) even with the correct Linux password, because **Samba keeps its
   own password database**, separate from Linux logins. The user had never been
   added to it (`sudo pdbedit -L` showed nobody).

## Fix

On the server:

```bash
sudo smbpasswd -a puks
sudo pdbedit -L          # confirm the user is now listed
```

On Windows:

```powershell
net use * /delete /y
net use "\\192.168.1.207\supreme files" /user:puks
```

Then mapped a permanent drive. The first attempt gave **System error 1219**
(already connected with different credentials), so I removed the existing
connection first:

```powershell
net use "\\192.168.1.207\supreme files" /delete /y
net use Z: "\\192.168.1.207\supreme files" /user:puks /savecred /persistent:yes
```

## Lessons

- Troubleshoot in layers (network, port, service, authentication) instead of guessing.
- Samba passwords are separate from Linux passwords. Add users with `smbpasswd -a`.
- Windows 11 blocks guest SMB access, so use authenticated users rather than
  turning on insecure guest logons.
- CasaOS manages its own Samba config and may overwrite manual edits.
