# PAMDash: a morning dashboard for CyberArk PAM administrators

`PAMDash.ps1` reads CyberArk PAM Self-Hosted and writes one HTML page: what broke since yesterday, who is waiting for you, who can reach which server, who took a password and why, what was changed and what expires next. It is one PowerShell script without agents or modules, and it only reads.

**[Open the live demo](https://maxkarpenko-sec.github.io/cyberark-pam-dashboard/)** - invented data, nothing to install.

[![A walk through the page: overview, a broken component, search, who can reach a server, password failures by cause, certificates, who took a password, known problems](docs/demo.webp)](https://maxkarpenko-sec.github.io/cyberark-pam-dashboard/)

## What it shows

System Health in the PVWA tells you whether a component is connected to the Vault. This page does the rest of the morning check:

| Section | What is there |
|---|---|
| **Overview** | What has failed since the last working morning, with the first step for each failure. Older failures are folded below. A map of all components around the Vault |
| **Needs a decision** | Waiting access requests, people who cannot log on, accounts checked out for too long, new accounts that were never verified, Safes where nobody can approve |
| **PAM health** | Components, services, disks and logs of the PAM servers, certificates, hardening, everything that has an end date, trends for 30 days |
| **Access** | Type a person and see every account and server this person can reach. Type a server and see everybody who can reach it. People, groups, Safes, CP and CCP applications |
| **Accounts** | Password failures grouped by cause, services that still have the old password, platforms side by side, connectors, Discovery, domain admins whose passwords are not in the Vault |
| **Log** | PTA events, sessions, who took a password and why, access requests, changes in plain words, what was deleted and until when it can be restored |
| **Help** | 118 known CyberArk problems with cause and fix, searchable by error code |

Every table has filters and an Excel export, `/` searches everywhere. The page is in English and Ukrainian, light and dark, and it also works on a phone.

## It only reads

- The PVWA gets GET requests and the logon and logoff of the script's own user, nothing else. All addresses that may be asked are in one list in the code, `$MayAsk`. Any other request is refused before it leaves the server.
- It never asks the PVWA for a password, and it never logs on to the Vault server.
- Its PVWA user needs only the group Auditors and two authorizations to look, so the Vault would refuse a change as well.
- The page loads nothing from the internet and sends nothing.

To check this yourself, run `PAMDash.ps1 -Test -Trace`: every request to the PVWA is written to `PAMDash.trace.log`.

## Try it

Download [PAMDash.ps1](https://github.com/maxkarpenko-sec/cyberark-pam-dashboard/raw/main/PAMDash.ps1) and run it on any Windows computer:

```powershell
# The page with invented data. No settings, no network
powershell.exe -ExecutionPolicy Bypass -File .\PAMDash.ps1 -Demo -Open
```

## Set it up

**1. A user in the PVWA**, for example `pamdash`:

- CyberArk authentication, user type **EPVUser**, location `\`. A user sees only the people and groups of his own location and below. The password must not need a change at the first logon.
- Vault authorizations **Audit Users** and, from version 14.4 on, **View system health**.
- Member of the group **Auditors**. By default it sees the lists and the log of every Safe, but not the passwords.

It takes one EPVUser license.

**2. The script.** Put `PAMDash.ps1` on a Windows server next to your PAM servers. A separate management server is best. Without one, take the CPM server: people do not work on it, and its way to the PVWA is open already. Start PowerShell **as administrator**:

```powershell
powershell.exe -ExecutionPolicy Bypass -File .\PAMDash.ps1
```

The first start is the setup, four questions:

1. The address of the PVWA. It is tried at once, so a typing error or an untrusted certificate shows before you type a password.
2. Where the password comes from: you type it and Windows keeps it encrypted, or the CCP gives it before every run.
3. Refresh the page every 30 minutes?
4. Read Active Directory and the servers of PVWA, CPM and PSM too? For this your Windows user has to be an administrator on them.

The rest it does itself: it closes the folder to everybody except administrators and you, puts a shortcut on the desktop, makes the scheduled task, tries it once and opens the page.

What could not be read is listed in **Help > Data sources** together with what is missing. `-Test` shows the same in the console.

## Commands

| Command | What it does |
|---|---|
| `PAMDash.ps1` | Collects fresh data and opens the page, the same as the shortcut. The first time: the setup |
| `-Init` | The setup again. Now it also offers EVD, PSM for SSH, HTML5 Gateway, PTA and the backup log |
| `-Test` | Tries every source and shows what is refused. Writes no page |
| `-Before -Title "PSM upgrade"`, `-After` | Before and after maintenance, see below |
| `-Check all`, `-Check PSM01` | Runs [PAMCheck.ps1](https://github.com/maxkarpenko-sec/cyberark-hardening-check) on the servers, audit only, and puts the result on the page |
| `-History 90` | A page for the last 90 days, made from the archive (setting `archive`) |
| `-InstallTask -EveryMinutes 15`, `-RemoveTask` | Only the scheduled task |
| `-Config D:\PAMDash-DR\dr.config.json` | Another settings file, for a second environment |
| `-Lang en` | Language of the script, `en` or `uk` |
| `-Remove` | Takes everything away again: task, shortcut, saved password, settings, page and history |

All of them: `Get-Help .\PAMDash.ps1 -Detailed`. All settings: [docs/settings.md](docs/settings.md).

## Before and after maintenance

```powershell
.\PAMDash.ps1 -Before -Title "PSM upgrade to 15.2"
# do the work
.\PAMDash.ps1 -After
```

`-After` writes a page of its own: what does not work any more, what has changed (versions, services, certificates, Safes, permissions, platforms) and which component has really worked since then. A connection to the Vault proves nothing, so a CPM counts after it has changed or verified a password, a PSM after a session went through it, and the DR Vault after it has caught up. The whole report can be copied as text into the change ticket.

## Where the data comes from

| Source | What it gives | How to turn it on |
|---|---|---|
| PVWA REST API | Everything that is not in the rows below | always on |
| Network | Whether the PVWA answers, and its certificates | always on |
| Active Directory | Who is disabled or deleted there but still in the Vault, nested groups, domain admins outside the Vault | question 4 |
| PVWA, CPM and PSM servers (WinRM) | Services, disks, clock, versions of Chrome and chromedriver, errors in the logs, AppLocker, certificates in the Windows stores | question 4 |
| PAMCheck.ps1 | Hardening, once a week | `PAMCheck.ps1` 0.6.0 or newer in the same folder, and question 4 |
| EVD | Who took a password, applications too, who changed what, the log of the Vault | `-Init`, question 5 |
| PSM for SSH, HTML5 Gateway, PTA (SSH) | Services, disks, clock, versions, errors that repeat in the logs | `-Init`, question 5, and the commands [below](#psm-for-ssh-html5-gateway-and-pta) |
| Addresses you add | Whether PSM, CCP, HTML5 Gateway, PTA or a domain controller answer, and their certificates | `-Init`, question 5 |
| PAReplicate.log | When the last backup finished and which Safes are not in it | `-Init`, question 5 |

Without EVD the page knows less about the past: "Who took passwords" comes from the activity log of each account and has people only, and "Changes" compares two runs, so it shows what has changed but not who did it.

## Ports

All connections go out from the server with PAMDash.

| To | TCP port | For |
|---|---|---|
| PVWA | 443 | the data, the only port that is always needed |
| CCP | 443 | the password, if it comes from the CCP |
| Domain controller | 636, or 389 with Kerberos encryption | Active Directory |
| PVWA, CPM and PSM servers | 5985, or 5986 for HTTPS | WinRM |
| PSM for SSH, HTML5 Gateway, PTA | 22 | SSH |
| PSM | 3389 | its certificate, only if you turn this on |
| Vault | 1858 | EVD |
| Mail server | 25 | the morning mail |

DNS (53) and Kerberos (88) have to be open too, as for every member of a domain. The PVWA gives only the IP addresses of the servers, but WinRM needs their names, so DNS must have reverse records (PTR) for them.

## Security

- The page is a map of who has access to what. Keep it in a closed folder. If you write it to another place (`out`), close that folder yourself.
- A typed password is encrypted by Windows, but an administrator of this server can still get it. If this is too much, take the password from the CCP: then nothing is kept on the server.
- If PAMDash reads the other servers too (question 4), your Windows user is an administrator on all of them. Protect this server like the PAM servers. Without question 4 it needs only the PVWA.
- As long as other people can change the files, the scheduled task is not made, and an existing one stops with an error in `PAMDash.log`.
- If CyberArk hardening forbids Windows to keep passwords, the task refreshes the data of the PVWA and of its own server. Active Directory and the other servers are read when somebody opens the shortcut.
- Tell your SOC before you start: one user, one server, one task, every 30 minutes.

## Requirements and tests

- Windows PowerShell 5.1, that is Windows Server 2016 or newer. No modules and no internet access.
- A current Edge, Chrome or Firefox for the page, on any computer. Internet Explorer does not open it.
- Works with CyberArk PAM Self-Hosted 12.6 to 15.2. Tested in a lab with 14.6, PVWA and CPM hardened, and on Windows Server 2022 with a simulated PVWA, CCP and directory.

## PSM for SSH, HTML5 Gateway and PTA

PAMDash can read these servers over SSH: services, disks, clock, versions and errors in the logs. Root is not needed.

1. Install the OpenSSH client of Windows on the server with PAMDash. On Windows Server 2019 and 2022: `Add-WindowsCapability -Online -Name OpenSSH.Client~~~~0.0.1.0`.
2. Run `PAMDash.ps1 -Init` and answer `y` to question 5 and to the question about SSH. This makes the key `PAMDash.key.pub` and the script `PAMDash.read.sh`. The setup also shows the host key of each server and asks you to compare it. A server with an unknown or a changed key is not opened, so if one could not be reached now, run `-Init` again later.
3. Run the commands below as root on each server. `KEY` is the content of `PAMDash.key.pub`, `10.20.9.50` is the address of the server with PAMDash.

<details>
<summary><b>PSM for SSH</b></summary>

Without a session it lets in only its maintenance users, `proxymng` with a number. Take a free number: `id proxymng7` has to say `no such user`. Then write this user into `PAMDash.config.json`:

```json
"linux": { "read": true, "user": "pamdash", "users": { "psmp": "proxymng7", "pta": "ptauser" } }
```

```sh
U=proxymng7
useradd -m -s /bin/bash -c 'PAMDash, reads only' $U
chage -m 0 -M -1 -I -1 -E -1 $U
G=$(id -gn $U)
install -d -m 700 -o $U -g $G /home/$U/.ssh
echo 'restrict,from="10.20.9.50" KEY' >> /home/$U/.ssh/authorized_keys
chown $U:$G /home/$U/.ssh/authorized_keys; chmod 600 /home/$U/.ssh/authorized_keys
command -v restorecon >/dev/null && restorecon -R /home/$U/.ssh

# The logs. Everybody may write into the folder logs (333), and new logs would inherit that,
# so the rights of new files are given in full: as with the usual umask 022, plus read for PAMDash
L=/var/opt/CARKpsmp/logs
for D in $L $L/old; do
    [ -d $D ] && setfacl -m u:$U:rx,d:u::rwx,d:g::r-x,d:o::r-x,d:u:$U:rx $D
done
find $L -maxdepth 2 -type f -name 'PSMP*.log*' -exec setfacl -m u:$U:r {} +

# Only with AD Bridge
A=/var/opt/CARKpsmpadb
setfacl -m u:$U:x $A; setfacl -m u:$U:rx,d:u::rwx,d:g::r-x,d:o::r-x,d:u:$U:rx $A/logs
find $A/logs -maxdepth 2 -type f -name 'ADB*.log*' -exec setfacl -m u:$U:r {} +
```

If `/etc/ssh/sshd_config` has a line `AllowGroups`, add the group of this user to it (`id -gn proxymng7`). If the server takes the key and still asks for a password, put these lines before the first `Match` block, or at the end if there is none. Then `sshd -t` and `systemctl reload sshd`:

```
Match User proxymng7
    AuthenticationMethods publickey
    PasswordAuthentication no
    KbdInteractiveAuthentication no
```

</details>

<details>
<summary><b>HTML5 Gateway</b></summary>

```sh
U=pamdash
useradd -m -s /bin/bash -c 'PAMDash, reads only' $U
chage -m 0 -M -1 -I -1 -E -1 $U
G=$(id -gn $U)
install -d -m 700 -o $U -g $G /home/$U/.ssh
echo 'restrict,from="10.20.9.50" KEY' >> /home/$U/.ssh/authorized_keys
chown $U:$G /home/$U/.ssh/authorized_keys; chmod 600 /home/$U/.ssh/authorized_keys
command -v restorecon >/dev/null && restorecon -R /home/$U/.ssh

# guacd writes only to journald
usermod -aG systemd-journal $U

# T is the folder of Tomcat. If it came as a package, its logs are in /var/log/tomcat
W=/var/opt/CARKpsmgw/logs; T=/opt/tomcat
setfacl -m u:$U:x $T /var/opt/CARKpsmgw $W
setfacl -m u:$U:rx,d:u::rwx,d:g::r-x,d:o::---,d:u:$U:rx $T/logs $W/webapp
find $T/logs $W/webapp -maxdepth 1 -type f \( -name '*.log*' -o -name catalina.out \) -exec setfacl -m u:$U:r {} +
```

A gateway in a container cannot be read this way, only checked from outside.

</details>

<details>
<summary><b>PTA</b></summary>

CyberArk asks not to create users on PTA, so the key goes to `ptauser`, and it can run one script and nothing else. Copy `PAMDash.read.sh` to PTA and run the commands in that folder. After an update of PAMDash run `-Init` again and replace the script, the page reminds you of an old one.

```sh
U=ptauser; G=$(id -gn $U); H=$(getent passwd $U | cut -d: -f6)
install -d -m 755 /usr/local/lib/pamdash
install -m 755 PAMDash.read.sh /usr/local/lib/pamdash/read.sh
install -d -m 700 -o $U -g $G $H/.ssh
echo 'restrict,from="10.20.9.50",command="/bin/sh /usr/local/lib/pamdash/read.sh pta" KEY' >> $H/.ssh/authorized_keys
chown $U:$G $H/.ssh/authorized_keys; chmod 600 $H/.ssh/authorized_keys

for D in /var/log/pta /var/log/pta/app /var/log/pta/app/archive /var/log/pta/statistics; do
    [ -d $D ] && setfacl -m u:$U:rx,d:u:$U:rx $D
done
find /var/log/pta -maxdepth 3 -type f -name '*.log*' -exec setfacl -m u:$U:r {} +
```

</details>

<details>
<summary><b>A key that can run only one script, also on the other two</b></summary>

Put the script on the server with the two `install` commands from the PTA block. The line in `authorized_keys` is then, with `gw` instead of `psmp` for the HTML5 Gateway:

```
restrict,from="10.20.9.50",command="/bin/sh /usr/local/lib/pamdash/read.sh psmp" KEY
```

A service may create a new log with the rights 0600, and PAMDash loses its access after every restart. Then allow exactly this one command with sudo, it only reads:

```sh
echo 'proxymng7 ALL=(root) NOPASSWD: /bin/sh /usr/local/lib/pamdash/read.sh psmp' > /root/pamdash.sudoers
visudo -cf /root/pamdash.sudoers && install -m 440 /root/pamdash.sudoers /etc/sudoers.d/pamdash
```

```
restrict,from="10.20.9.50",command="sudo -n /bin/sh /usr/local/lib/pamdash/read.sh psmp" KEY
```

</details>

## License

MIT, see [LICENSE](LICENSE). The page contains the typeface [Fixel](https://github.com/MacPaw/Fixel) by MacPaw (SIL Open Font License 1.1) and icons from [Lucide](https://lucide.dev) (ISC), their licenses are inside the script.

Not affiliated with or endorsed by CyberArk or Palo Alto Networks.
