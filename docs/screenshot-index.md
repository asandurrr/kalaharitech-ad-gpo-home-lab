# Screenshot index

All figures are stored in [screenshots/](screenshots/). Each thumbnail links to the original JPG. The figure numbers are used throughout the project documentation.

| Figure | Evidence |
|---|---|
| 01 | Host system specifications: 8 GB DDR4 memory and NVMe SSD |
| 02 | VMware Workstation Pro installer and Windows Server evaluation ISO download |
| 03 | Windows Server evaluation ISO mounted on the host |
| 04–05 | Domain controller VM configuration and VMware snapshots |
| 06–08 | Windows Server installation error, successful setup, and Administrator password configuration |
| 09–12 | Server role installation: AD DS, DNS, Group Policy Management; optional role selections are shown in the screenshots |
| 13–15 | Active Directory Users and Computers and branch OU structure |
| 16–21 | Creation of users and groups, group membership, and branch department groups |
| 22–25 | User, group, and computer objects across branch OUs |
| 26–28 | Domain controller IPv4 configuration and IP/DNS verification |
| 29–40 | Six custom Group Policy Objects, their settings, and GPO links |
| 41–45 | Windows 11 client VM creation, host storage constraints, and Windows 11 installation |
| 46–48 | Client network configuration, DNS lookup and ping failure while DC was offline, then successful connectivity |
| 49–57 | Client rename, domain join, computer object placement, and computer naming |
| 58–61 | First domain user's initial password change and successful sign-in |
| 62–65 | Domain account, policy restriction message, and local administrator comparison |
| 66–69 | Second domain user's first sign-in, wallpaper policy, and Control Panel restriction |
| 70 | `gpupdate /force` failure while the domain controller was unavailable |

## Browse the screenshots

The numbered images are intended to be viewed alongside the detailed report and implementation notes. Open individual figures from the [screenshots folder](screenshots/).

**Important:** The evidence records what was actually captured. A configured policy is not automatically treated as successfully tested; for example, Drive Mapping remains pending because the target network share was not created. Some troubleshooting causes are based on the author's notes and are marked as not directly evidenced in the detailed log.
