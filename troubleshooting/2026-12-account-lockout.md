# Account lockout: policy, investigation and unlock

**Scenario:** A user (`LAB\dlee`, Sales) can't log in and reports "my account is locked".
I configured a lockout policy, reproduced the problem from a domain-joined client,
traced the source, and resolved it.

## 1. Lockout policy

Account and password policies for domain accounts only take effect at the domain
level, so I set them in the **Default Domain Policy** rather than an OU-linked GPO.

Computer Configuration → Policies → Windows Settings → Security Settings →
Account Policies → Account Lockout Policy:

| Setting | Value |
|---|---|
| Account lockout threshold | 5 invalid attempts |
| Account lockout duration | 10 minutes |
| Reset lockout counter after | 10 minutes |
| Allow Administrator account lockout | Enabled |

![Lockout policy settings](images/lockout-01-policy-settings.png)

Verified on DC01:

```powershell
gpupdate /force
Get-ADDefaultDomainPasswordPolicy
```

![Policy verified](images/lockout-02-policy-verified.png)

## 2. Symptom

Five wrong passwords for `LAB\dlee` on CLIENT01. Windows 11 added a delay between
attempts ("Invalid credentials, delaying next attempt"), then:

![Account locked out](images/lockout-03-locked-out-message.png)

## 3. Investigation

Confirmed the lockout and the bad password count on DC01:

```powershell
Search-ADAccount -LockedOut | Select Name, SamAccountName
Get-ADUser dlee -Properties badPwdCount, LockedOut | Select Name, badPwdCount, LockedOut
```

![Locked out user found](images/lockout-04-search-lockedout.png)

Found the source in **Event Viewer → Windows Logs → Security**, filtered on
**Event ID 4740** (account locked out). The event shows the locked account and the
**Caller Computer Name**, which identifies the device that sent the bad passwords.

![Event 4740 showing CLIENT01 as the source](images/lockout-05-event-4740.png)

## 4. Resolution

Unlocked the account in ADUC: **David Lee → Properties → Account → Unlock account**.
(PowerShell equivalent: `Unlock-ADAccount dlee`.)

![Unlocking in ADUC](images/lockout-06-unlock-aduc.png)

The user then signed in successfully and set a new password.

![Logged in as lab\dlee](images/lockout-07-whoami-dlee.png)

## Lessons

- Lockout and password policies must be set at the domain level (Default Domain Policy).
- Event ID **4740** on the domain controller shows *which computer* caused a lockout.
  If a user keeps getting locked out, that's where to look (often an old saved
  password on a phone or second PC).
- Related events: **4625** failed logon (on the client), **4771** Kerberos
  pre-authentication failed (on the DC), **4767** account unlocked.
- Newer Windows defaults allow the built-in Administrator to be locked out too,
  so admin passwords need typing carefully on remote logins.
