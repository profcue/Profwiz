# Profwiz (User Profile Wizard) 24.8.1296 Download for Windows (x64)

![version](https://img.shields.io/badge/version-24.8.1296-00C853) ![platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011%20%7C%20Server-0078D4) ![installer](https://img.shields.io/badge/installer-About_8_MB-informational) ![SHA-256](https://img.shields.io/badge/SHA--256-published-00a86b)

## Introduction

Profwiz is ForensiT User Profile Wizard: it moves a Windows user profile to a new domain, Azure AD or local account while keeping files, settings and the desktop.

<p align="center">
  <a href="https://github.com/profhook/Profwiz/releases/tag/24.8.1296" rel="nofollow">
    <img src="https://img.shields.io/badge/DOWNLOAD-Profwiz_User_Profile_Wizard_24.8.1296_%C2%B7_About_8_MB-00C853?style=for-the-badge&logo=windows&logoColor=white" alt="Download Profwiz (User Profile Wizard)">
  </a>
</p>

| | |
|---|---|
| **Version** | 24.8.1296 |
| **OS** | Windows 11, Windows 10, Windows Server 2016 and newer (x64) |
| **License** | Freeware edition, with paid Corporate and Professional editions |
| **Size** | About 8 MB |
| **SHA-256** | Published with the release assets |

## Key Features

A Windows profile is tied to a security identifier, not to a user name. Change the domain and the same person gets a new SID, a new empty profile and a desktop that looks like a fresh install. Profwiz rewrites the profile's ownership to the new SID and updates the registry so the old files, application settings and mapped drives follow the account.

The wizard shows the profiles on the machine, lets you pick one, and asks for the account that should own it. At the end it can join the machine to the new domain in the same pass, which is why the tool is popular in domain consolidation projects.

The freeware edition does this one machine at a time, interactively. The Corporate edition adds a configuration file, silent operation, remote deployment and the ability to migrate several profiles in one run; the Professional edition sits between them.

Nothing is uploaded anywhere. The migration runs locally against the local profile and the domain controller, and the original profile folder is renamed rather than deleted, which is the safety net if the new account cannot log in.

The tool is small on purpose. It does not clone disks or move mailboxes; it changes profile ownership and lets Windows keep the rest. If the machine is being replaced rather than re-domained, a disk migration tool is the right choice, not this one.

## Works with

| | |
|---|---|
| **Operating system** | Windows 11, Windows 10, Windows Server 2016, 2019, 2022 |
| **Migration targets** | New Active Directory domain, Microsoft Entra ID (Azure AD) join, local account |
| **Editions** | Freeware, Professional, Corporate |
| **Corporate features** | Configuration file, silent run, remote deployment, bulk migration |
| **Rights** | Local administrator; domain credentials for the join step |
| **Disk** | About 8 MB for the MSI; the old profile stays on disk until removed |
| **Network** | Domain controller reachable for the join and for SID resolution |
| **Rollback** | The original profile folder is renamed, not deleted |

## Install

1. Back up the profile folder and create a restore point before anything else. The migration is reversible only while the old folder exists.
2. Run `Profwiz.msi` as administrator and accept the licence.
3. In the wizard, select the profile to migrate. The list shows the account, the SID and the size of each profile.
4. Enter the account that will own the profile: `DOMAIN\user` for a domain account, or the Microsoft account for an Entra ID join.
5. Choose whether to join the machine to the new domain now or later, then confirm. The machine restarts at the end.
6. Log in with the new account and check Outlook, OneDrive and mapped drives. The desktop and documents should be where they were.

## Silent install

```cmd
msiexec /i "Profwiz.msi" /qn
```

The freeware MSI installs the tool but still runs interactively. Unattended migration is a Corporate edition feature: it reads a configuration file with the target account and profile and runs without a wizard. Do not plan a bulk migration on the freeware edition.

## Verify the download

The MSI is small and the download page is plain HTML, so a substituted file would be easy to miss. Compare the SHA-256 with the release assets, and check the digital signature on the MSI before running it with administrative rights.

```powershell
Get-FileHash .\Profwiz.msi -Algorithm SHA256
```

## Troubleshooting

**The new account gets a temporary profile.** The profile was not reassigned before the first login. Log in with the old account, rerun the wizard, and reboot before signing in with the new one.

**Outlook asks to set up the account again.** The mail profile is stored per user; recreate it once. Mail data stays in the OST/PST files inside the migrated profile.

**Join to the new domain fails.** The machine cannot reach the new domain controller, or the credentials lack join rights. Test with `nltest /dsgetdc:newdomain` first.

**The wizard does not list the profile.** The profile belongs to another SID that is not loaded, or the tool is running without elevation. Start it as administrator.

## FAQ

**Is the free edition really free for business use?**

Yes for manual, one-machine-at-a-time migration. Bulk and silent migration require the Corporate edition.

**Can I undo the migration?**

Yes, while the original profile folder exists. The wizard renames it rather than deleting it, and you can point the account back.

**Does it migrate the Outlook profile?**

The data moves with the profile; the mail profile itself is rebuilt on first launch.

**Does it work with Entra ID joined machines?**

Yes. Choose the Microsoft account as the target instead of a domain account.

Back up the profile, run the wizard, point the profile at the new account, and reboot before the first sign-in.
