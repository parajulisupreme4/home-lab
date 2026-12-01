# Active Directory Lab – lab.local

Windows Server 2025 domain controller running in VirtualBox, used to practise
AD administration and common service desk tasks.

## Environment

| Item | Value |
|---|---|
| Hypervisor | VirtualBox on Windows 11 (Lenovo Legion 5) |
| Network | VirtualBox NAT Network `LabNet` – 10.10.10.0/24 |
| DC01 | Windows Server 2025 Standard Eval (Desktop Experience), 4 GB RAM, 2 vCPU, 50 GB disk |
| DC01 IP | 10.10.10.10 (static), DNS 127.0.0.1 |
| Domain | `lab.local` (NetBIOS `LAB`), functional level Windows2025Domain |

## Build steps

**1. Isolated lab network.** Created a NAT Network so lab VMs can talk to each
other and reach the internet, separate from my home network.

![LabNet NAT Network](images/01-labnet.png)

**2. VM and OS install.** Windows Server 2025 with Desktop Experience.

![DC01 VM settings](images/02-dc01-vm-memory.png)

**3. Server prep.** Set the time zone (Kerberos needs accurate time), renamed to
DC01, and assigned a static IP with DNS pointing to itself.

![Static IP configuration](images/06-static-ip.png)

**4. Installed AD DS and promoted to a new forest.**

```powershell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
Install-ADDSForest -DomainName "lab.local" -DomainNetbiosName "LAB" -InstallDns
```

![Forest promotion](images/07-promote-forest.png)

**5. Verified the domain** and confirmed DNS resolution works.

![Get-ADDomain output](images/get-addomain.png)

## Directory structure

Created a fictional company (LabCorp) with OUs, security groups and users using
a PowerShell script.

```
lab.local
└── LabCorp
    ├── Users (IT, Sales, HR)
    ├── Computers
    └── Groups (GRP-IT, GRP-Sales, GRP-HR)
```

![ADUC showing LabCorp OUs](images/aduc-labcorp.png)

## Service desk tasks practised

- Password resets with forced change at next logon
- Account lockout investigation and unlock
- Disabling accounts for leavers
- Moving users between departments (OU and group changes)
- Setting and clearing account expiry dates for contractors

![Account expiry check](images/13-account-expiry.png)

## Lessons learned

- Group Policy can't be linked to the default Users/Computers containers, so
  users and computers belong in custom OUs.
- A domain controller needs a static IP and must use itself for DNS.
- An account set to expire "End of 29 Dec" is stored as 30 Dec 00:00, a common
  source of confusion.
## Windows 11 client (CLIENT01)

Built a Windows 11 Enterprise Evaluation VM on the same LabNet network
(4 GB RAM, 2 vCPU, TPM 2.0, Secure Boot) and joined it to the domain.

![CLIENT01 desktop](images/16-client01-desktop.png)

**Pointing the client at the DC for DNS.** The client got its DNS server from
the VirtualBox router, which doesn't know `lab.local`, so it couldn't find the
domain. I set DNS to DC01 and verified it before joining:

```powershell
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 10.10.10.10
Resolve-DnsName lab.local
Add-Computer -DomainName lab.local -NewName CLIENT01 -Credential LAB\Administrator -Restart
```

![DNS checks from CLIENT01](images/18-client01-dns-checks.png)

**Domain login.** Logged in as a domain user and confirmed with `whoami`.

![Logged in as lab\csmith](images/21-whoami-csmith.png)

CLIENT01 joined into the default Computers container, so I moved it to
`LabCorp → Computers`, where Group Policy can be linked.

## Group Policy: screen lock

Created `GPO-Screenlock` to lock idle computers after 5 minutes
(Computer Configuration → Security Options → Interactive logon: Machine inactivity limit = 300 seconds).

![GPO setting](images/22-gpo-screenlock-setting.png)

**Troubleshooting.** After `gpupdate`, `gpresult` showed only the Default Domain
Policy. The GPO wasn't reaching CLIENT01 until it was linked to the OU that
contains the computer.

![GPO not applied](images/23-gpresult-before-link.png)

After linking it to `LabCorp → Computers` and running `gpupdate /force`, the GPO applied.

![GPO linked](images/24-gpo-linked.png)
![GPO applied](images/25-gpresult-applied.png)

## Lessons from the client build

- A domain join fails if the client isn't using the DC for DNS. Check with `Resolve-DnsName` first.
- A GPO only applies when it's linked to the OU containing the computer. "Enforced" is only for resolving conflicts.
- `gpresult /scope computer` needs admin rights. A standard domain user gets "Access Denied".
- Standard users can't elevate. A UAC prompt needs admin credentials such as `LAB\Administrator`.
- Windows set the time zone to Sydney (with daylight saving) rather than Brisbane, which is an hour out in summer.

## Next

- [ ] Map a network drive with Group Policy
- [ ] Password and account lockout policy, then practise lockout tickets from CLIENT01
