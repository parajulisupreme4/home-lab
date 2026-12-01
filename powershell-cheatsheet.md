# PowerShell Cheat Sheet

Commands I've used in my home lab, grouped by task. Words starting with `-` are
fixed parameter names; only the values after them change.

## Finding your way around

| Command | What it does |
|---|---|
| `Get-Command *ADUser*` | Find commands containing a word |
| `Get-Help Set-ADUser -Examples` | Show working examples for a command |
| `Get-ADUser csmith \| Get-Member` | List the properties an object has |
| `Update-Help` | Download full help pages (run once) |

## Network checks

| Command | What it does |
|---|---|
| `ipconfig` / `ipconfig /all` | Show IP address, gateway, DNS |
| `ping 192.168.1.207` | Check a device is reachable |
| `Test-NetConnection 192.168.1.207 -Port 445` | Check a specific port is open (445 = SMB file sharing) |
| `Resolve-DnsName google.com` | Check DNS is working |
| `Get-NetAdapter` | List network adapters and their names |

## Server setup (DC01)

| Command | What it does |
|---|---|
| `Set-TimeZone -Id "E. Australia Standard Time"` | Set Brisbane time (Kerberos needs accurate clocks) |
| `Get-TimeZone` | Check the current time zone |
| `Rename-Computer -NewName DC01 -Restart` | Rename the computer and reboot |
| `New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 10.10.10.10 -PrefixLength 24 -DefaultGateway 10.10.10.1` | Set a static IP |
| `Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 127.0.0.1` | Set the DNS server (127.0.0.1 = itself) |
| `slmgr /ato` | Activate Windows (result shows in a pop-up) |
| `Get-Service VBoxService` | Check a service is running |

## Installing Active Directory

| Command | What it does |
|---|---|
| `Install-WindowsFeature AD-Domain-Services -IncludeManagementTools` | Install the AD role and admin tools |
| `Install-ADDSForest -DomainName "lab.local" -DomainNetbiosName "LAB" -InstallDns` | Create a new domain and make this server a domain controller |
| `Get-ADDomain` | Show domain details (proves AD is working) |

## Everyday user tasks (service desk)

| Ticket | Command |
|---|---|
| List users in an OU | `Get-ADUser -Filter * -SearchBase "OU=LabCorp,DC=lab,DC=local" \| Select Name, SamAccountName` |
| Forgotten password | `Set-ADAccountPassword csmith -Reset -NewPassword (ConvertTo-SecureString "TempPass@123" -AsPlainText -Force)` |
| Force password change | `Set-ADUser csmith -ChangePasswordAtLogon $true` |
| Who is locked out? | `Search-ADAccount -LockedOut` |
| Unlock an account | `Unlock-ADAccount dlee` |
| Staff member left | `Disable-ADAccount fwilson` |
| Check if enabled | `Get-ADUser fwilson \| Select Name, Enabled` |
| What groups is someone in? | `Get-ADPrincipalGroupMembership anguyen \| Select Name` |
| Add to a group | `Add-ADGroupMember GRP-Sales -Members bcarter` |
| Remove from a group | `Remove-ADGroupMember GRP-IT -Members bcarter -Confirm:$false` |
| Move to another OU | `Move-ADObject (Get-ADUser bcarter).DistinguishedName -TargetPath "OU=Sales,OU=Users,OU=LabCorp,DC=lab,DC=local"` |
| Change department | `Set-ADUser bcarter -Department "Sales"` |
| Check account expiry | `Get-ADUser csmith -Properties AccountExpirationDate \| Select Name, AccountExpirationDate` |
| Accounts expiring soon | `Search-ADAccount -AccountExpiring -TimeSpan 60.00:00:00` |
| Remove an expiry date | `Clear-ADAccountExpiration csmith` |

## Joining a client PC to the domain

| Command | What it does |
|---|---|
| `Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 10.10.10.10` | Point the client at the DC for DNS |
| `Resolve-DnsName lab.local` | Check the client can find the domain |
| `Add-Computer -DomainName lab.local -NewName CLIENT01 -Credential LAB\Administrator -Restart` | Rename and join the domain in one step |

## Windows file sharing (Samba fix)

| Command | What it does |
|---|---|
| `net use * /delete /y` | Clear all saved network connections |
| `net use "\\192.168.1.207\supreme files" /user:puks` | Connect to a share with a username |
| `net use Z: "\\192.168.1.207\supreme files" /user:puks /savecred /persistent:yes` | Map a permanent drive letter |
| `Get-SmbClientConfiguration` | Show Windows SMB client settings |

## Linux server (Ubuntu/CasaOS)

| Command | What it does |
|---|---|
| `ssh puks@192.168.1.207` | Log in to the server remotely |
| `ip a` | Show the server's IP address |
| `sudo systemctl status smbd` | Check Samba is running |
| `testparm -s` | Check the Samba config |
| `sudo smbpasswd -a puks` | Give a user a Samba password (separate from the Linux password) |
| `sudo pdbedit -L` | List Samba users |
