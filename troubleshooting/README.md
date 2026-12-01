# Troubleshooting

Problems I've diagnosed and fixed in my home lab. Each write-up follows the same
pattern: symptom, investigation, root cause, fix and lessons.

| Date | Issue | Area | Key tools |
|---|---|---|---|
| Nov 2026 | [Windows 11 couldn't access a CasaOS Samba share (0x80004005)](2026-11-samba-windows11-guest-access.md) | Networking / file sharing | `ping`, `Test-NetConnection`, `testparm`, `smbpasswd`, `net use` |
| Dec 2026 | [User account locked out: policy, investigation and unlock](2026-12-account-lockout.md) | Active Directory | Default Domain Policy, `Search-ADAccount`, Event ID 4740, ADUC |
