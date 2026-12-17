---
title: Active Directory Lab
nav_order: 2
---
# Active Directory Lab

*Status: in progress*

## Goal

Build a small Windows domain to practice the Active Directory tasks used in help desk and system administration work.

**Environment**

- Virtual Machine Manager on Fedora Linux
- Windows Server 2025 (evaluation), the domain controller
- Windows 11 Enterprise (evaluation), the client

## Steps

1. Installed Windows Server 2025.
2. Made the server an Active Directory domain controller.
3. Created organizational units (OUs), users and groups.
4. Placed each user in an OU and a group.
5. Joined the Windows 11 client to the domain.
6. Created a file share.

**Next steps:** create more shares and give users access to them, and practice resetting passwords and changing users' groups and OUs.

## Troubleshooting

**Problem:** I couldn't move an organizational unit.

**Cause:** The OU was protected from accidental deletion, which also blocks moving it.

**Fix:** In the properties of each OU I wanted to move, I unchecked "Protect object from accidental deletion", moved it, then checked the box again to restore the protection.

## What I Learned

The "Protect object from accidental deletion" setting blocks moving an OU as well as deleting it. After an intentional move, the box should be checked again so the OU stays protected.
