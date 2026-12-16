# Troubleshooting

Each case lists the evidence available. Where an error screen was not captured, that is stated rather than reconstructed. Figure numbers match the [screenshot index](screenshot-index.md).

| # | Problem | Cause | Fix | Evidence |
|---|---|---|---|---|
| 1 | "Windows cannot find the Microsoft Software License Terms" during server setup | Suspected fault with VMware Easy Install or the ISO setup process | Installation later completed on a rebuilt VM. Exact fix **[Not evidenced]**; skipping Easy Install and attaching the ISO manually is the recommended route | Fig. 6, 7 |
| 2 | "Windows cannot create the object IT because the specified group already exists" | Group names must be unique across the domain, and "IT" was used in more than one branch | Branch prefixes: `WDH-IT`, `KTM-IT` and so on. Error dialog **[Not evidenced]** | Fig. 15, 16 |
| 3 | Windows 11 setup failed: not enough space on the disk | The 60 GB virtual disk was below the 64 GB minimum | VM recreated with an 80 GB disk. Failure screen **[Not evidenced]** | Fig. 44 |
| 4 | VMware: "The specified disk needs repair" | Left behind by the failed install | Client VM deleted and recreated **[Not evidenced]** | n/a |
| 5 | VMware: operation on the .vmdk file failed, not enough space | Host C: was full and the VM files were inside OneDrive | Snapshots deleted, files removed, VM recreated outside OneDrive (author notes). VMware error screen **[Not evidenced]** | Fig. 42, 43 |
| 6 | OneDrive: 4.9 of 5 GB full, sign-in error 0x8004de44 | VM files in a synchronised folder | VMs removed, recycle bin emptied, account unlinked and relinked. Errors **[Not evidenced]** | Fig. 3, 4 |
| 7 | Client could not reach the DC: "Destination host unreachable", nslookup timed out | The DC VM was not running, and the client must use the DC as its DNS server | Started the DC and pointed the client at `192.168.17.129` | Fig. 47, 48 |
| 8 | Domain join error: "The user name or password is incorrect" | Credential format (domain-qualified name required) and a guest/host clock difference (Kerberos tolerates about 5 minutes), per the author's diagnosis | Used `KALAHARITECH\\Administrator`. Error screen **[Not evidenced]** | Fig. 51, 52 |
| 9 | First-logon password rejected for length, complexity or history | The new password did not meet the domain Password Policy (12 characters, complexity) | Chose a compliant password | Fig. 59, 60 |
| 10 | `gpupdate /force` failed: no connectivity to a domain controller | The DC VM was powered off | Start the DC and re-run. The re-run is **[Not evidenced]** | Fig. 70 |
