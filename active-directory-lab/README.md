# Active Directory Lab (Virtual Environment)

Built a two-machine Windows domain in VirtualBox to practice the account, network, and domain-join tasks done daily in IT support. A Windows Server 2022 domain controller hosts `lab.local`, and a Windows 10 client is joined to it and signs in with domain accounts.

**Completed:** December 2026

## Objective
Build an Active Directory environment from scratch and confirm it works end to end:
- Install and configure a domain controller (AD DS and DNS)
- Create an OU structure, users, and a security group
- Join a Windows 10 client to the domain and sign in as a domain user
- Document the problems hit along the way and how they were fixed

## Environment

| Component | Details |
|---|---|
| Hypervisor | Oracle VirtualBox |
| Domain controller | Windows Server 2022 Standard Evaluation (Desktop Experience), hostname `DC`, 4 GB RAM, 2 CPUs, 50 GB dynamic disk |
| Client | Windows 10 (64-bit), hostname `CLIENT01`, 4 GB RAM, 2 CPUs, 50 GB dynamic disk |
| Domain | `lab.local` (NetBIOS name `LAB`) |
| Network | VirtualBox Host-only adapter, no internet access |
| DC address | `192.168.56.10` / `255.255.255.0`, DNS `127.0.0.1` |
| Client address | `192.168.56.20` / `255.255.255.0`, DNS `192.168.56.10` (the DC) |

![VM overview](screenshots/25-vm-overview.png)
*Both VMs running in VirtualBox with their specs and Host-only adapters.*

## Steps Performed

### Part 1: Domain controller

**1. Created the VM** with unattended installation skipped, 4 GB RAM, 2 CPUs, and a 50 GB dynamically allocated disk.

![Skip unattended installation](screenshots/01-skip-unattended.png)
![DC VM settings](screenshots/02-vm-settings.png)
![DC storage](screenshots/02a-storage.png)

**2. Set the network to Host-only.** The VM started on a different adapter type, which would not let the client reach the DC, so I switched it to Host-only so both machines share an isolated network.

![Network settings](screenshots/02b-network-settings.png)

**3. Installed Windows Server 2022** and chose the Standard Evaluation (Desktop Experience) edition so the graphical admin tools are available. The Server Core option has no GUI.

![Edition select](screenshots/03-edition-select.png)
![Disk select](screenshots/04-disk-select.png)
![Server Manager](screenshots/05-server-manager.png)

**4. Renamed the server to `DC` and set a static IP** (`192.168.56.10`, DNS pointing to itself). Both were done before promotion, since renaming a domain controller afterward is harder.

![Rename](screenshots/06-rename.png)
![Static IP](screenshots/07-static-ip.png)
![ipconfig](screenshots/08-ipconfig.png)

**5. Installed the Active Directory Domain Services role.**

![Select role](screenshots/09-select-role.png)
![Install complete](screenshots/10-installation-complete.png)

**6. Promoted the server to a domain controller** with a new forest, `lab.local`.

![New forest](screenshots/11-new-forest.png)
![Prerequisites check](screenshots/12-prereq-check.png)

**7. Verified the promotion** after the restart: signed in as `LAB\Administrator`, confirmed AD DS and DNS in Server Manager, opened Active Directory Users and Computers, and checked that the directory services were running.

![Domain login](screenshots/13-domain-login.png)
![Roles dashboard](screenshots/14-roles-dashboard.png)
![ADUC](screenshots/15-aduc.png)
![Services](screenshots/16-services.png)

**8. Built the directory structure:** three OUs (`Employees`, `Groups`, `Workstations`), three test users in `Employees`, and an `IT Support` security group containing them.

![OUs and users](screenshots/17-ou-users-groups.png)
![Group members](screenshots/17a-group-members.png)

### Part 2: Windows 10 client

**9. Created the client VM** on the same Host-only network and installed Windows 10 with a local account (the VM has no internet).

![Client network](screenshots/18-client-network.png)
![Client edition](screenshots/19-client-edition.png)

**10. Set a static IP** of `192.168.56.20` with the DC (`192.168.56.10`) as the DNS server, then confirmed the client could resolve the domain.

![Client static IP](screenshots/20-client-static-ip.png)
![nslookup](screenshots/21-client-nslookup.png)

**11. Joined the client to `lab.local`** as `CLIENT01`, using a domain administrator account for the join.

![Domain join](screenshots/22-join-domain.png)
![Welcome to the domain](screenshots/22b-welcome-domain.png)

**12. Signed in as a domain user.** `whoami` returns `lab\jsmith`, and `ipconfig /all` shows the `lab.local` primary DNS suffix and the DC as the DNS server.

![Domain login on client](screenshots/23-client-domain-login.png)

**13. Moved the computer account** from the default `Computers` container into the `Workstations` OU on the DC.

![Client in ADUC](screenshots/24-client-in-aduc.png)

**14. Took VM snapshots** at each stage so any step could be rolled back.
- DC: Clean install, Before AD promotion, AD working, Client joined
- Client: Clean install, Joined to domain

![Before AD promotion snapshot](screenshots/snapshot-before-promotion.png)
![AD working snapshot](screenshots/snapshot-ad-working.png)

## Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| Windows Setup on the DC said it could not find the Microsoft Software License Terms | VirtualBox's unattended installation interfered with Setup | Recreated the VM with **Skip Unattended Installation** checked, then Setup ran normally |
| Install failed with "The computer restarted unexpectedly," the VM paused, and Setup said no OS was found | The host `C:` drive was completely full (about 2 MB free), so the virtual disk could not grow | Deleted the failed VMs and cleared space until the drive had over 100 GB free, then rebuilt the VM |
| "Next" was greyed out on the Features page, and the install finished with only Group Policy Management | The AD DS role was not checked on the Server Roles page, so only the default feature installed | Reopened Add Roles and Features, selected **Active Directory Domain Services**, and clicked **Add Features** in the pop-up |
| Could not set an IP address in the adapter properties (fields greyed out) | The adapter was still set to obtain an address automatically | Selected **Use the following IP address** first, then entered the values |
| DC adapter was not on a network the client could use | The VM was first set to a different adapter type | Changed Adapter 1 to **Host-only** on both VMs, with the VMs powered off |
| First `nslookup lab.local` on the client timed out | The DC's DNS service had likely not finished starting after a restart | Waited and retried, then the lookup returned `192.168.56.10` |
| Could not take screenshots during Windows Setup | The VM captured the keyboard, so host shortcuts did not work | Used VirtualBox's built-in screenshot (**Right Ctrl + E**) |

## Skills Demonstrated
- Virtual machine setup and network configuration in VirtualBox
- Installing and configuring Windows Server 2022
- Active Directory Domain Services and DNS installation and promotion to a domain controller
- Static IP addressing and DNS configuration
- Creating OUs, user accounts, and security groups in Active Directory Users and Computers
- Joining a Windows 10 client to a domain and signing in with a domain account
- Verifying a deployment with `ipconfig`, `nslookup`, `whoami`, and service checks
- Snapshot management and systematic troubleshooting (disk space, networking, role installation)

## Lessons Learned
- Check the host machine's free disk space before building VMs. A full drive caused several confusing failures that looked like Windows problems.
- Plan the network first. The client can only find the domain if both VMs share a network and the client's DNS points to the DC.
- Rename the server and set its IP before promoting it to a domain controller.
- Snapshots before risky steps make mistakes cheap to undo.

## Next Steps
- Practice help desk tasks: password resets, disabling and re-enabling accounts, and unlocking locked-out accounts
- Create a Group Policy and verify it on the client with `gpupdate /force` and `gpresult /r`
- Add PowerShell bulk user creation and an onboarding/offboarding checklist
