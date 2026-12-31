# Windows LAPS Deployment and Verification

testlab.local — Domain Controller (DSRM) and Client (Local Administrator) Scenarios

## Part 1 — Domain Controller (DSRM Scenario)

### 1. Version Check and Schema Extension

I first checked whether the system supports Windows LAPS. The server runs Windows Server 2022 Standard Evaluation, build 20348. `Get-Command -Module LAPS` listed all the LAPS cmdlets, which shows that Windows LAPS is available on this system. Windows LAPS does not need a separate installer: it is built into the operating system and reached Windows Server 2022 with the April 11, 2023 cumulative update. This is one of the clearest differences from legacy LAPS.

I then extended the schema with `Update-LapsADSchema -Verbose`. The verbose output shows each step: the LDAP connection was created, the machine was confirmed to be joined to the domain (TESTLAB) and the process to be running elevated, DC locator found the domain controller (WIN-R34LKTS90P6, 192.168.10.10, site GIRESUN-MERKEZ), and finally the cmdlet connected to the DC that holds the Schema FSMO role.

The last step matters: schema changes can only be made on the domain controller that holds the Schema Master role. The cmdlet finds and connects to that DC by itself, but the account running it must be a member of Schema Admins.

![Screenshot 1](images/01.png)

### 2. Self-Permission and Domain Functional Level

I granted self-permission on the Domain Controllers OU with `Set-LapsADComputerSelfPermission`. This lets the machines in the OU write to their own msLAPS-\* attributes. The permission is required because the machine itself writes the password to AD (SYSTEM → computer account). I then checked the domain functional level with `Get-ADDomain`: Windows2016Domain, which meets the level required for password encryption and DSRM backup.

![Screenshot 2](images/02.png)

### 3. Creating the GPO

To create the GPO, I right-clicked the Domain Controllers OU and chose **Create a GPO in this domain, and Link it here...** This creates the GPO and links it to the OU in one step.

I linked the GPO directly to the Domain Controllers OU because the DSRM setting only makes sense for domain controllers. Linking it at the domain root would send the DSRM setting to every machine in the domain. Clients would ignore it, but widening the scope without a reason is not good practice.

The Domain Controllers OU already has the **Default Domain Controllers Policy**. I created a separate GPO instead of editing the default one. Several GPOs can be linked to the same OU: their settings are merged, and if two GPOs configure the same setting, the one with higher precedence (lower link order) wins. Leaving the default policies untouched also makes it easier to find out later where a setting comes from.

![Screenshot 3](images/03.png)

### 4. GPO Settings

After creating the GPO, I opened it for editing and went to Computer Configuration → Policies → Administrative Templates → System → LAPS. These are the settings I configured for the domain controller scenario:

**Configure password backup directory → Enabled (Active Directory).** Sets where the password is backed up. On my first attempt this was set to Azure Active Directory by mistake: the policy reached the machines, but the password was never written to AD and `Get-LapsADPassword` returned nothing. Changing the setting to Active Directory fixed the problem.

**Enable password backup for DSRM accounts → Enabled.** This is the core setting of the scenario. A domain controller has no regular local accounts, so there is no local Administrator account to manage in normal operation. The equivalent on a DC is the DSRM (Directory Services Restore Mode) Administrator account. Legacy LAPS could not manage this account; it is one of the new features in Windows LAPS.

**Configure authorized password decryptors → Enabled.** Sets which user or group can decrypt the encrypted password. If it is not configured, only the Domain Admins group can do so. As the description panel in the screenshot shows, the value must be a SID or a user or group name in DOMAIN\name format, and the managed device must be able to resolve that principal.

**Password Settings → Enabled.** Complexity is set to uppercase + lowercase + numbers + special characters, length to 14 characters, and maximum age to 30 days.

The other settings were left as Not configured. In a GPO, “Not configured” does not mean “off”: it means that the GPO does not manage the setting and the product default applies. For example, **Enable password encryption** shows as Not configured, but Windows LAPS encrypts the password by default, and the Windows2016Domain functional level meets the requirement. DSRM backup depends on encryption being enabled. Similarly, when **Name of administrator account to manage** is not configured, the built-in account is found by its well-known RID (500), not by its name. This is more reliable because it still works when the account name differs by system language.

To open the settings: right-click the GPO → Edit → Computer Configuration → Policies → Administrative Templates → System → LAPS.

![Screenshot 4](images/04.png)

### 5. Policy Processing and Verification

After finishing the settings, I ran `Invoke-LapsPolicyProcessing` to process the policy immediately. This command starts a LAPS processing cycle without waiting for the hourly background cycle. It does not download GPO changes, so a new or changed GPO must first reach the machine through a Group Policy refresh (for example, gpupdate /force).

I then verified the result with `Get-LapsADPassword -Identity WIN-R34LKTS90P6 -AsPlainText` (the password is redacted in the screenshot). The fields in the output mean the following:

- **Account: Administrator** — the managed account. On a domain controller this is the DSRM Administrator account, not a regular local Administrator.

- **Source: EncryptedDSRMPassword** — shows which attribute the password was read from. This value is direct evidence that the DSRM scenario works as expected; in the client scenario the field shows EncryptedPassword.

- **DecryptionStatus: Success** — the password is stored encrypted in AD and the account running the command can decrypt it. It also confirms that encryption is active even though it was not explicitly set to Enabled in the GPO.

- **AuthorizedDecryptor: TESTLAB\Domain Admins** — the principal allowed to decrypt the password. Members of this group can access the DSRM password of the domain controller, so its membership should be kept small and monitored.

- **PasswordUpdateTime / ExpirationTimestamp** — when the password was last updated and when it will expire. The difference is 30 days, which matches the maximum age defined in Password Settings in the GPO.

The DistinguishedName field shows that the object is under OU=Domain Controllers. The OU where I granted self-permission and the OU where I linked the GPO are therefore the same. The scenario only works if the policy and the write permission both apply to the machine.

![Screenshot 5](images/05.png)

### 6. Event Log Verification (Event ID 10018)

In addition to the PowerShell check, I looked at the log on the machine itself. LAPS keeps its own log in Event Viewer under Applications and Services Logs → Microsoft → Windows → LAPS → Operational.

**Event ID 10018** reports that LAPS successfully updated Active Directory with the new password. The level is Information, so this is a success record, not an error.

The important field in the event details is **User: SYSTEM**. It confirms that the machine itself, not an administrator account, generated the password and wrote it to AD. LAPS runs in the SYSTEM context and authenticates to the directory with the computer account. This is why I granted self-permission on the Domain Controllers OU earlier: without it, an access error would be logged instead of this event.

The **Computer** field shows WIN-R34LKTS90P6.testlab.local, so the record belongs to the domain controller and matches the DSRM scenario.

Together, this event and the `Get-LapsADPassword` output confirm both ends of the process: the event shows that the machine generated and wrote the password, and the cmdlet output shows that the directory stores it and that it can be decrypted.

**The timestamp (7/29/2026 7:24:45 PM)** is identical to the PasswordUpdateTime value in the `Get-LapsADPassword` output, so both pieces of evidence belong to the same operation.

![Screenshot 6](images/06.png)

## Part 2 — Client (Local Administrator Scenario)

### 1. OU Check

I confirmed that the client is in the correct OU. DESKTOP-FI9MCQM is in the tier 2 resources OU. This check matters because both the GPO link and the self-permission will be applied to this OU; if the machine were in another OU, the policy would never reach it.

![Screenshot 7](images/07.png)

### 2. Self-Permission

I granted self-permission on the tier 2 resources OU, which lets the computers in it write to their own msLAPS-\* attributes. The permission I granted earlier on the Domain Controllers OU does not cover this OU: permissions are inherited by child objects, not by sibling OUs. The schema extension was not repeated because it is done once per forest.

![Screenshot 8](images/08.png)

### 3. Creating and Linking the GPO

I created a separate GPO for the client scenario. The right pane shows that the “LAPS - Clients” GPO is linked to this OU with Link Order 1 and Link Enabled = Yes. I used separate GPOs because the DC and the clients are in different OUs and need different settings.

![Screenshot 9](images/09.png)

### 4. GPO Settings

Only two settings were configured in the client GPO: **Configure password backup directory** (Active Directory) and **Password Settings**. **Enable password backup for DSRM accounts** was left as Not configured because DSRM exists only on domain controllers and has no equivalent on client machines. This is the main difference between the two GPOs. **Configure authorized password decryptors** was also left as Not configured here, so the default (Domain Admins) applies.

![Screenshot 10](images/10.png)

### 5. Policy Processing and Enabling the Account

On the client, I ran `Invoke-LapsPolicyProcessing` in an elevated PowerShell session to process the policy immediately. I did not see a password rotation on the first attempt, and the LAPS Operational log contained **Event ID 10067**, which reports that the managed account (here the built-in Administrator) is disabled and must be enabled before it can be used. This account is disabled by default on modern Windows client installations. According to Microsoft, Windows LAPS manages the password of an account whether it is enabled or disabled, so 10067 on its own does not mean that rotation is blocked. I enabled the account with `Enable-LocalUser -Name Administrator` so that it could be used, and then forced a rotation with `Reset-LapsPassword` without waiting for the password to expire.

![Screenshot 11](images/11.png)

### 6. Verification

This is the evidence for the client scenario (the password is redacted in the screenshot). **Source: EncryptedPassword** differs from the EncryptedDSRMPassword value on the DC, so the managed account here is the built-in local Administrator, not DSRM. **DecryptionStatus: Success** shows that the password is stored encrypted and can be decrypted, and **AuthorizedDecryptor: TESTLAB\Domain Admins** shows who is allowed to decrypt it. The DistinguishedName field confirms that the object is under OU=tier 2 resources, so the policy and the write permission apply to the same place.

![Screenshot 12](images/12.png)

### 7. Event Logs

The client event log shows the steps of the rotation. The client runs Windows in Turkish, so the messages in the screenshot are in Turkish. The output lists the newest event first; in chronological order the events are:

- **10018** — Active Directory was updated with the new password

- **10020** — The local administrator account was updated with the new password. Account name: Administrator, **RID: 0x1F4** (500 in decimal, the built-in Administrator)

- **10004** — LAPS policy processing succeeded

![Screenshot 13](images/13.png)
