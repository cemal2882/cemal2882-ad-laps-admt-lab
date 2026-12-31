# Migrating Users with the Active Directory Migration Tool (ADMT): Intraforest and Interforest

**The Active Directory Migration Tool (ADMT)** is a free Microsoft tool that migrates Active Directory objects such as users, groups and computers from one domain to another. The version used here is **ADMT 3.2**, the last version, which replaces all earlier ones. Microsoft offers only limited support for it and has not updated it for Windows Server 2022, so this combination is used here for lab purposes only.

A migration can be done in two ways:

- **Intraforest:** Between two domains in the same forest. Users and groups are moved and removed from the source domain.

- **Interforest:** Between different forests. The object is copied and stays in the source forest, which makes a **rollback** possible.

**The main job of ADMT** is to make sure users do not lose their existing access when they are migrated. A user migrated to a new domain gets a **new SID** (Security Identifier), but the permissions on the old resources still point to the **old SID**. ADMT copies the old SID to the **sIDHistory** attribute of the new object, so the user can keep accessing the old resources during the transition. Between forests, this also depends on the SID filtering configuration of the trust (see the end of the interforest section).

Note: Steps already explained in the intraforest section are not explained again in the interforest section.

## Intraforest Migration

| **Component**       | **Value**                                               |
|---------------------|---------------------------------------------------------|
| Target domain       | testlab.local — DC: WIN-R34LKTS90P6 (192.168.10.10)     |
| Source domain       | emea.testlab.local — DC: WIN-QLA755QFB0 (192.168.10.30) |
| Virtualization      | Oracle VirtualBox                                       |
| Network             | Internal Network (intnet), /24                          |
| ADMT / SQL location | On the target DC (testlab.local)                        |
| Versions            | Windows Server 2022, ADMT 3.2, SQL Server Express 2019  |

![Screenshot 1](images/01.png)

![Screenshot 2](images/02.png)

As the first two screenshots show, auditing must be enabled first. Account management auditing (Success and Failure) and directory service access auditing should be on in both the source and the target domain. Microsoft requires auditing for sIDHistory migration. A migrated object gets a new SID, and it needs sIDHistory to access the old resources.

Where to enable it: gpmc.msc → Default Domain Controllers Policy → Computer Configuration → Policies → Windows Settings → Security Settings → Advanced Audit Policy Configuration → Audit Policies → Account Management (Audit User Account Management) and DS Access (Audit Directory Service Access).

![Screenshot 3](images/03.png)

Next, I downloaded SQL Server Express 2019. ADMT needs a database to store its migration data.

I chose the Basic installation type because it is quick and standard, and then accepted the license terms. When this screen appears, note the instance name (SQLEXPRESS): the ADMT installer asks for it so that it knows where to store the migration data.

![Screenshot 4](images/04.png)

I then downloaded ADMT 3.2.

I clicked Next on the first screen and accepted the license. The installer then asks for the SQL Server instance that ADMT will use. After I entered it, the installation completed, as shown below.

![Screenshot 5](images/05.png)

![Screenshot 6](images/06.png)

I opened ADMT and started the Group Account Migration Wizard.

![Screenshot 7](images/07.png)

On this screen, I selected the source and target domains and clicked Next.

![Screenshot 8](images/08.png)

This step asks for the group to migrate. I clicked Add, typed the group name under “Enter the object names to select” in the Select Groups window, and then clicked Check Names, OK and Next.

![Screenshot 9](images/09.png)

The next screen asks for the target OU, which is where the migrated group will be placed in the new domain.

![Screenshot 10](images/10.png)

I also selected Copy group members because I wanted the users in the group to be migrated too.

![Screenshot 11](images/11.png)

This warning says that if group members are migrated together with the group, and some of them also belong to other global groups that have not been migrated yet, they will lose their membership in those groups.

![Screenshot 12](images/12.png)

If there is a conflict, for example a group or user with the same name already exists in the target domain, ADMT skips that object and does not migrate it.

![Screenshot 13](images/13.png)

The migration completed: two users and one group, with no errors.

![Screenshot 14](images/14.png)

This is the testlab.local domain. The group testmigratgroup and its users, which were originally in emea.testlab.local, are now here, and no copies remain in the source domain. Both domains are in the same forest, so ADMT moves users and groups instead of copying them. The object keeps its objectGUID, which must be unique in the forest. If the source object were not removed, there would be two objects with the same GUID. The old SID cannot belong to two accounts in the same forest either. Note: the target OU selected in the wizard was testfor, while this screenshot shows the objects in the personel OU.

## Interforest Migration

| **Component**       | **Value**                                              |
|---------------------|--------------------------------------------------------|
| Target forest       | contoso.local — DC: DC-CONTOSO (192.168.10.20)         |
| Source forest       | testlab.local — DC: WIN-R34LKTS90P6 (192.168.10.10)    |
| Virtualization      | Oracle VirtualBox                                      |
| Network             | Internal Network (intnet), /24                         |
| ADMT / SQL location | On the target DC (contoso.local)                       |
| Versions            | Windows Server 2022, ADMT 3.2, SQL Server Express 2019 |

![Screenshot 15](images/15.png)

In DNS Manager on the testlab.local DC, I created a conditional forwarder for contoso.local. The two forests are independent, so queries for contoso.local must be forwarded to the DNS server of contoso.local to be resolved.

![Screenshot 16](images/16.png)

Here I did the reverse: on the contoso.local DC, I created a conditional forwarder for testlab.local. DNS resolution in both directions is required because the two domains must be able to communicate during the ADMT migration.

![Screenshot 17](images/17.png)

![Screenshot 18](images/18.png)

I created a two-way forest trust between the two forests, because authentication and access to resources across the forests are needed during the migration. I also validated the trust.

![Screenshot 19](images/19.png)

Installing ADMT on the target DC (contoso.local) and selecting the SQL Server instance.

![Screenshot 20](images/20.png)

The ADMT 3.2 installation is complete.

![Screenshot 21](images/21.png)

Starting the User Account Migration Wizard.

![Screenshot 22](images/22.png)

Selecting the source domain (testlab.local) and the target domain (contoso.local).

![Screenshot 23](images/23.png)

Choosing to select the users from the domain.

![Screenshot 24](images/24.png)

The user selection screen; I clicked Add.

![Screenshot 25](images/25.png)

Selecting the user ahmet from testlab.local.

![Screenshot 26](images/26.png)

Selecting the target OU: migrated users in contoso.local.

![Screenshot 27](images/27.png)

I chose Generate complex passwords because Password Export Server (PES) is not installed. The second option, Migrate passwords, needs that service. ADMT writes the generated passwords to a plain text file (passwords.txt), so this file must be protected and deleted when it is no longer needed.

![Screenshot 28](images/28.png)

Target same as source: the migrated account gets the same state (enabled or disabled) as the source account. Migrate user SIDs to target domain is also selected, so that sIDHistory is populated.

![Screenshot 29](images/29.png)

To migrate the SID history, I authenticated with an account that has administrative rights in the source domain.

![Screenshot 30](images/30.png)

The selected option, Fix users’ group memberships, restores the memberships of the migrated users in groups that were migrated earlier.

![Screenshot 31](images/31.png)

This screen can exclude specific object attributes from the migration. I did not use it.

![Screenshot 32](images/32.png)

If the same user name already exists in the target domain, ADMT skips the object, logs a conflict and does not change the existing target account. This is the safer choice for a controlled and clean migration.

![Screenshot 33](images/33.png)

### Completed

The user ahmet from testlab.local was copied to the migrated users OU in contoso.local. The original account remains in testlab.local.

![Screenshot 34](images/34.png)

**The user’s old SID from testlab.local was also migrated, as the sIDHistory value shows.** This alone does not guarantee access to the old files and folders. By default, SID filtering on a forest trust removes sIDHistory SIDs from requests that cross the trust. To let ahmet use the old permissions, SID history must be allowed on the trusting side (testlab.local):

```
netdom trust testlab.local /domain:contoso.local /enablesidhistory:yes
```

This relaxes a security boundary, so it should only be used when the administrators of the other forest are trusted, and it should be turned off again after the migration. This write-up does not include an access test for the old resources.

![Screenshot 35](images/35.png)

I took snapshots so that I could roll back if something went wrong.
