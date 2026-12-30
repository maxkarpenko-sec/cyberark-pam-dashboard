# Settings

The settings are in `PAMDash.config.json` next to the script. The setup writes them, and only `pvwa` is required. A name with a dot, for example `evd.dir`, means a key inside a block: `"evd": { "dir": "D:\\EVD\\out" }`. A backslash in a path is written twice, comments are not allowed. After a change run `PAMDash.ps1 -Test`: an error in the file stops the script and is shown.

```json
{
  "pvwa": "https://pvwa.corp.example/PasswordVault",
  "auth": "CyberArk",
  "lang": "en",
  "evd": { "dir": "D:\\EVD\\out", "days": 7 },
  "ad": { "read": true },
  "servers": { "read": true },
  "backup": { "log": "E:\\Backup\\PAReplicate.log" },
  "probes": [
    { "kind": "gw", "name": "HTML5 Gateway", "host": "gw.corp.example" },
    { "kind": "ldaps", "name": "Domain controller", "host": "dc01.corp.example" }
  ],
  "licence": { "expires": "2027-06-01", "max": { "EPVUser": 50, "ExtUser": 10 } },
  "dates": [ { "name": "Vault certificate", "to": "2027-03-01", "note": "CACert.exe show" } ],
  "vaultVersion": "15.2",
  "archive": "D:\\PAMDash\\archive",
  "pages": [ { "out": "D:\\Share\\dba.html", "title": "DBA Safes", "safes": ["DB-*"] } ],
  "reports": [
    { "name": "Against the policy", "link": "#accounts?f=norule&c=account|server|policy|why", "file": "D:\\Reports\\norule {date}.xlsx", "days": ["mon"], "after": "07:00", "mail": ["audit@corp.example"] }
  ],
  "mail": { "smtp": "smtp.corp.example", "from": "pam@corp.example", "to": ["admin@corp.example"], "after": "08:00" }
}
```

- [PVWA and password](#pvwa-and-password)
- [More rights in the PVWA](#more-rights-in-the-pvwa)
- [Older versions of the PVWA](#older-versions-of-the-pvwa)
- [How much one run reads](#how-much-one-run-reads)
- [EVD](#evd)
- [Active Directory and Windows servers](#active-directory-and-windows-servers)
- [Addresses and certificates](#addresses-and-certificates)
- [Hardening](#hardening)
- [Linux servers](#linux-servers)
- [What counts as a problem](#what-counts-as-a-problem)
- [Pages, reports and mail for others](#pages-reports-and-mail-for-others)
- [Files](#files)

## PVWA and password

| Key | Default | What it does |
|---|---|---|
| `pvwa` | | Address of the PVWA, with `https://` |
| `auth` | `CyberArk` | How to log on: `CyberArk`, `LDAP` or `RADIUS` |
| `ccp.url`, `ccp.app`, `ccp.safe`, `ccp.object` | `ccp.app`: `PAMDash` | Take the password from the CCP before every run. The setup asks for these four |
| `ccp.thumbprint` | | Certificate of this computer for the CCP |
| `ccp.windows` | `false` | Log on to the CCP with the Windows user |
| `ignoreTls` | `false` | Do not check the certificate of the PVWA. Only for a lab |
| `threads`, `timeout` | `6`, `120` | Requests at the same time, and seconds to wait for an answer |
| `proxy` | `false` | Use the proxy of the system |
| `lang` | Windows language | `en` or `uk`: the script, mails, reports, and the page until somebody switches it |
| `out` | `PAMDash.html` | Where the page is written |

## More rights in the PVWA

With the group Auditors, **Audit Users** and **View system health** almost all of the page is there. The rest needs more, and the page works without it:

| Give the user | What appears |
|---|---|
| Group PVWAMonitor | The CPM queue, and the accounts that people used in the last 7 days. With this list PAMDash finds sooner who took a password |
| The same group, and make the user a subscriber of the reports | Failures of the PVWA reports, from version 14.6 on. The PVWA shows everybody only [his own reports](https://docs.cyberark.com/pam-self-hosted/14.6/en/content/webservices/get-reports.htm) |
| Group PVWAAccountsFeedAdmins, from version 13.2 on | Discovery |
| A group from `SecurityEventsFeedAuthorizationGroups` (PVWA, Options, General) | PTA events. By default it holds Vault Admins |
| Group Vault Admins | Connectors, the Master Policy and its exceptions. Do not do this in production |

- From version 14.4 on, access to the API can be limited. Then `AllowAPIAccess` (PVWA, Options, General) has to contain `*` or a group of this user.
- Auditors is [added to every Safe by the Vault](https://docs.cyberark.com/pam-self-hosted/14.6/en/content/pasimp/predefined-users-and-groups.htm). Safes from which somebody has removed the group, or old Safes of an upgraded Vault that never got it, are not on the page, and PAMDash cannot know about them.
- Auditors may watch session recordings. PAMDash does not open them. If this is still too much, add the user to single Safes with List accounts, View audit log and View Safe members. The page then shows only these Safes.
- The PVWA gives waiting access requests only to [those who can approve them](https://docs.cyberark.com/pam-self-hosted/14.6/en/content/webservices/getincomingrequestlist.htm). Do not give this right: with it the script could open access for others. All requests are in EVD.

## Older versions of the PVWA

| Missing | Since | What to do |
|---|---|---|
| The authorization View system health | 14.4 | Before 14.4 only Vault Admins see System Health. Do not ask for this group, write the Vault and the PSM servers into `probes` |
| How far the DR Vault is behind | 14.6 | The page shows only whether it is connected |
| Master Policy, PVWA reports, services and scheduled tasks of an account | 14.6 | Services and tasks are in EVD too |
| Space used in Safes | 15.2 | It is in EVD |

## How much one run reads

The PVWA gives some things only for one account or one user at a time. In a large Vault one run does not ask for all of them: the oldest answers come first, and the page says how much is known. The first number is for the scheduled task, the second for a run by hand.

| Key | Default | What it limits |
|---|---|---|
| `detailBudget`, `detailSeconds` | `400` / `1000` accounts, `180` / `20` seconds | Who holds an account, who used it last, what the CPM said |
| `usesBudget`, `usesSeconds`, `usesDays` | `200` / `1000` accounts, `180` / `20` seconds, `7` days | Without EVD: the activity log, who took a password. `usesBudget` 0 turns it off |
| `userBudget`, `userSeconds` | `3000` users, `180` / `20` seconds | Last logon, expiry and lock of a user |
| `safeBudget` | `200` | Space used in Safes, PVWA 15.2 and newer |
| `recordingDays`, `recordingMax` | `7`, `5000` | Session recordings |
| `foundMax`, `dependentMax`, `deletedMax` | `5000`, `20000`, `200` | Rows of Discovery, services and deleted accounts |
| `pta.read`, `pta.days` | on if there is a PTA, `7` | PTA events |
| `hide` | | Components that do not exist any more: name, user or address, for example `["PSM-OLD*", "10.1.2.3"]` |

The PVWA gives no more accounts than its own setting `MaxDisplayedRecords`, by default [20000](https://docs.cyberark.com/pam-self-hosted/14.6/en/content/pasref/options%20-%20accounts%20ui%20preferences%20views%20settings.htm).

## EVD

With the lists of Export Vault Data the page knows who took a password, applications included, and who changed what.

| Key | Default | What it does |
|---|---|---|
| `evd.dir` | | Folder with the lists UsersList, SafesList, FilesList, ObjectProperties and LogList, if you like also RequestsList, ConfirmationsList and Italogfile |
| `evd.exe` | | Path to `ExportVaultData.exe`: PAMDash starts it itself. No spaces in the paths |
| `evd.vault`, `evd.cred` | `Vault.ini`, `user.cred` | Its two files, next to it |
| `evd.hours` | `6` | How old the lists may get |
| `evd.days`, `evd.requestDays`, `evd.useMax` | `7`, `30`, `20000` | Days of the log, days of the requests, rows of "Who took passwords" |
| `evd.encoding`, `evd.zone` | found out by the script | Only if it was wrong: for example `1251`, and `local` or `utc` |

How to let PAMDash run it:

1. Create a second Vault user for EVD, as the [documentation](https://docs.cyberark.com/pam-self-hosted/latest/en/content/pas%20inst/evd-install.htm) says.
2. Unpack ExportVaultData of the version of your Vault into a folder without spaces, for example `D:\EVD`, and write the address of the Vault into `Vault.ini`.
3. Make `user.cred` there with `CreateCredFile.exe`, application type `EVD`, as the Windows user of the scheduled task.
4. Run `PAMDash.ps1 -Init`, answer `y` to question 5 and give this folder. The setup offers to close it. Whoever can write there could forge the log, so PAMDash does not read an open folder.

## Active Directory and Windows servers

| Key | Default | What it does |
|---|---|---|
| `ad.read` | `false` | Compare people and groups with Active Directory. Question 4 of the setup |
| `ad.roots` | domain of this server | Other domains: `["LDAP://DC=corp,DC=example"]` |
| `ad.computers`, `ad.privileged` | `true` | Compare the servers, and look for domain admins outside the Vault |
| `ad.groups` | | More groups that count as admin groups |
| `servers.read` | `false` | Read the Windows servers over WinRM. Question 4 of the setup |
| `servers.components` | `true` | Take PVWA, CPM and PSM from the PVWA, and the CCP from `probes` |
| `servers.agents` | `false` | Read the application servers with a CP agent too |
| `servers.list` | | More servers: `[{ "name": "Backup", "host": "backup01.corp.example", "role": "Backup" }]` |
| `servers.logs`, `servers.certs` | `true` | Read the last errors of the logs, and the certificates in the Windows stores |
| `servers.port`, `servers.ssl` | `5985`, `false` | Another WinRM port, or HTTPS with port `5986` |
| `backup.log` | | Path to `PAReplicate.log` |

The directory is asked over TLS on port 636. If this port is closed or its certificate is not trusted, port 389 is used with the encryption of Kerberos. PAMDash does not log on to a domain controller.

The Vault and the DR Vault are never opened, even if somebody writes them into a list.

## Addresses and certificates

| Key | Default | What it does |
|---|---|---|
| `network` | `true` | Check addresses from outside and read their certificates |
| `probeComponents` | PVWA only | `true`: also the RDP port of every PSM and the SSH port of every PSM for SSH. `false`: not even the servers of the PVWA. A monitoring system may take this for an attack, so tell its people first |
| `ports` | | Ports that are not the usual ones: `{ "psm": 3333, "psmp": 2222, "pvwa": 8443 }` |
| `probes[]` | | More addresses, see below |

One line of `probes` has `kind`, `name` and `host`, and may have `port`, `path` (which page to open) and `slow` (from how many milliseconds an answer is slow, `3000` if not given).

| `kind` | Usual port |
|---|---|
| `pvwa`, `ccp`, `gw` (HTML5 Gateway), `web` | 443 |
| `psm` | 3389 |
| `psmp` | 22 |
| `pta` | 8443 |
| `ldaps` | 636 |
| `vault` | 1858 |
| `psmhealth`, the page `/psm/api/health` of the [PSM health check](https://github.com/cyberark/epv-api-scripts/tree/main/PSM%20Health%20Check%20Install) | 443 |
| `tcp` | give the `port` |

The certificate of the Vault cannot be read from outside. Find its date with `CACert.exe show` on the Vault and write it into `dates`.

## Hardening

PAMDash runs [PAMCheck.ps1](https://github.com/maxkarpenko-sec/cyberark-hardening-check) 0.6.0 or newer on the servers of PVWA, CPM, PSM and CCP, always with `-AuditOnly`: it only looks. What is not passed is fixed on the server itself or in a GPO.

| Key | Default | What it does |
|---|---|---|
| `hardening.run` | `false` | Check once a week. The setup turns it on when `PAMCheck.ps1` lies next to the script and the servers may be read |
| `hardening.day`, `hardening.after` | `sun`, `03:00` | On which day, and not before which hour |
| `hardening.script`, `hardening.dir` | `PAMCheck.ps1`, `hardening` | Where the check is and where its reports go |
| `hardening.list` | | More servers: `[{ "name": "CCP", "host": "ccp01", "role": "CCP" }]` |
| `hardening.keep` | `12` | For how many days with a check the reports of a server are kept, at least `2` |

- Where WinRM is closed, run `PAMCheck.ps1 -AuditOnly` on the server and copy its HTML report into the folder `hardening`.
- `PAMDash.ps1 -InstallButton` adds the button "Check now" to the page on this computer, `-RemoveButton` takes it away.

## Linux servers

| Key | Default | What it does |
|---|---|---|
| `linux.read` | `false` | Read PSM for SSH, HTML5 Gateway and PTA over SSH |
| `linux.user` | `pamdash` | User on these servers |
| `linux.users` | | Another user for one kind: `{ "psmp": "proxymng7", "pta": "ptauser" }` |
| `linux.components` | `true` | Take PSM for SSH and PTA from the PVWA, the gateway and PTA from `probes` |
| `linux.list` | | More servers: `[{ "name": "gw2", "host": "gw2.corp.example", "kind": "gw" }]`. `kind` is `psmp`, `gw` or `pta`. A server may have its own `port` and `user` |
| `linux.key` | `PAMDash.key` | Private key |
| `linux.port`, `linux.timeout` | `22`, `90` | SSH port, and seconds for one server |
| `linux.ssh` | the one of Windows | Path to `ssh.exe` |

The commands for the servers are in the [README](../README.md#psm-for-ssh-html5-gateway-and-pta).

## What counts as a problem

| Key | What it does |
|---|---|
| `limits` | When something turns amber or red. All of them, with names and values, are on the page: Help > Limits |
| `known` | Problems to hide for everybody: `[{ "what": "app02", "until": "2027-01-31", "why": "will be removed" }]`. The page makes such a line for you: Hide > Copy the line that hides it for all administrators. PTA alarms cannot be hidden this way |
| `support` | Your own end of support for a version: `{ "14.2": "2027-06-30" }` |
| `vaultVersion` | Version of the Vault. No API gives it, and its support ends too |
| `licence.expires`, `licence.max` | End of the license and the number of users by type (PrivateArk Client: Tools, Report, License Capacity) |
| `dates` | Your own dates: `[{ "name": "Vault certificate", "to": "2027-03-01", "note": "CACert.exe show" }]` |

Dates are written like 2027-03-01.

## Pages, reports and mail for others

| Key | What it does |
|---|---|
| `pages[]` | A page with only a part of the data: `out`, `title`, `safes` (masks) and `show` (health, safes, accounts, people, sessions, requests, changes, uses, apps, found, pta, trend, hardening). With `safes` and without `show` it has these Safes, their accounts, sessions, requests, changes and who took passwords. Components, applications, Discovery and PTA events are not filtered by Safe: they go in as a whole if you name them |
| `reports[]` | A table as a file on schedule: `name`, `link` (the part after # in the address of the page), `file` (`.xlsx` or `.csv`, `{date}` becomes the date), `days` (mon to sun, every day if not given), `after` (07:00), `mail` (who gets it). Needs Edge or Chrome on the server |
| `browser`, `browserArgs` | Another browser for the reports |
| `mail.smtp`, `mail.from`, `mail.to` | A mail every morning: what broke, what is still broken, what to do today. No names of people or accounts |
| `mail.after`, `mail.always` | Not before `08:00`. `false` means no mail when everything works |
| `mail.port`, `mail.ssl`, `mail.windowsLogin` | `25`, no TLS, no logon. `windowsLogin` works only together with `ssl` |
| `mail.link` | Address of the page for the mail |
| `archive` | Folder for the log, one file a month. The Vault deletes its own after the retention period, this one stays. `-History` needs it |
| `csv` | Folder with all tables as CSV files, for example for Power BI |

The hours are those of the server with PAMDash.

## Files

| File | What it is |
|---|---|
| `PAMDash.html` | The page. `PAMDash-demo.html`, `PAMDash-history.html` and `PAMDash-works-<date>.html` come from `-Demo`, `-History` and `-After` |
| `PAMDash.config.json` | The settings |
| `PAMDash.cred.xml`, `PAMDash.task.json` | The password of the PVWA user, encrypted by Windows: for you, and for the scheduled task on this computer. With the CCP there is no password in them |
| `PAMDash.state.json`, `PAMDash.last.json`, `PAMDash.before.json` | History of 90 days, the last tables, the state of `-Before` |
| `PAMDash.log`, `PAMDash.trace.log` | Log of the runs, and all requests of a run with `-Trace` |
| `PAMDash.key`, `PAMDash.key.pub`, `PAMDash.known_hosts`, `PAMDash.read.sh` | For the Linux servers |
| `hardening` | Reports of PAMCheck |

All of them together are a map of your access rights and weak points. Keep the folder closed.
