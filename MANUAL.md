# NetGuardian User Manual

Version 0.1.94 · January 2027

NetGuardian is a self-hosted console to manage, protect and reset the shared Windows PCs of school labs,
libraries and offices. One server runs in the school; each PC runs a small agent; staff use the console in a web
browser. It needs an activation code, and its licence sets how many PCs it can have
([section 23.6](#236-licences)).

This manual is for the people who install NetGuardian and for the staff who use it every day: IT technicians,
teachers and administrators. Labels are written as the console shows them in English. In Spanish the same
controls carry the Spanish name (for example **Restore** is **Restaurar**). Switch the language with **ES / EN**
at the top right of the console.

---

## Contents

1. [How NetGuardian works](#1-how-netguardian-works)
2. [Requirements](#2-requirements)
3. [Installing the server](#3-installing-the-server)
4. [First start: activation and owner account](#4-first-start-activation-and-owner-account)
5. [Signing in](#5-signing-in)
6. [A tour of the console](#6-a-tour-of-the-console)
7. [Adding PCs](#7-adding-pcs)
8. [Groups and PC types](#8-groups-and-pc-types)
9. [Protection and restore](#9-protection-and-restore)
10. [Working with selected PCs](#10-working-with-selected-pcs)
11. [Results and pending actions](#11-results-and-pending-actions)
12. [Power](#12-power)
13. [Classroom tools](#13-classroom-tools)
14. [Remote control, screens and the administrator terminal](#14-remote-control-screens-and-the-administrator-terminal)
15. [Files](#15-files)
16. [Software](#16-software)
17. [Maintenance](#17-maintenance)
18. [PC settings, restrictions and timetable blocks](#18-pc-settings-restrictions-and-timetable-blocks)
19. [Monitoring: dashboard, details, health and history](#19-monitoring-dashboard-details-health-and-history)
20. [Exporting data](#20-exporting-data)
21. [History: commands and log](#21-history-commands-and-log)
22. [Users and permissions](#22-users-and-permissions)
23. [Settings](#23-settings)
24. [Telegram alerts](#24-telegram-alerts)
25. [Network: UniFi, MikroTik and web filter](#25-network-unifi-mikrotik-and-web-filter)
26. [Companion programs](#26-companion-programs)
27. [Server administration](#27-server-administration)
28. [Troubleshooting](#28-troubleshooting)
29. [Security and privacy](#29-security-and-privacy)
30. [Appendix](#30-appendix)

---

## 1. How NetGuardian works

NetGuardian has three parts:

| Part | Where it runs | What it does |
|---|---|---|
| **Server** | One Windows PC that is always on (`netguardian-server.msi`) | Keeps the database, serves the console, talks to every agent, sends alerts, makes backups |
| **Console** | Any browser that can reach the server | Where staff see the PCs and act on them |
| **Agent** | Each managed PC (`netguardian-agent.msi`) | A Windows service that reports the PC's state and carries out commands |

Every command sent to a PC is signed with the school's own key. The agent checks the signature before it acts, so
only your server can control your PCs. Everything staff do is written to the **Log**.

Around them there is a family of small programs, the **AnyGuardian** family, which share the school's name, logo,
colours and language:

- **ConfigGuardian**: changes the school's look and the integrations, on the server's PC.
- **BugGuardian**: shows NetGuardian support what is going wrong (read only).
- **VisorGuardian**: opens reports and exported files in a readable window.
- **Diagnostic tool** (*Diagnóstico de NetGuardian*): checks why a PC or the server is not working.
- **DeskGuardian**: an optional remote desktop tool that NetGuardian can deploy and launch.
- **NetGuardian desktop app** and **Android app**: the console in its own window.

These are described in [section 26](#26-companion-programs).

**The PCs' clock.** Each time a PC starts and connects over https, the agent sets its clock to the server's time and, if
the hour still differs, its time zone to the school's. PCs in a Windows domain keep their domain's time. Keep the
server's own clock right: the PCs follow it.

### What works offline

- PCs keep applying their protection, restore schedule, restrictions and timetable blocks when the server is down.
- Commands to a PC that is off wait on the server until it connects, unless they expire first (each command has its
  own lifetime, shown in its dialog).
- The console needs the server. The server needs internet only for updates, Telegram alerts and Windows/Defender
  updates on the PCs.

---

## 2. Requirements

**Server PC**

- Windows 10, Windows 11 or Windows Server, 64-bit, always on.
- A fixed IP address or a DNS name the PCs can reach.
- Two free TCP ports: **8080** (http, used by the agents) and **8443** (https, used by the console). Both can be changed.
- Disk space for the database, uploaded installers, collected files and 14 daily backups.
- Microsoft WebView2 Runtime for BugGuardian, VisorGuardian and ConfigGuardian. Windows 10 and 11 have it; on
  Windows Server the installer adds it when there is internet.

**Managed PCs**

- Windows 10 or 11, 64-bit.
- Network access to the server's http port.
- Students must use **standard** (non-administrator) Windows accounts.
- Full-disk restore needs Windows **Education** or **Enterprise** with the Unified Write Filter (UWF) feature. On
  **Pro** and **Home**, NetGuardian restores the users' folders instead (see [section 9](#9-protection-and-restore)).
- Or a 64-bit (x86-64) Linux with `systemd`, with fewer functions: see [section 7.6](#76-pcs-with-linux).

**Console**

- A current Chrome, Edge or Firefox.
- **Show my screen** needs the console opened over https (or on the server itself with `localhost`).

---

## 3. Installing the server

The same `netguardian-server.msi` serves every school. Each school's identity and settings live in a file,
`config.inf`, and in the shared brand file `anyguardian.inf`.

### 3.1 With the wizard

Run the MSI as administrator on the server PC. The first time it asks, in 7 steps:

1. **Identity**: the application's name, the school's name and a welcome text for the sign-in page.
2. **Logo**: full path to a `.png`, `.svg` or `.ico` of at most 1 MB. Empty: only NetGuardian's icon is shown.
3. **Theme**: Pizarra, Tinta, Ladrillo, Grafito, Ciruela or Océano; whether the console opens light, dark or like
   the computer; and the language (Spanish or English).
4. **Network**: the http port (PCs) and the https port (console). They must differ.
5. **Class files**: the folder on the PCs used to send and collect files, and a folder on the server where collected
   files are saved.
6. **Security**: the password recovery key. Optional. Use at least 20 random letters or digits, never the school's
   tax number or anything public. A shorter key is ignored.
7. **Summary** and **Install**.

The installer:

- installs the **NetGuardian Server** Windows service, with its own Node.js and embedded database;
- opens the ports in Windows Firewall for the server program;
- keeps its data in `C:\ProgramData\AnyGuardian\NetGuardian\Server` (kept if you uninstall);
- installs **ConfigGuardian**, **BugGuardian** and **VisorGuardian** with Start menu shortcuts;
- creates the scheduled task **NetGuardian\Actualizar**, which installs server updates.

Upgrading to a newer version asks nothing: the existing settings are kept.

### 3.2 Silent install (several identical servers)

Prepare a `school.inf` (you can copy `config.inf` from an installed server). If it names a logo, put the logo next to
it. Then, as administrator, with the full path:

```bat
msiexec /i netguardian-server.msi /qn INF=C:\Install\school.inf
```

Or pass the values directly:

```bat
msiexec /i netguardian-server.msi /qn NOMBRE="North Labs" CENTRO="North High School" TEMA=tinta PORT=8080 HTTPS_PORT=8443 LOGO=C:\Install\logo.png CARPETA_RECOGIDA=D:\Collected
```

Add `AUTO_UPDATE=""` to install server updates only by hand (see [section 23.2](#232-updates)).

### 3.3 https and the certificate

The server makes its own certificate and serves the console on `https://<server>:8443`. Pages opened over http are
sent to https. The agents keep enrolling over http, then move to an encrypted connection pinned to the server's key.

Browsers warn about the certificate until it is trusted. On the sign-in page, **Download the server certificate**
gives you `netguardian-server.crt`. Install it in **Trusted Root Certification Authorities** on each computer
that opens the console, or deploy it by Group Policy. Without it, browsers warn and do not offer to save the
password.

To reach the console by an internet name or a public IP, add them in **Settings > https certificate** (see
[section 23.4](#234-https-certificate)).

---

## 4. First start: activation and owner account

Open the console (`https://<server>:8443`). The first page is **Set up your console**:

1. **This installation's id** (for example `VEC5-8GKG-46Q4`). Send it to whoever gave you NetGuardian. They make
   this server's **Activation code** from it. The id does not change when the service restarts, so a code already
   sent stays valid.
2. **Activation code**: paste it as you received it. It works only for this server.
3. **School or organisation name** and **Time zone**. All schedules (restores, timetable blocks, reports) use this
   time zone.
4. **Your name**, **User name** and **Password** (at least 12 characters).
5. **Create and sign in**.

This account is the **Owner**. The owner has every permission, sees every PC and is the only one who can change
server-wide settings (updates, backups, alerts, certificate). This screen appears only once.

---

## 5. Signing in

Open the console address and enter your **User name** and **Password**. After several wrong tries the sign-in page
asks you to wait a minute.

**Remember me for 30 days** keeps this browser signed in for 30 days instead of 12 hours. The password itself is never
stored. Leave it off on shared PCs.

**Forgot your password?** works only if the server has a recovery key (`ClaveRecuperacion` in `config.inf`). Type your
user name, the **Secret key** and a **New password**. After 15 minutes of failed tries it asks you to wait. Otherwise,
the owner sets a new password in **Users** ([section 22](#22-users-and-permissions)).

The sign-in page also offers:

- **Download the agent for the PCs** (`netguardian-agent.msi`).
- **Download the server certificate**.

**Sign out** is the icon at the top right.

---

## 6. A tour of the console

### 6.1 Layout

- **Left menu**, in groups: **PCs**, **Maintenance**, **Programs** and **Dashboard**; **Timetables**, **Map**, **Inventory** and **Students** (with its right); **Web filter**, **MikroTik**,
  **UniFi** and **Tablets** (these three when set up) and **Network boot** (with its right); and at the bottom **Credentials**, **Users** and **Settings**
  (only the owner has Settings). Each is an icon with its name under it, on a tile with its group's colour. On a phone the menu is a bar at the bottom
  with the first four; the others open from **More**, with the language and **Sign out**. Menus come up from the bottom of the screen;
  the long ones open part by part.
- **Header**: the school's logo beside its name (NetGuardian's own icon is always at the top of the menu), **Search PCs** (by name, IP or user), **ES / EN**, the light/dark button and
  **Sign out**. On a phone the box is in **PCs**; elsewhere, the magnifying glass takes you there.
- **Status bar** (bottom): total PCs, how many are online, **Live** (or **Reconnecting…** if the connection to the
  server dropped) and your name.

The console updates by itself: no need to reload.

### 6.2 The PCs page

At the top, the page title shows three figures: **online**, **protected** and **with warnings** (low disk, disk or
battery problems, repeated wrong passwords, a failed restore or Windows update, a restart pending). When some PCs wait for a restart after Windows updates, a fourth figure shows
**waiting for a restart**.

The **toolbar** has:

- the **group picker**: **All PCs** or one of your groups ([section 8](#8-groups-and-pc-types));
- **Is it ready?**, with a group open ([section 13.8](#138-is-the-classroom-ready));
- **{shown} of {total}**;
- **Show offline** (off by default), **Only protected** and **Only those waiting for a restart**;
- **External drives** (off until you turn it on; this browser remembers it): a mark beside every PC that has a USB stick, a USB disk or a memory card
  plugged in now, with its name, and how many PCs do. Point at it for its size and letter. **Only with an external drive** then leaves only those. A
  PC with agent 0.1.95 or later tells within seconds; an older one, up to an hour later, without size or letter. Phones, external Thunderbolt disks and
  PCs with Linux are not shown. To stop them being used: **Block USB storage** ([section 18.2](#182-restrictions));
- **Programs in view** (needs the *Install software* right and all groups): up to five programs whose mark shows beside every PC's name,
  ✓ installed, ✗ not installed, ? the PC has not reported its programs yet. Pick one from the list or write part of its
  name; the dialog says which installed names it recognises. Everyone in the school sees the same marks;
- **List** / **Cards** / **Classroom**: a table (the default), one small card per PC (a ring with the disk in use, who
  is signed in, its protection and its free space; those with warnings first, then online and offline; the arrow opens
  the rest), or a grid of live screen thumbnails ([section 14.3](#143-the-classroom-view));
- **Map**, with a group open: each PC where it is in the room, seen from the teacher's desk. **Place PCs** (needs the
  *Manage groups* right): pick a PC, then its place, up to 12 rows of 12. The PCs not placed stay in a list below.

### 6.3 The list

By default the list shows the status, **Name**, **Session**, **IP**, **Protection** and **Disk used** (a bar and the
percentage: amber over 80 %, red over 90 %). The status light is green when the PC is on, grey when off, yellow while it is busy (restarting, installing Windows updates,
waiting for a restart) and red when it needs attention (Windows Update failed, a failing disk); the reason is
written under the name. **Session** shows who is signed in now, or the last user and when.

**Columns** (the icon at the right of the header row) adds or removes columns: **IP**, **System**, **Windows version**,
**Protection**, **Restores**, **Last restore**, **Last baseline**, **Disk used**, **Total disk**, **Memory**, **Model**,
**Health**, **Connection** and others; **System** shows Windows and its version in one column (for example
**Win 11 Education - 24H2**). **Default columns** brings back the ones above. Drag the edge of a column header to
change its width; double-click the edge to fit the content. Columns and widths are kept in this browser.

**Connection** shows **WiFi** when the PC reaches the server over Wi-Fi, or the cable's speed (for example
**100 Mbps** or **1000 Mbps**).

Click a column header to sort by it. An **Old** badge next to the agent version means the server carries a newer
agent.

The arrow at the end of each row opens the PC's details ([section 19.2](#192-pc-details)).

### 6.4 Selecting PCs

Tick the box of each PC, or the header box for all those shown. Shift+click ticks a range. The **selection bar** is
always along the bottom: grey while nothing is selected, and with each button in its colour once PCs are ticked
([section 10](#10-working-with-selected-pcs)). On a phone the bar says which PCs are chosen over the
buttons that fit; the rest are in **More**, part by part. Each PC of the list has a **…** button with its menu and its details.

**Right-click** a PC (or the **…** button on a thumbnail) for its own menu: **View screen**, **Remote control**,
**PC details**, **History**, **Pending actions**, **Health report**, **Move to group**, **PC type**,
**Remove from the console…** and others. With several PCs ticked, the right-click menu acts on all of them.

### 6.5 Credentials

**Credentials** in the left menu keeps your sign-ins for other sites: name, site, username and password. Every admin has a
vault of their own, and only they can open it: not even the owner sees another admin's.

1. **Create your vault** with a **Vault password** of at least 12 characters, not the one you use for the console.
2. **Keep your recovery code.** It is shown only once. Write it down somewhere away from the computer.
3. **Add** a credential. The site is optional: with one, the card shows the site's icon and its name opens it. Buttons copy the
   username or the password and show the password. **…** has **Edit** and **Delete**.
4. **Put them in groups**, if you like. In a card's **…**, **Move to group** lists your groups and **New group…** makes one;
   **Remove from “…”** takes the credential out. **Group** in **Add** and **Edit** does the same. The list is split under each
   group's name, with **No group** last. A credential is in one group at most, and a group with nothing in it disappears.
   The names of the groups are encrypted too.

- The vault locks after 10 minutes without using the console, when you reload the page, when you sign out and with **Lock**.
- **Change password**, in the **…** beside **Add**, asks for the current vault password and gives you a new recovery code; the old one stops working.
- **I forgot the password** lets you in with the recovery code and a new password.
- **If you lose both the vault password and the recovery code, nobody can recover your credentials.** You can only start over,
  which deletes everything in the vault.
- Changing your console password does not change the vault's. Deleting an admin deletes their vault.
- It works only with the console open over https ([section 3.3](#33-https-and-the-certificate)).

Credentials are encrypted in your browser before they are sent (AES-256-GCM, with a key that comes from your vault password).
The server and its backups only hold the encrypted text. This does not protect you on a computer with malware, nor if someone
who controls the server changes the console it serves. The icons are asked from each site by your browser when the vault is open:
the NetGuardian server does not learn which sites you keep, but each of those sites sees that your browser asked for its icon.

---

## 7. Adding PCs

### 7.1 Create a group and a token

Every install token belongs to a group: PCs installed with it land in that group.

1. Create a group for the lab ([section 8](#8-groups-and-pc-types)).
2. In **PCs**, open the group picker and choose **Install token** in the group's menu.
3. Give the token a name if you like and press **Create token**.

The token never expires. You can see it again from the group's menu. If it leaks, **Revoke** it and create another.

### 7.2 Install the agent

**By hand**: download `netguardian-agent.msi` (from the token dialog or the sign-in page), open it on the PC and
enter the server address and the token.

**Silently** on many PCs (Group Policy, Intune, PDQ), as administrator:

```bat
msiexec /i netguardian-agent.msi SERVER=http://server:8080 TOKEN=lk_... /qn
```

The service enrols itself and retries every minute until the server answers. The PC appears in the console within
a minute.

**If the install stops with error 2502 or 2503**, Windows could not use its temporary folder. The token dialog shows a
PowerShell command to paste as administrator on that PC: it downloads the agent from the server and installs it with
the token.

**A PC will not install or does not show up?** Use the diagnostic tool ([section 26.4](#264-diagnostic-tool)).

### 7.3 Cloning a lab from one model PC

Preparing one PC and copying its disk to the rest is the fastest way to set up a lab. NetGuardian supports it:

1. **Model PC**: install Windows, the lab's programs and the agent (with a token). Check that it appears in the
   console, put it in its group and choose its settings.
2. **Clone** its disk to the other PCs with a sector-by-sector tool (Clonezilla, Macrium Reflect or your maker's
   tool). PCs of the same model are best: they share drivers.
3. **Switch on the clones** with network. Within a minute they appear in the same group with the same settings, all
   with the model's Windows name. The Log says "X joined as a clone of Y".
4. **Rename** them: select the group, **Rename**, pattern `LAB1-PC{n}` ([section 17.9](#179-rename)).

Notes:

- **Domain PCs**: run Sysprep on the model before cloning, or join each clone to the domain again. In a workgroup,
  the direct clone works.
- **Boards with no identifier**: some generic boards report an empty or shared id. NetGuardian then uses the system
  disk's serial number and the built-in network cards to tell PCs apart. If it still cannot tell, it asks
  (see below).
- **Replacing a PC's motherboard** makes it appear as a new PC with the same groups and settings. The old entry stays
  offline; you can remove it.

### 7.4 "May be the same PC"

When a new entry may be a PC already in the console (same board id and nothing else to tell them apart), a notice
appears above the list:

- **Merge with {old}**: the PC keeps the old entry's history, groups and settings. Allowed only while the old entry
  is offline, and only for agents 0.1.61 or later (older ones update themselves first).
- **They are different**: both entries stay.

### 7.5 Removing a PC

Right-click the PC > **Remove from the console…**, type its name to confirm and press **Remove from the console**.
Only a PC that is off can be removed. Its entry, settings, groups and results are deleted; the Log keeps what
happened. This cannot be undone.

If the agent is still installed on that PC, it shows as a rejected connection when it starts. Uninstall the agent
first, or enrol the PC again with a token.

### 7.6 PCs with Linux

PCs with Linux have an agent of their own. They share the list, the groups and the maps with the Windows ones; the
system's name and icon tell them apart, and the **Linux** filter shows only them.

**Install.** In the token dialog, open the **Linux** tab, choose **.deb** (Ubuntu, Debian, Linux Mint) or **.rpm** (Fedora,
openSUSE) and copy the command to a terminal of the PC. It downloads the package from your server, checks that it is the
one the console says, installs it and adds the PC. For a distribution with neither (Arch, Manjaro), download
`http://server:8080/downloads/netguardian-agent.tar.gz`, unpack it, run `sudo ./install.sh` and then
`sudo netguardian-agent enroll --server http://server:8080 --token lk_...`.

Tried on Ubuntu 24.04, Debian 13, Fedora 45 (with SELinux on) and openSUSE Leap 16.1. To install the `.rpm` without the console's
command, add `--nosignature` to `rpm`: Fedora refuses packages without a signature of its own kind, and the console's
SHA-256 already says that it is yours.

**What works**

| On Linux | Notes |
| --- | --- |
| Restart, Shut down, Turn on | Turning on needs a cable and Wake-on-LAN in the BIOS |
| Sign out, Rename | The name is written in lower case and needs no restart |
| Terminal (administrator) and Scripts | With `bash`, as root. The library has six scripts for Linux |
| Send files, Collect files | To `/srv/netguardian/Clase`, or the folders of **Settings > File folders**. Files are not opened on arrival |
| Agent updates | By themselves, like on Windows. If a version does not reach the server within 10 minutes, the PC goes back to the one it had and its diagnostics say why |
| Night maintenance | Turns PCs on and off; updates and programs show as not available |

The rest is only for Windows for now: protection and restore, screens and remote control, messages, lock, polls, cutting
internet, monitoring, programs and system updates. The console does not offer them on a PC with Linux. With both systems
selected, it says how many PCs an action leaves out.

**Good to know**

- Collecting never follows links made by a student, so that they cannot lead to system files. The result says how many
  files were left out.
- The on-screen notice before a restart needs `notify-send` (package `libnotify-bin` or `libnotify`) and a desktop.
- **A PC with Windows and Linux** has two entries, one for each system, and takes one licence seat when NetGuardian can tell
  that they are the same PC.
- **Cloned disks** join as new PCs, like on Windows ([section 7.3](#73-cloning-a-lab-from-one-model-pc)).
- **Remove the agent**: `sudo apt remove netguardian-agent` or `sudo rpm -e netguardian-agent`. To forget also what the PC is in
  the console: `sudo apt purge netguardian-agent`, or delete `/var/lib/netguardian`.
- **What the agent says**: `sudo journalctl -u netguardian-agent`.

---

## 8. Groups and PC types

### 8.1 Groups

Groups organise PCs by lab, building or site. They can have subgroups. A PC can be in several groups.

In the **group picker** on the toolbar:

- **New group** / **New subgroup**, **Rename**, **Delete group** (PCs are not deleted, they only leave the group;
  subgroups are deleted too);
- **Install token** for the group;
- drag PCs onto a group to add them.

From the selection bar: **Group > Add to {name}** or **Remove from {name}**. From a PC's menu: **Move to group**.

Admins can be limited to some groups ([section 22](#22-users-and-permissions)). They then see only those PCs.

### 8.2 PC types

Each PC can have one type: **Teacher**, **Administration**, **Classroom** or **Office**. Set it with **PC type** in the
selection bar or the PC's menu. A typed PC is seen and managed only by the owner and by admins with that type's right
(**See teachers' PCs**, **See Administration PCs**, **See Classroom PCs**, **See Office PCs**). Use it to keep staff
PCs out of the reach of lab technicians or teachers.

### 8.3 Map of the buildings

**Map** in the left menu draws each building with its floors, and each classroom or office in its place. The buildings and
rooms of the map are not groups: drawing them or choosing their PCs never creates, renames or changes a group.

**Looking and acting**

- Pick the building at the top and the floor at the left. Each room has the colour of its type, and says how many of its
  PCs are on and whether any has warnings. It is paler when all its PCs are off. Under the plan, a list says what each
  colour stands for. **Need attention** lists the rooms with warnings, on every floor.
- Click a room to see its PCs. **Select room** or **Select the whole floor** opens the usual selection bar
  ([section 10](#10-working-with-selected-pcs)).
- **Choose PCs** says which PCs are in the room (needs the *Manage groups* right). A PC is in one room only: choosing it
  takes it out of the one it was in. Its groups do not change.

**Devices of a room**: what it has besides PCs (needs the *Manage groups* right; everyone who can see the map sees them)

- **Add a device** enters it by hand. Say what it is (monitor, projector, TV or large screen, interactive whiteboard,
  printer, scanner, speakers, Wi-Fi access point, switch or other), its **Brand** and its **Model**. The boxes suggest the
  usual brands and the models you already wrote. **How many alike** adds several at once.
- **Serial number, PC and notes** is optional: which PC it is plugged into, and anything else worth knowing.
- **Screens found, not added** lists the monitors and projectors that the room's PCs report, with brand, model and serial
  number. Add one, or **Add all**. If you had already entered the same one by hand in that room, its number and PC are
  filled in. The built-in screen of a laptop is not listed. A printer is always entered by hand.
- Devices alike are shown together (*Dell P2422H ×25*). Click them to change one, or all of them at once: brand, model or
  **Room**, to move them.
- If a room is taken off the map, its devices are kept in **Devices without a room**: click one to give it another room.
  Moving a PC to another room does not move its screens.

**Drawing** (needs the *Manage groups* right over every PC, and a computer: on a phone the map is only to look and act)

1. **Building** adds one. **Edit map** changes one that exists.
2. **Floor** adds a floor. Start from **Central corridor**, **One row**, **Blank** or **Like the one below**.
3. Pick what to draw and drag on the grid. **More** has the rest: places with PCs (reception, library, meeting room, dining
   hall, gym, sick bay, break area, storeroom, technical room) and what helps to find the way (lift, ramp, playground,
   sports court, garden, car park). Drag a piece to move it and its corner to resize it, or use the arrows and Shift +
   arrows. **Undo** or Ctrl + Z goes back.
4. Click a piece to change its name or **What it is**. In a room, **Colour and type** gives it one of 12 colours: write
   what the colour stands for (for example, green for *Classrooms* and red for *Head office*) and it counts for the whole
   building. The next room only needs a click on that type.
5. **Save**. An unfinished drawing is kept in that browser tab until you save or discard it.

**Take off the map**, **Remove this floor** and **Delete the map** remove the drawing and which PCs were in each room. The
PCs and their groups stay as they are. Admins limited to some groups see the whole drawing, but only their own PCs in it.

In version 0.1.86 the rooms were groups. When the server updates, the map keeps its rooms and their PCs. The groups that
0.1.86 created stay too, because they may have programs or permissions: delete the building's group in **PCs** if you do
not use it, and the map does not change.

**Which rooms are taken**

**Occupancy**, above the plan, changes what the map tells: each room says whether it is **Taken**, by whom and until when, or
**Free**, from the [timetables](#86-timetables) whose rows are those rooms. A room in no timetable says **No timetable**.

Under the plan is the line of the day. Drag along it, or press an hour, and the rooms change as you move; with the keyboard, the
arrows move five minutes and Page Up and Page Down an hour. The taller the bar, the more rooms are taken at that hour. The two arrows by the time
jump to the previous or next change. Choose the day in the week below it, or with the date box; **Now** goes back to this moment. Press a
room for its whole day: on a computer the line then shows only that room.

### 8.4 Map of the network

**Map → Network** shows how the network is connected: what each device is, its IP and what it is connected to. The drawing arranges
itself. Drawing it needs the *Manage groups* right over every PC; an admin of some groups sees only their own PCs on it.

1. **Add device → Type it**: start with the router, then the switches **Connected to** it. The name, the type, the IP, the
   connection (cable, fibre or Wi-Fi) and the port are yours to write.
2. **Add device → PCs and inventory**: tick PCs with an agent and devices of the inventory; search a room to tick all of it.
   A PC takes its name, IP and whether it is on from its agent.
3. **Add detected** (with UniFi or MikroTik set up, and the right to see them): what they see and is not on the map. UniFi says
   what each device is connected to; the MikroTik only knows the addresses. The type of each one
   (printer, camera, phone…) is worked out from its name, from what it says of itself when it asks for an address and from its MAC; what
   can't be told is a **PC**. Change it on the device's card if it is wrong. Phones and tablets, maybe people's own, are listed apart.
   Only the network's own equipment and the PCs with an agent come ticked. Nothing is added on its own.

- Each device can have its **Make and model**. A PC's comes from its agent, an inventory device's from the inventory, and UniFi's and
  MikroTik's with **Add detected**.
- **Linked to** says which device of the inventory, or which PC, it is. Only those with an IP are offered, first the one with the same
  IP. Linked, both share one IP: change it on either side. The card keeps its own name. Unlinked, or if the device is taken off the
  inventory, the card keeps the last IP and model.
- **Credentials**, on each device's card, keeps your sign-ins for it: username, password and page. They go to your own vault
  ([section 6.5](#65-credentials)), so you must have one and open it with its password to see or add them. Only you see them:
  another admin sees the device but not that you keep something for it. **Lock** closes the vault; it also locks by itself after 10
  minutes without using the console. They are in **Credentials** too, and stay there if the device is removed from the map.
- **Several at once**: tick them in **Not connected** or in **List by IP** (a search and then the box at the top ticks all it found),
  choose **Connect to** and press **Connect**. In **Add detected** you can also choose where to connect those whose connection is not
  known.
- Four or more equal devices on the same switch are drawn as one icon with how many there are; routers, firewalls, switches and servers never are. Its details say, for example, *24 PCs · 20 on*. Click it to see each.
- Click a device to change it, to connect something to it or to remove it from the map. What was connected to a removed one goes to
  **Not connected**.
- The drawing shows each device as the icon of what it is. With the mouse on one, its name and IP unfold under it, and fold again 3 seconds
  after the mouse leaves. **Show details** unfolds them all; each browser remembers how you left it. A dashed frame is one that does not
  answer, and a dimmed icon a PC that is off.
- **Place by hand**, above the drawing, puts everything more or less where it is in your school. Drag each device; what hangs from it moves
  with it until you place it apart. **Add building** offers those of **Buildings** ([section 8.3](#83-map-of-the-buildings)), with their name, and
  **Another building** adds one that is only here. They are drawn behind: drag them, and drag their corner to resize them. With the
  keyboard, the arrows move and Shift + arrows resize. **Undo** goes back a step and **Arrange by itself** forgets where the devices were put.
  Nobody else sees it until you press **Save**. A phone shows the network as a list, without places, buildings or racks.
- **Racks**, for two or more devices at the same point. In **Place by hand**, drop one device on another, choose **Join** and give the rack a
  name. A rack is folded into one icon, with how many devices it holds and how many do not answer, and the lines of all of them as its own. Press it to
  open it, and its name to fold it again; each browser remembers which ones you left open. Open, the devices are stacked in one frame, each with its name, its IP, whether it answers and its own cables. Drop another device on the rack to add it;
  drag one up or down to change the order, or out of the frame to take it out. The frame moves as one. Without dragging: press a device and
  use **Put in a rack with** or **Take out of the rack**; press the rack to change its name, to **Unfold** or **Fold** it, or to **Separate the devices**. A rack only
  changes the drawing: connections, ports and cards stay as they are. **Arrange by itself** leaves the racks where they are.
- **Open its settings**, on the card of a router, a firewall, a switch or an access point, opens its own page in another tab: the one written in
  **Settings page**, or else the one of its IP. It is opened by your browser, so your computer must reach that network.
- **Number of ports**, on the card of a switch, a router or a firewall. **Inspect ports** then draws it with its ports: which are taken,
  by which device and whether it answers. Below are the devices on its ports and those with **No port assigned**. Click a port to put a device on it or
  take it off. Only what is connected by cable is there; what does not say its connection counts as cable.
- **Watch live**, inside **Inspect ports**, finds which device is on each port when the switch cannot tell. It works from a phone, in front
  of the switch. Do it when nobody is working: each device loses the network for some seconds.
  1. Connect the devices to the switch on the map first: only those are watched, and only if they are PCs that are on with an agent or
     have an IP that answers pings.
  2. Unplug a cable. In about 5 seconds the console says who was left without network and asks for the port: choose it from the list or on
     the drawing and press **Assign**, or **Don't assign**.
  3. Plug the cable back in and unplug the next one.

  Several at once mean that there is another switch on that cable; they can share a port. If everything falls it is probably the main
  cable. Do not unplug the server's cable, nor the access point your phone uses. A device moved to another switch loses its port.
- **Answers / No answer**: while the map is open, the server pings every device that has an IP and no agent, once a minute at most, and
  the title counts those not answering. **No answer** does not always mean off: the device may be off, without network, or not allow
  pings, as many Windows PCs and sleeping phones do. The server must be able to reach that network. It sends no alerts. Search
  *no answer* in **List by IP** to see only those.
- **List by IP** has every device in order of address, with search. The same IP on two devices is marked; PCs that are off
  do not count, since their address may have been given to another.
- Each device is connected to one other. A second cable between two switches cannot be drawn.

### 8.5 Inventory

**Inventory** in the left menu keeps what the school has and lets you check it in tables of your own. Everyone who can see PCs
can look at it. Changing it needs the *Manage groups* right over every PC, like drawing the map.

**Devices**

- The same list as the devices of the map ([section 8.3](#83-map-of-the-buildings)), with PCs and laptops without an agent,
  tablets, keyboards and mice too. **Own types** adds yours, for example *Microphone*.
- **Add a device** enters one, or several alike at once. PCs with an agent show up by themselves.
- Each one says where it is, or **Free**. Search by name, serial number, IP or place, or tick **Only free**.
- A device can have its **IP**. With one, **Add to the network map** puts it there; if the map already has something with that same IP, it
  offers to link the two instead.

**Tables**

Each table is a tab with its own name, columns and rows: *Classrooms*, *IT*, *Teachers*… **Edit tab**, in the **…** menu, renames or
deletes the one you are on.

1. **New tab**: give it a name, for example *Classrooms*.
2. **Columns**: tick the predefined ones you want in this tab. There are 20 to start with (computer, keyboard, mouse, touch,
   audio, network, monitor, video connection, lighting…), with Spanish names you can change. Unticking one hides it and keeps its
   values for when you tick it again. **New predefined column** makes another; the pencil changes or deletes one.
   - A change to a predefined column counts in every tab that uses it.
   - Deleting it leaves it, with its values, as a column of its own in the tabs where it is on. Where it is off, the values it
     kept are deleted and cannot be recovered.
3. **Add column**, for one of this tab only: give it a name and choose the **Column type**. **Save as a predefined column** also
   puts it with the others. Column names are always in capitals.
   - **List**: your own values, each with a colour. Start from *Good / Fair / Bad*, *OK / Damaged / Missing* or
     *Ethernet / Wi-Fi / No network*, or write yours.
   - **Yes or no**.
   - **Device**: one from the list, of the types you tick.
   - **Text**.

   **Default value** is what new rows start with, for example *OK*.
4. **Add rows**: tick rooms of the map, or write names, one per line. The number beside a ticked room is how many rows it gets: a
   room with several PCs takes one row per PC. They show as *Room 1 (1)*, *Room 1 (2)*… and more can be added later, here or with
   **Add more rows of this room** in a row's own window; they go behind the ones it has. **Numbered** adds many at once: with *INF01* and 20 you get
   *INF01* to *INF20*, skipping names already there. **With the data of** copies another row: its values, except the issues, and
   one more unit of each model it has. It takes the free units first and enters new ones if there are not enough. A PC with an
   agent is not copied: each row gets the one with its same name, if that PC is not placed yet. **Duplicate with numbered
   names**, in a row's own window, does the same from that row.

- Change a value in its cell; it is saved at once. Click the name of a column or a row to rename, move or delete it.
- **Order and size**: drag a column or a row by the dots beside its name, or press the arrow keys on them. Drag the right edge of a
  column to change its width and the bottom edge of a row's name to change its height; double-click the edge to fit the content.
  In a taller row, long texts use several lines. Order and sizes are saved with the table, for everyone.
- Values in amber or red count as issues: they stand out, and **Only issues** shows only the rows that have one.
- **Export to Excel** saves the table as you see it, all its rows included. In **Devices** it saves the list with its filters.
- On a phone each row is a card with its issues: tap it to see and change the rest. The columns, a new tab and the export are in the **…** menu.
- Click a device cell to choose one. **Assign** takes a free unit of that model. If none is left, **Add a unit** enters a new
  one. The arrow lists every unit and where it is; **Bring here** takes it from there.
- A device is in one cell only. In a row that is a room of the map, the table and the map always agree: putting a device in the
  cell moves it to that room, emptying the cell leaves it free, and moving it on the map empties the cell.
- Deleting a tab, a column or a row deletes its values, which cannot be recovered. The devices stay.

### 8.6 Timetables

**Timetables** in the left menu holds the ones your school needs: breaks and lunch of each year group, or who has booked the
computer room, the laboratory or the library. Everyone who can see PCs can look; changing them needs the *Manage groups* right. They
only inform: they do not turn on, lock or restart any PC.

1. **New timetable**: a name and its rows, one per line (year groups, rooms). For rooms, tick **Prevent bookings at the same
   time**: a second booking of the same hour is refused, and the console says who has it.
2. **Add**, or click an empty hour: what, who (optional), from and to, on **One day** or **Every week** on the weekdays you choose,
   until a date if you like.
   - **In which rows**: **All** is for every row, and also for those you add to the timetable later; **Only some**, for the ones you tick.
     Clicking an empty hour of a timetable that prevents bookings at the same time starts with that row only.
   - **At those hours it is**: **Taken**, or **Free** for a break. A free entry wins: the map shows the room as free at those hours even in the
     middle of a lesson, and it can be entered over a booking. It is drawn paler, with a dashed edge.

- **All**, the first tab when there are several timetables, has them all for one day, one row per timetable. What several of its rows have
  alike shows once, with their names. Click a timetable's name or an entry to open that day of the timetable, row by row, and change it there.
- **Day** has every row across the hours; **Week**, one row across the days. A red line marks the time now, and above it the
  console says what is on now and what comes next.
- Click an entry of a series to change or delete **Only this day** or the **Whole series**. **Duplicate** starts another like it.
- One made for **All** changes or is deleted in every row that has it. Choose **Only in …** to do it in that row alone: from then on it no
  longer changes with the others.
- **…** → **Edit timetable** renames it, and adds, orders or removes its rows.
- **Rooms of the map**: a row can be a room of the buildings' map. Tick them in **Add rooms of the map**, or choose one in **Room on
  the map**, under each row. The row takes the room's name, and the map shows whether the room is taken ([section 8.3](#83-map-of-the-buildings)).

---

### 8.7 Students and user supervision

With **user supervision** on, a Windows PC asks who is there at every sign-in, and keeps from when to when each student used it.

**The list** (**Students** > **List**). Each person has a number, a first name and, if you like, a surname and a class.

- **Add student** gives the first free number, from 1001 on. You can type another.
- **Upload Excel** reads the first sheet of an `.xlsx` (not `.xls` or `.csv`: open those in Excel and save them as `.xlsx`). It finds the
  columns by their titles (*Nombre*, *Apellidos*, *Curso*…); check them, and the first rows, before adding. *Surname, Name* in
  one column is split. Each student gets the next free number in the order of the list. Upload the same list again and only the
  new ones are added; someone whose class changed counts as new.
- **Export** saves the list with its numbers, to hand them out.
- **Teachers**: add one entry, for example *Teachers* with number 9000, and give it to all of them. They type that name and that number.

**Turning it on.** Select the PCs > **Classroom** > **Supervision on**. Whoever is signed in already is asked then. It needs
agent 0.1.95, and somebody in the list.

**At the PC.** A full-screen window asks for the name and the number. Both must be the same person's. The first name is enough;
accents and capitals do not count. It does not say which of the two is wrong, and after each wrong try it waits a little.

- It asks at every Windows sign-in, also after a restart. It does not ask when the PC wakes up or is unlocked (Win+L).
- Two students in a row without signing out count as one: ask them to sign out.
- Windows administrators are not asked.
- It works with the server off: each PC keeps its own copy of the list, without names (only a hash of each word).
- **Classroom** > **Unlock** lets someone in without a number, for that sign-in only. Nothing is recorded.
- Linux PCs, and sessions by Remote Desktop, are not covered.

**The record** (**Students** > **Usage record**): student, PC, day, from, to and time. A use starts when the student is accepted and ends at the sign-out,
restart or shutdown. After a power cut it ends at the last minute the PC was on. A PC that was offline sends its uses when it connects again.
Filter by dates and by student, number, class or PC, and **Export** to a file for Excel.

In **PCs**, each supervised PC shows who is using it, or **Not identified**.

The number says who someone is, but it is not a password: a student can type another's. The record is personal data, usually of
minors: tell the school before turning it on. It is kept 90 days unless you change it in **Usage record** (30 days to 3 years). Deleting a student leaves their past uses,
with the name, until they expire.

## 9. Protection and restore

Protection makes a PC return to a saved state, the **baseline**, so whatever students change is undone.

### 9.1 How it works on each Windows edition

| Edition | What is restored | How |
|---|---|---|
| **Education / Enterprise** (Unified Write Filter on) | The whole system disk | Every change is written to a temporary layer that is thrown away at each restart |
| **Pro / Home** | Every standard user's profile and `C:\Users\Public` (desktop, documents, downloads, wallpaper, browser data, caches) | The folders are mirrored back from the copy saved with the baseline |
| Other | Nothing | **Restore not available** |

On Pro and Home, programs installed for the whole PC and Windows settings are not restored. After a power cut, the
restore is done at the next start (signing out whoever got in first).

With protection on, the agent also:

- turns off Windows Fast Startup (a shutdown must really restart the agent);
- gives services 3 minutes to stop when Windows shuts down;
- sets Windows Update to notify only, so Windows never restarts by itself.

### 9.2 Turning protection on and off

From the selection bar, **Protection**:

- **Turn protection on**: the PCs restart. After that, every change is discarded when they restore.
- **Turn protection off** (*maintenance*): the PCs restart and changes are kept, so you can install programs or change
  settings. When you are done, save a new baseline to protect them again.
- **New baseline**: what is on the PC now becomes the state it returns to. The PCs restart and save the user folders
  as they are. On Pro and Home protection can stay on while you do it. On Education and Enterprise, turn protection
  off first, make the changes, then save the baseline.
- **Restore**: the PCs restart and return to their baseline now. Anything not saved is lost.

The **Protection** column and the PC's details show **On**, **Off (maintenance)** or **Not available**.
**Last restore** shows when the last restore ran, whether it worked and how long it took (**Failed** with the reason
otherwise). **Last baseline** shows its date; the filter **Old baseline (30+ days)** finds stale ones.

### 9.3 When PCs restore

In the selection bar, **Settings** > **When they restore**:

| Option | Meaning |
|---|---|
| **On shutdown or restart** | Every shutdown and restart restores |
| **On sign-out, shutdown or restart** | Also when the user signs out (on Pro and Home without restarting; with the write filter the PC restarts) |
| **After idle time** | After the given **Minutes idle** |
| **Every hour** | At the given **Minute past each hour** |
| **Every day** | At the given **Time** |
| **First start of the day** | The first time the PC starts each day |
| **Every week** | On the given **Day** and **Time** |
| **Manually only** | Only when you press **Restore** |

With protection on, a shutdown or restart always restores; the other options add restores. After a power cut or a forced
shutdown the PC restores when it is turned on: **Last restore** then says *at start*, and the Log has the unexpected
shutdown. Times use the school's time
zone. A clock icon next to a PC means its settings are **Waiting to apply** (it is offline and gets them when it
connects).

---

## 10. Working with selected PCs

Select PCs, then use the selection bar along the bottom. Each button opens its menu, lit in the button's colour. On
narrow screens, groups that do not fit go into **More**. You see only the actions your permissions allow. The number of
PCs selected and their names show at the right of the buttons.

| Group | Actions |
|---|---|
| **Power** | **Restart**, **Shut down**, **Power on**, **Sign out**, **Sign in…**, **Boot from the network** (with [network boot](#1710-network-boot) on) |
| **Classroom** | **Message**, **Lock** / **Unlock**, **Show my screen**, **Cut internet…** / **Give internet back**, **Open web page**, **Poll**, **Past polls**, **Monitor the class** |
| **Remote** | **Remote control**, **Running programs…**, **Terminal (administrator)…**, **Services**, **Errors and warnings**, **Why is it not working?**, **Disk space…**, **History**, **Install DeskGuardian**, **New DeskGuardian ID** |
| **Files** | **Send files**, **Collect files**, **Settings** (file folders) |
| **Maintenance** | Scripts: **Scripts and library…**; Clean-up and antivirus: **Free disk space**, **Defender: quick scan**, **Defender: update signatures**; **Printers**; Programs: **Programs**, **Install software**, **Install Windows updates**, **Update agent** |
| **Protection** | **Restore**, **New baseline**, **Turn protection on**, **Turn protection off**, **Apply image…** (with BootGuardian, [section 25.4](#254-system-images)), and **Settings** (restore schedule, restrictions, taskbar icon, timetable blocks) |
| **Group** | Add to a group, or remove from the current one |
| **PC type** | Teacher, Administration, Classroom, Office or none |
| **More** | CSV reports ([section 20](#20-exporting-data)); This PC: **Rename**, **IP address** |

**Clear selection** empties the selection.

Dangerous actions ask for confirmation and say how many PCs are affected, how many are offline and what happens to
them, and which PCs will refuse (for example a PC with the write filter on when you rename it).

---

## 11. Results and pending actions

### 11.1 The Results panel

Each command opens the **Results** panel. It shows, per PC: **Queued**, **Sent**, **Running**, **Succeeded**,
**Failed**, **Expired**, **Skipped** or **Canceled**, and **{done} of {total} finished**.

- Filter by **All**, **Failed** or **Waiting**.
- **To check** appears after collecting files when something is not right with a PC's work
  ([section 15.2](#152-collect-files)).
- After installing with **Save as the new baseline after installing** on a PC whose whole disk is restored, the result says
  after the next restore whether the program is **Still there after restoring** or **Gone at the restore**.
- **Retry on the {n} PCs that failed** sends the same command again, only to the PCs where it failed or that never got
  it. It is not offered for scripts, nor for changes of name, IP address or disk.
- A script's results show their first line. **Show output** shows everything a script or command printed.
- A restart is **Succeeded** only once Windows has started again, and **Failed** if Windows refuses it (needs agent 0.1.89).
- **Export** saves the results; **Download zip** downloads collected files.
- The panel keeps every command sent from the PCs page: the newest is open, older ones are folded and still update.
  **Remove {name} from the list** removes one. The list is lost when you reload or close the page.

### 11.2 Commands to PCs that are off

A command sent to an offline PC waits on the server and runs when the PC connects, unless it expires first. Each
dialog says how long it waits: for example, software installs wait 7 days, scripts 1 hour, Windows updates 24 hours,
the internet cut 2 hours. Some actions (opening a web page, Show my screen) only reach PCs that are on.

Right-click a PC > **Pending actions** lists what waits for it, who sent it and when it expires. **Cancel** removes
one: the PC will not get it.

---

## 12. Power

- **Restart** and **Shut down**: optional **Countdown** (0 to 60 seconds or minutes) and **Reason**, which students see
  in the countdown. With 0, it happens without warning. Anyone using the PC loses unsaved work.
- **Power on**: sends a Wake-on-LAN signal to the selected PCs that are off. Each PC must have been on once with the
  agent (so its MAC is known), and Wake-on-LAN must be enabled in its BIOS and network card.
- **Sign out**: signs out whoever is using the PC, without asking. PCs that restore on sign-out restore then.
- **Sign in…**: signs out whoever is signed in and signs in the given **User** (and **Domain**, empty for a local
  account) without restarting. Then the PC's previous automatic sign-in comes back. The password is not stored on
  the server.

---

## 13. Classroom tools

### 13.1 Message

Shows a text of up to 500 characters on the screen of the selected PCs.

### 13.2 Lock and Unlock

**Lock** covers the screen of the selected PCs: nobody can use them until you **Unlock** them. The list shows
**Screen locked**.

### 13.3 Show my screen

Shares your screen (or a window or tab) with the selected PCs, full screen. PCs that are off join when they start.
A slim strip at the top of the console shows how many PCs are watching, **Switch** (to share something else) and
**Stop showing**. Press **Hide** in the browser's own sharing bar so it does not cover your screen. The PCs' screens do
not go to sleep while they show it.

It needs the console over https (or on the server itself, with `localhost`).

### 13.4 Cut internet and Give internet back

**Cut internet…** leaves only the console and the websites you list open, in Chrome, Edge and Firefox.

- **Allowed websites**: one per line, for example `classroom.google.com/*`. Each one includes its subdomains.
  **Add:** offers ready-made lists such as Google Classroom.
- **Until**: a time of today, or **20 minutes** / **55 minutes** from now. The PC gives internet back by itself then, even
  if it has lost the server. It uses the PC's own clock. PCs with an agent older than 0.1.85 ignore the time, and the
  dialog says how many there are.
- Without a time it lasts until the PC restarts or shuts down, or until you press **Give internet back**.
- PCs that are off get the cut if they start within 2 hours and before the end time.
- Students see a page that says internet is blocked for the lesson, and which sites they can open.
- Other programs with their own connection can still go out.

**Give internet back** opens every website again, except the timetable blocks.

### 13.5 Open web page

Opens an http or https address in each PC's default browser, in the student's session. Only PCs that are on.

### 13.6 Polls

**Classroom > Poll** asks the selected PCs a question with several options. Each PC shows a window to vote.

- **Anonymous** (default): nobody knows who voted what. Totals show when the vote closes, and only with 3 votes or
  more. Needs at least 3 PCs.
- **Not anonymous**: you see each PC's vote and its Windows account. Students are told before voting.

While it runs, a bar shows **{voted} of {pcs} voted**. **Close the vote** ends it; **Show to the students** shows the
result on the PCs; **Finish** deletes who voted what (the question and totals stay). Who voted what is also deleted
24 hours after closing. Totals are kept 90 days. **Past polls** lists them.

A poll counts PCs, not people. PCs with an old agent show as **Not received**.

### 13.7 Class monitoring

**Classroom > Monitor the class** records, every 5 minutes, which programs and websites each selected PC uses. A
notice at the top shows **Monitoring the class since {time}**; **View or stop** opens it; **Stop and see the summary**
asks the PCs for the last part and keeps the summary.

- **Last 30 minutes** asks the PCs what they remember of the last half hour, even without monitoring. Nothing is
  kept.
- **Earlier monitorings** lists past summaries (kept 30 days), by class and **By PC**. **Delete** removes one.
- An admin limited to some groups sees the monitorings that include their PCs, with those PCs only. Stopping or deleting one is for
  whoever started it or can see all its PCs.

### 13.8 Is the classroom ready?

On the PCs page, open a group and press **Is it ready?**. It counts the group's PCs, each one once, and names those that
are not ready with the reason:

- **With a problem**: an open fault ([section 17.11](#1711-faults-repairs-night-maintenance-failures-and-start-up)), a failing disk, or a
  program of the group's list missing or old ([section 16.3](#163-programs-of-each-group));
- **Off** (or not connected), **Busy** (restarting, restoring or updating) and **No data** (its programs are not known yet).

It only knows what the console knows: a fault nobody reported does not show.

---

## 14. Remote control, screens and the administrator terminal

### 14.1 View screen

Right-click a PC > **View screen** (or double-click its thumbnail in the classroom view) shows its screen large,
refreshed several times a second. It is view only and the student is not told.

### 14.2 Remote control

**Remote > Remote control** (one online PC) opens the PC's desktop in the browser. The connection goes through the
server; the PC opens no ports.

- **View only** / **Control**: watch without touching, or take the mouse and keyboard.
- **Ctrl+Alt+Supr** sends Ctrl+Alt+Del.
- **Quality: sharp** / **Quality: fast**: fast sends smaller pictures for Wi-Fi or a far server. Remembered on this
  device.
- **Full screen** and **Disconnect**.

A dropped connection reconnects by itself up to 3 times. A session lasts 4 hours at most, and ends within half a minute if the admin
signs out, is disabled or has their access changed; the terminal too. The Log records who controlled which PC and for how long.

If **DeskGuardian** is installed on the PCs and on the server, **Control with DeskGuardian** is offered too
([section 26.6](#266-deskguardian)).

### 14.3 The classroom view

**Classroom** (next to **List**) shows a small picture of every PC's screen, about every 10 seconds, with who is signed
in. A click selects a PC; a double-click shows its screen large; **…** opens its menu. **Refresh all** asks for new
pictures. It needs the remote control right. Pictures are kept only in the server's memory. Opening the view is
logged once per admin every half hour.

### 14.4 Terminal (administrator)

**Remote > Terminal (administrator)…** (one online PC) opens PowerShell on the PC, full screen in the console. It
runs as **SYSTEM**: whatever you type runs with full rights on the PC.

- It uses the same tunnel as remote control: the PC opens no ports.
- The window adapts to the console's size; colours and keys work as in a normal terminal.
- **Close terminal** ends PowerShell and everything started from it. Typing `exit` closes it too.
- It needs the **Run commands** permission.
- The Log records who opened it, on which PC and for how long. It never records what was typed.

On PCs with the write filter on, changes last until the next restore.

Needs agent 0.1.72 or later.

### 14.5 Running programs, services and errors

All three need one online PC:

- **Running programs…**: applications and background programs with their memory use. **End** closes one at once,
  without asking the student (unsaved work is lost). **Show Windows processes too** lists system processes, which
  cannot be ended. Refreshes by itself.
- **Services**: every Windows service with its state and startup type. **Start**, **Stop** and **Restart** run a signed
  script recorded in Activity.
- **Errors and warnings**: Windows' System and Application logs from the last 48 hours, newest first. Filter by level
  or search by source, text or code.

### 14.6 Disk space

**Remote → Disk space…** on one online PC (needs the *Run commands* right) shows what fills its fixed drives:

1. Each drive shows used and free space; **Protected** if restore at restart is on. Pick one and press **Analyse**.
   The agent reads the whole drive in the background, at low priority; a large disk takes one to three minutes.
2. Browse folder by folder with the path at the top. Folders come first, largest first, with their total size (what
   is inside them, all levels) and how many files; then that folder's files one by one with size and date. A folder
   shows at most 1,000 folders and 2,000 files, the largest. Links (such as *C:\Users\All Users*) are not opened.
3. **Analyse again** reads the drive anew. The analysis lives in the agent's memory for an hour: after that, or after a
   restart of the PC or the agent, analyse again.

**Deleting.** Tick files or folders and press **Delete**. Deleting is permanent: nothing goes to the Recycle Bin.

- A **lock** marks what Windows or NetGuardian needs to work (Windows, boot files, page and hibernation files, the
  drive root, NetGuardian's own folders, and folders that contain them). It cannot be selected, and the agent refuses
  it even if asked, also when it is reached through a link.
- **System** marks programs, *ProgramData*, profiles and their *AppData*, *Default* and *Public*, cloud-synced
  folders (OneDrive) and files Windows marks as system. They can be deleted after typing **BORRAR**; synced files are
  deleted from the cloud too.
- On a protected PC the confirmation warns that what is deleted comes back at restart. To free space for good, delete
  in maintenance (protection off).
- The result lists anything that could not be deleted (in use, no permission, already gone). Each delete is recorded
  in Activity with the paths and bytes freed; looking at a disk is recorded in the Log.

**Partitions.** The **Partitions** tab shows the disk Windows runs from: a bar with every partition, then each one with
its size, space used, number of files and the programs installed on it. Use it to make C: bigger in one of two ways:

- **Free space after C:.** If there is unallocated space right after C:, type how many GB C: gains (at least 1) and
  press **Grow C:**. Nothing is deleted.
- **Delete the partitions after C:.** Tick a partition after C: (for example *D: Data*); every partition between C:
  and it is ticked too, because C: can only grow into the space right after it. Type how many GB C: gains. Tick
  **Make a partition with the rest** to create a new one (at least 1 GB) with the letter and name you choose; the
  letter of the deleted one is offered first. The confirmation lists what is deleted, with its files and programs:
  type the PC's name to go on. **Deleting cannot be undone**: everything on those partitions is lost, and programs
  installed there stop working.

The Windows recovery partition can be deleted too: the agent first moves Windows recovery into C: and turns it on
again at the end, so it keeps working (C: needs about 1.5 GB free for it). Growing takes a few minutes; do not turn
the PC off. The result lists each step with ✓ or ✗; a failed step stops the rest.

On an MBR disk Windows can leave a few MB at the end of the disk that C: cannot use. When you ask for all the space,
C: grows up to the most Windows allows. If you ask for clearly more than that, the step fails and says how many MB C:
can have. This needs agent 0.1.82 or later.

What cannot be changed, and why, is shown on the partition or at the top:

- the whole disk: a dynamic disk, BitLocker on, restore at restart on (do it in maintenance), a freezer such as Deep
  Freeze, RollBack Rx or Reboot Restore Rx (NetGuardian refuses while the last two are installed, even if
  their protection is off), or someone signed in;
- a partition: it comes before C:, Windows needs it (boot, reserved), it is the maker's recovery, it is an extended or
  logical partition, or it holds the page file, a service's program, user profiles or folders, a shared folder,
  shadow copies or NetGuardian's folders, or it is mounted in a folder (what it holds cannot be seen).

Before acting the agent reads the disk again: if anything changed since you looked, it refuses and nothing is touched.
Growing C: needs the *Run commands* right and is recorded in Activity. A PC with an older agent shows *update its
agent*.

### 14.7 Why is it not working?

**Remote → Why is it not working?**, or right-click one online PC (needs the *Run commands* right). Pick **Internet**,
**Printing**, **Sound** or **It is slow**: the PC is looked at without changing anything and the console says the cause in
plain words and what to do. If internet is cut or a site blocked from NetGuardian itself, it says so first.

Where there is a safe fix there is a button: clear the name cache, set the clock, start printing or sound, resume a
printer, delete stuck print jobs, free up space. What deletes something asks first. Afterwards the PC is looked at again.

- On a protected PC, what is fixed is lost at the next restore: to keep it, do it in maintenance and save the baseline.
- It cannot see the volume or mute of the student's session, nor the printers each user connects from a print server.

### 14.8 Printers

**Maintenance → Printers** for one PC or several (needs the *Run commands* right) lists the printers with their address,
driver, what is wrong and the jobs waiting, and which of the selected PCs lack each one.

- **Add printer**: name, IP address and a driver that is already on the PCs; the button beside a printer adds it where it is missing. On protected PCs
  it is lost at the next restore unless you do it in maintenance and save the baseline.
- With one PC you can also print a test page and delete the waiting jobs. Only the jobs shown are deleted, not one
  sent meanwhile.

---

## 15. Files

### 15.1 Send files

**Files > Send files**: **Upload file**, choose it and **Send**. It is put in a folder on each PC (by default `Clase` on
the shared desktop, writable by students). **Open it as soon as it arrives** opens it on the student's screen with
their usual program; programs and scripts are never opened this way. On protected PCs the folder goes at the next
restore, like everything else.

### 15.2 Collect files

**Files > Collect files** zips the folder where the students leave their work (the same one, or another you choose) on each PC
and uploads it: one zip per PC in **Results** (**Download zip**).
If a folder for collected files is set, on the server or on the network, it also unpacks them there: one folder per collection (date and time) and
one folder per PC inside. Zips are kept 30 days. Collect before shutting down or restoring the PCs.

**Expected file types (optional)**, for example `docx, pdf`, tells you when a PC has none. Everything is collected anyway.

Results mark the PCs to check:

- **Empty**: nothing in the folder;
- **Incomplete**: a file was open and was not collected;
- **Unchanged**: there is only what you handed out, exactly as it was;
- **Other type**: no file of the expected types;
- **Unreadable**: the zip cannot be opened to review it.

Ask the students to save and close, and collect again. Before **Restore**, **Restart** or **Shut down**, the confirmation
names the protected PCs whose work of the last day was not collected, or not well. NetGuardian looks only at names, sizes and whether
a file is the one handed out: it cannot tell whether the work is right.

### 15.3 File folders

**Settings > File folders**, or **Files > Settings** with PCs selected. The owner changes them; the others see them.
A change counts as soon as it is saved, without restarting the server. They are the same on every PC; those with Linux
have their own two folders.

- **Send to (folder on the PCs)**, for example `C:\Handouts`. It is created when sending if it is not there. For the
  desktop of every user: `C:\Users\Public\Desktop\Clase`.
- **Collect from (folder on the PCs)**, for example `D:\Work`. It must exist on the PCs. Empty: the same one files are sent to.
- **Save collected files in (server or network)**: a folder of the server (`D:\Collected`) or a network one
  (`\\server\folder`), with the user and password of an account that can write in it. Network drive letters (`Z:`) and
  personal folders, such as your Desktop, do not work: the server's service cannot see them. Empty: only the zips.

On saving, the server tries to write in that last folder; if it cannot, it says why and saves nothing. The password is
kept in the server's `config.inf`, readable only by its administrators, and is never shown in the console.

---

## 16. Software

### 16.1 Install software

**Maintenance > Install software**:

1. **Upload MSI or EXE** (up to 2 GB). Uploaded installers are kept on the server for every lab.
2. For an **EXE**, give its **Silent install arguments** (**Common arguments** offers typical ones: NSIS `/S`, Inno
   Setup `/VERYSILENT`…). Each vendor has its own: try on one PC first.
   For an **MSI**, it installs silently by itself; add vendor properties if needed (for example `ALLUSERS=1`).
3. **Save as the new baseline after installing**: on, the program stays when the PC restores; off, it is a temporary
   install that disappears at the next restore.
4. **Install on {n} PCs**.

On Pro and Home with protection on, it installs at once, without restarts (the shortcuts it puts in Public are saved
into the baseline). Under the write filter the PC restarts into maintenance, installs and turns protection back on.
PCs that are off install when they start, within 7 days. The results show each step (downloading, installing,
restarting).

### 16.2 Programs (inventory and uninstall)

**Maintenance > Programs** lists the programs installed on the selected PCs (the machine-wide "Apps & features" list),
grouped, with how many PCs have each. **Uninstall** removes one silently: MSIs with `msiexec /x`, others with their own
quiet command or the **Silent arguments** you give. PCs with the write filter must be in maintenance first, or the
program comes back at the next restore.

### 16.3 Programs of each group

The **Programs** page (left menu) shows, for a group and its subgroups, which PCs have the programs they must have:
**Right**, **Missing**, **Old** (with its version) or **No data** (the PC has not sent its list yet). **Only those with
something pending** hides the rest. There is one row per PC with only what is not right; **Program** shows how one program is on
every PC. Only programs installed for the whole computer are seen: not those installed for one
user, nor Microsoft Store apps.

**Edit list** (also **Programs to check** in the group's menu) needs the *Install software* right:

- **Add programs** offers what the group's PCs have; **Start from a PC** narrows it to one. **Write it by hand** is for a
  program no PC has yet.
- Each entry has the text that recognises it, the publisher and an optional **Minimum version**. It can carry an
  **Installer** with its silent arguments; without one it is only checked.
- Subgroups inherit the list. **Do not check here** leaves an inherited program out of one group.

**Bring up to date**, on a PC's row, installs what that PC lacks or has old, one program at a time, and then checks the
PC's own list. Tick several PCs to do them together, or use **Bring all up to date** for the whole group. A program
without an installer shows **No installer** and is not installed: add it in **Edit list**. Try it first on one PC.

- **Start only when nobody is using them** is on by default. It is checked when each program starts: whoever signs in
  later may lose open work when the PC restarts (on agents older than 0.1.85). Turn it off for classrooms that sign in by
  themselves.
- PCs with whole-disk protection restart two or three times per program. PCs that are off get it when they start, for 7
  days.
- If a PC does not get its protection back it shows **Unprotected**, and the rest of its queue stops.

---

## 17. Maintenance

### 17.1 Scripts and library

**Maintenance > Scripts and library…** runs PowerShell as SYSTEM on the selected PCs, with a **Time limit**. Output and
errors show in Results. PCs with Linux run `bash` as root instead: choose the system before the script. PCs that are offline run it if they connect within the hour. On PCs with the write filter,
changes last until the next restore.

- **Library**: ready-made scripts grouped by **Network**, **Printing**, **Windows Update**, **System and maintenance**,
  **Users** and **Antivirus (Defender)** (the full list is in the [appendix](#303-script-library)).
- **My own script**: type or paste your own.
- **Save to the library** keeps a script for the school (**Saved at this school**); **Save changes…** and **Delete**
  manage them.

Every script run is recorded in the activity log.

### 17.2 Free disk space

Deletes temporary files, Windows Update downloads, Windows' browser caches and every user's recycle bin. Results show
how many MB each PC freed. With protection on, do it in maintenance or it all comes back on restart.

### 17.3 Defender

- **Defender: quick scan**: a few minutes; the PC stays usable. The result shows in Results.
- **Defender: update signatures**: downloads the latest signatures. Needs internet.

### 17.4 Install Windows updates

Searches, downloads and installs security and quality updates on the selected PCs. Drivers, feature upgrades and
preview updates are left out. It can take hours and restart the PC several times.

- Each PC shows where it is: **Searching for updates**, **Downloading %**, **Installing %**, **Waiting until nobody is
  using it**, **Updated** or **Update failed**.
- It never restarts while someone is using the PC: it waits until the PC is free.
- With protection on, the PC restarts into maintenance, installs (up to 3 rounds if Windows asks for more restarts)
  and turns protection back on with the updates in the new baseline.
- It does not turn protection on while Windows waits for a restart. If Windows still wants one after 3 rounds, it
  leaves protection off and says so.
- If the PC goes off mid-way, it does not try forever: the third time it turns protection back on and marks the
  command as failed.
- Installing a program waits for a Windows update run, and the other way round.

**Restart pending** marks a PC that needs a restart to finish its updates (**Restart pending · protected: will not
apply** when protection would throw the update away). The figure **waiting for a restart** and the filter **Only those
waiting for a restart** find them.

### 17.5 Update agent

**Maintenance > Update agent** installs the server's agent version on the selected PCs now. See also
[section 23.3](#233-agent-updates).

### 17.6 Install DeskGuardian

**Remote > Install DeskGuardian** installs DeskGuardian as a service from the server's package, with each PC's own password, which NetGuardian keeps
encrypted. Try it on one PC first. With the write filter on, switch to maintenance first.

### 17.7 History

**Remote > History** (or the PC's menu) shows, for a **Period** of days:

- **On and off**: each start and shutdown, how long it was on, and sudden shutdowns;
- **Wrong passwords**: each wrong password and the alerts for several in a row;
- **Hardware health**: disks and battery;
- **Agent warnings and errors**.

### 17.8 IP address

**More > IP address** sets **Static IP** (address, **Subnet mask**, **Gateway**, **Preferred DNS**, **Alternate
DNS**) or **Automatic (DHCP)**. With several PCs, give the **First IP address**: they get consecutive addresses in the
order of their names. **They will be** previews each one and warns about addresses other PCs use.

Safety net: if a PC cannot reach the server with the new address within 90 seconds, it goes back to its previous
settings by itself. With the write filter on, turn protection off first.

### 17.9 Rename

**More > Rename** changes the Windows name. For one PC give the **New name**; for several give a **Pattern** such
as `LAB1-PC{n}`, with **Start at** and **Digits**. PCs are numbered by their current name. Up to 15 characters:
unaccented letters, digits and hyphens. **Restart now to apply it** restarts them after 10 seconds; otherwise each
takes its name at its next restart. With protection on, turn it off first.

### 17.10 Network boot

**Network boot** starts a PC from the network into **NetGuardian Rescate**, a small Windows (WinPE) that only talks
to your server. Use it when a PC does not start Windows, or to look at a PC's disks and boot files without starting
its Windows. Rescate identifies the PC, makes a diagnosis and waits. It changes nothing on the disk until you run a
repair from the console.

**What it needs**

- The PCs and the server on the **same network** (no DHCP relay between them).
- **UEFI** PCs with **network boot (PXE, IPv4)** turned on in the firmware. Secure Boot can stay on.
- **HTTPS** on the server (PCs trust only its certificate).
- On the server PC, Microsoft's free **Windows ADK** and **Windows PE add-on for the ADK**, to prepare the image.
- No other network boot server answering the same PCs (BootGuardian, WDS). If there is one, the console warns you.
- BitLocker-encrypted volumes are reported as locked and are not read or repaired.
- Admins need the **Network boot** right.

**Turn it on and prepare it** (owner)

1. Left menu **Network boot** > **Settings**.
2. Tick **Turn on network boot**. When off, the server opens no boot port at all.
3. **Image folder** (optional): where the image is made and served from, a folder on a local disk of the server
   that is new, empty or holds an earlier image. Empty: the server's data folder.
4. Press **Prepare network boot**. It builds the image on the server PC itself, as an administrator, through the
   Windows task *NetGuardian\ArranqueRed* that the installer creates; it takes several minutes and the steps
   show as it goes. It is prepared again by itself after NetGuardian updates or its certificate changes. If it says
   the kit is missing, install "Windows ADK" and "Windows PE add-on for the ADK" on the server PC and press it again.
5. **Secure Boot loader**: **Microsoft 2011** suits almost every PC. **Microsoft 2023** is for PCs that already
   trust only the new Microsoft certificates.
6. **Server address for the PCs** (only shown when the server PC has several network adapters, such as
   Hyper-V or a VPN): pick the address on the PCs' network. Changing it prepares the image again.

**Boot a PC from the network**

- **From the console** (a PC with the agent): select it, then **Power > Boot from the network**. The PC restarts and
  boots from the network once; the next start is its disk again. With one PC selected, **Once booted** can schedule
  a repair (see below).
- **By hand** (a PC that does not start): press the firmware's boot menu key (often **F12**) and choose the IPv4
  network entry.

**Network boot > PCs** lists the PCs in Rescate. A PC NetGuardian knows shows its name; the PC also shows the
**Network-booted** badge in the PC list. An unknown PC shows **Unidentified · code 4K7Q**: the same code is on its
screen. Open it and use **Link to a PC** to say which PC it is; next time it is recognised by itself. On a phone the
list and the PC open one after the other; **Back** returns to the list.

**The diagnosis** opens with the warnings (the serious ones first), then disks (health, temperature, wear, MBR or
GPT), volumes and free space, the boot chain (EFI partition, boot configuration, winload), the installed Windows
(version, installed and half-installed updates, blue screen dumps) and the latest critical events. **Diagnose again**
asks the PC for a new one. **Restart** restarts the PC from its disk; **Shut down** turns it off. On the PC itself, the **D** key does the
same.

**Repairs**

- **Recommended**: what to do about each warning, with a **Run** button. When no repair can help (a failing disk,
  a BitLocker-locked volume, no Windows), it says what to do instead.
- **Repairs**: every repair on its own, to run whichever you choose:

  | Group | Repair | What it does |
  |---|---|---|
  | Boot | Rebuild boot | Recreates Windows' boot files on the EFI partition (bcdboot). |
  | Boot | Convert the disk to GPT | For a Windows installed in BIOS mode (MBR disk) on a PC that boots UEFI, such as an image cloned from an older PC. Converts the disk without erasing data and creates the EFI partition (mbr2gpt). It checks first that it can; Windows 10 1703 or later. |
  | Boot | Create the EFI partition | For a GPT disk with no EFI partition. Shrinks the Windows volume by 300 MB, creates the EFI partition there and puts the boot files on it. Needs 1 GB free. |
  | Disk | Check the volume | Finds and fixes file system errors on the volume you pick (chkdsk /f). |
  | Disk | Scan for bad sectors | Reads the whole volume and recovers what it can (chkdsk /r). It can take hours and strains a failing disk: copy the data first. |
  | Windows | Repair Windows files | Checks and restores damaged system files (sfc, offline). |
  | Windows | Undo half-installed updates | Cancels updates that did not finish installing (DISM). |
  | Windows | Remove an update | Uninstalls the installed update you pick. |
  | Windows | Free Windows space | Cleans up superseded Windows components. |

- Repairs that cannot be undone are marked so, and ask you to type the **code on the PC's screen**.
- One repair runs at a time on each PC. Its output shows live; when it ends, the PC diagnoses itself again and the
  result (No errors, Repaired, Failed or Not applicable) stays in the history below. Every repair is in the **Log**.
- While a repair runs, the PC cannot go back to its disk. Each repair has a time limit shown before you run it.
- Repairs change the PC's disk: copy anything important first.

**Scheduled repair**: in **Power > Boot from the network**, with one PC selected, choose the repair in **Once
booted**. If it cannot be undone, tick that you understand. The PC restarts, and Rescate runs the repair by itself
after its first diagnosis. **Network boot > PCs > Scheduled** lists the waiting ones; cancel one there. A scheduled
repair expires after 24 hours.

**Recent attempts** shows each PC that asked to boot from the network and how far it got.

**When it does not work**

- *Cannot listen: another program uses the network boot ports*: Windows' Internet Connection Sharing
  (SharedAccess), a DHCP Server or WDS on the server PC uses ports 67/69. Stop that service, then turn network boot
  off and on.
- *Off: BootGuardian runs its own network boot*: two network boot servers on one network race for the same PCs, so
  NetGuardian stays off while BootGuardian has its own. Start BootGuardian in integrated mode, then save these settings
  again.
- *The firmware rejected the loader*: that PC does not accept the Secure Boot loader. Press **Use the other loader**
  next to it and boot it again.
- *no_network_entry* in Results after **Boot from the network**: that PC has no network boot in its firmware. Turn
  it on in the BIOS/UEFI setup, or use F12.
- *Another boot server on the network*: PCs may boot into that one instead. Turn one of them off.
- *Not applicable* after a repair: the PC is not in the state that repair is for (for example, Convert the disk to
  GPT on a disk that is already GPT). Its summary says why. Nothing was changed.

### 17.11 Faults, repairs, night maintenance, failures and start-up

The **Maintenance** page (left menu) has six tabs.

**Faults.** Each PC carries a label with a QR code; whoever sees a fault scans it with a phone and describes it, without a
password. The owner turns it on with **Accept faults**. **QR labels** prints them: open the console with the server's name
or IP first, because the labels carry that address and the phone must be able to reach it. The page a label opens shows
only the PC's name and what is already reported. **Close fault** takes a note, which can also go to the PC's
**Interventions**. **New repair** starts one with that PC and what was reported. **Change code** makes an old label stop working.

**Repairs.** A register of what broke and what was done. **New repair**: choose one or several PCs or devices of the inventory
(search by name, room, model or serial number) and say what is wrong. Then, when you know it:

- **State**: pending, being repaired, waiting for material or finished, with its dates;
- **Cause**: hardware, software, network or cabling, knock or misuse, or other;
- **What was done**, as many as needed: material bought, a part changed, a part taken out, the machine withdrawn, reinstalled or set
  up, fixed by a company;
- **Material**, **Cost** and **Details**.

The PC's details and the device's card in the inventory show their own repairs, and can start one there. **Export to Excel** saves the
list you see. A repair stays when its PC or device is deleted, with the name it had. Whoever sees one of its PCs or devices sees it; to
change it you must see all its PCs; each admin deletes their own, the owner deletes any. It does not move or delete
anything: a withdrawn machine is taken out of the inventory by hand.

**At night.** **Add maintenance** gives a group its nights and hours (1 to 14 hours) and what to do: **Turn on the PCs that
are off**, **Update Windows**, **Bring the group's programs up to date** and, **When finished**, shut down none, the ones it
turned on, or all.

- A PC someone is using is left alone. Nothing new starts in the last 30 minutes; an update already installing is not cut.
- It covers subgroups, except those with maintenance of their own.
- It needs the *Scheduled tasks* right and acts with the rights of whoever saved it last.
- **Stop** ends tonight's: what has started finishes. **Last nights** shows what happened on each PC for 14 nights. A PC
  left **Unprotected** needs you to turn its protection on.
- Updating and shutting down need agent 0.1.85. Try it on one or two PCs before a whole classroom.

**Fail the most.** The last 30 days per PC: blue screens, sudden shutdowns, disk or battery, hot days, failed restores and
faults. Power cuts (three or more PCs off at once) and failed commands are not counted.

**Start-up.** How long Windows takes to show its first screen, slowest first; over 60 seconds is **Slow**. The board's own
start is not counted. Needs agent 0.1.85.

**Renewal.** Which PCs to change first, with the reasons in sight: a failing or worn disk, only a mechanical disk, little
memory, Windows 10 out of support, repeated failures in 90 days, a slow start and age. **Change first**, **Watch** or
**Fine**; **A part may be enough** when only the disk or the memory is to blame. **Purchase date** (needs the *Other PC settings*
right) can be set at once on the PCs of the same model that have none. Without it the age is estimated from the BIOS date and does not
count. **Export to Excel** saves the list. It knows neither prices nor what each classroom is for.

---

## 18. PC settings, restrictions and timetable blocks

**Settings** in the selection bar opens **Settings for {n} PCs**. If the PCs have different values, it shows **Mixed
values**: whatever you change applies to all of them. **Save and apply** sends it; offline PCs apply it when they
reconnect.

### 18.1 When they restore

See [section 9.3](#93-when-pcs-restore).

### 18.2 Restrictions

- **Block USB storage**
- **Block sound**
- **Block CD and DVD**
- **Show the icon in the taskbar**: the agent's icon on the PCs.

### 18.3 Websites and internet

Blocking internet, the blocks by timetable and the school's websites are in **Web filter > On the PCs** ([section 25.6](#256-websites-on-the-pcs)).
**Open with these PCs** in the settings takes you there with the same PCs chosen.

---

## 19. Monitoring: dashboard, details, health and history

### 19.1 Dashboard

**Dashboard** has on one page how the PCs are, what needs you and what happened:

- four figures: **Online** (of all PCs), **In use** (someone signed in, and how many are busy), **Protected** and
  **With problems** (PCs with at least one problem below; being unprotected is not one). Online and Protected open the list with that filter;
- **Needs attention**: one line per kind of problem, the most serious first: repeated wrong passwords (one line per PC, with
  how many times), failing disk, failed restore, low disk, commands that failed in the last 24 hours, failed
  Windows update, health warning, restart pending, settings not applied. Each says how many PCs and what to do. Click it for
  the PCs' names; **View** opens the list with that filter, or the commands that failed;
- **Groups**: how many PCs of each group are online; a click opens the group;
- **History**: the **Log** or the **Commands** sent to the PCs ([section 21](#21-history-commands-and-log)).

### 19.2 PC details

The arrow on a row, or **PC details** in its menu, shows a header with the PC (name, make and model, Windows, IP, who
is signed in and whether it is online), four figures (protection, Windows Update, disk used, health) and these
sections, each line with its own icon:

- **Status**: connection, session, screen, what it is doing now;
- **Computer** also has the highest CPU temperature recorded (**Reset** starts it again from 0); **System** has the
  antivirus state (Defender on, signatures age, last scan, threats in 30 days);
- **Computer**: Windows name, make and model, processor, memory, system disk;
- **System**: Windows edition and version, agent version, enrolled date, programs read;
- **Network**: IP, subnet, MAC, link speed;
- **Protection**: state, restore schedule, last restore, baseline, pending settings;
- **DeskGuardian**: whether it is installed and running, and if passwordless access works;
- **Devices with problems**: the devices whose driver has an error, with what the error means (as Device Manager
  shows it), from the PC's last report;
- **Repairs**: the ones of this PC ([section 17.11](#1711-faults-repairs-night-maintenance-failures-and-start-up));
- **Interventions**: your own notes about the PC, with a date (today by default): a disk replaced, more RAM, a
  reinstalled program. Anyone who can see the PC can add one; each admin deletes their own, the owner deletes any.

### 19.3 Health

Every 6 hours each PC sends Windows' verdict on each disk, SSD wear, temperature and powered-on hours, SMART's
failure prediction and the battery's capacity against its design. The **Health** column shows **Good**, **Check** or
**Failing**; the filter **Disk or battery problems** finds them; each worsening is a Log event. **Health report** in a
PC's menu exports the conditions CSV.

### 19.4 Built-in filters

The group picker's filters: **Online**, **Offline**, **Protected**, **Unprotected**, **Restore not available**, **Low disk
space**, **Old baseline (30+ days)**, **Restore failed**, **Disk or battery problems**, **Windows 11**, **Windows 10**.

---

## 20. Exporting data

**Export** in the selection bar downloads a CSV file for Excel or LibreOffice, one row per item, with the school's date
and time. For time-based reports, choose the **Last days** (1 to 60).

| Report | Contents |
|---|---|
| **Technical details** | Make, model and serial number of every component: computer, motherboard, BIOS, processor, each memory module, disks, graphics card, network, monitors and operating system |
| **Conditions** | Health and wear of each disk, temperature and powered-on hours, SMART warning, battery, free space, protection, last restore, baseline and connection |
| **Sign-ins** | Date, time and user of every sign-in (at the screen or by remote desktop), and attempts with a wrong password |
| **Installed programs** | Date, time, name, version and maker of what was installed |
| **System problems** | Windows errors and critical failures, programs that hung or crashed, and unexpected shutdowns, with the code to look them up |

Open them nicely with **VisorGuardian** ([section 26.3](#263-visorguardian)). Exporting needs the **Export data**
permission.

---

## 21. History: commands and log

Both are in **Dashboard**, under **History**, grouped by day. **Filters** opens what can be filtered and says how many filters
are on. Links kept to the old pages **Activity** and **Log** still work.

- **Commands**: the last 200 commands sent to PCs, each with its icon, who sent it (**Automatic** when
  no one did), to which PC or how many, when, and how it went (done, failed, waiting, expired). The same command sent
  several times in a row shows once with **×N**. Filter by kind (**Power**, **Classroom**, **Protection**,
  **Maintenance**, **Files**, **Remote**), **Only with failures** and, with several admins, by admin. Figures at the
  top: today, running, with failures. Click one to see its results.
- **Log**: everything that happens in the console and on the PCs. Filter by **Source** (**Users**,
  **PCs**, **Server**, **Tasks**), **Only important** (the serious events, marked in red or amber), search, **Load
  more** and **Export CSV**. The same event repeated in a row shows once with **N times**; click it to see each one.
  **See results** opens the results of the command an event is about.

The Log records, among others: sign-ins and failed sign-ins, every command, settings changes, group and admin
changes, PCs enrolled or cloned, PCs turned on and off, sudden shutdowns, blue screens, wrong Windows passwords,
malware found, Defender turned off, hardware changes, high CPU temperature, low disk, failed restores, remote control
and terminal sessions, backups and polls.

---

## 22. Users and permissions

**Users** shows one card per person who can use the console: their name and user name, which PCs they reach, their
permissions and when they last signed in. The cards share out the page's width.

**Add user**:

- **Name**, **User name** (an email or a name without spaces), **Role or note** and an **Initial password** (at least
  12 characters; **Generate** makes one). Give it to them in person.
- **Profile**: **Teacher**, **Technician**, **Read only** or **Custom**, as a starting point for the permissions.
- **Permissions**: tick each right (see the [appendix](#301-permissions)).
- **PCs they can manage**: **All PCs and groups**, or **Only these groups (and their subgroups)**. With no groups chosen,
  they see no PCs.

Each card has its actions in sight: **Edit**, **New password** (signs them out everywhere), **Disable** / **Enable**
and the bin to **Delete** (their actions stay in the Log). Your own card and the owner's have none.

Rules: nobody can grant permissions or groups they do not have; nobody can change their own access; the owner's
access cannot be changed.

---

## 23. Settings

**Settings** (bottom of the left menu) shows one section at a time: the list on the left, grouped as **General**,
**Server**, **PCs** and **Alerts and support**, and the chosen section on the right. The console remembers the last one
you opened. Most sections are for the owner.

### 23.1 Appearance

Shows the school's colours (**Pizarra**, **Tinta**, **Ladrillo**, **Grafito**, **Ciruela**, **Océano**) and the default
**Light or dark**. They are changed with **ConfigGuardian** on the server's PC ([section 26.1](#261-configguardian)).
Each person can switch light/dark for themselves with the button at the top right.

### 23.2 Updates

Shows the server's version. The server looks for a new version every 6 hours and checks it is signed by NetGuardian
before using it.

- With automatic updates (the default) it installs by itself at the hour set in `config.inf` (3:00 by default). The
  service stops for a couple of minutes; data and settings are kept.
- Otherwise it only downloads it: press **Install {version} now**.
- **Check now** looks at once. **See the changes** shows the release notes.
- **Go back to the previous version…** installs an older version kept on the server. The database is backed up first
  and the data is kept. The version you leave will not install itself again (press **Install** to go back to it).

### 23.3 Agent updates

Each PC's agent is updated to the version the server carries.

- **Update agents automatically** (on): a PC with an older agent updates itself when it connects, never while the
  classroom view is open, at most once an hour, and not during a remote session or an install. Under the write filter
  it waits for maintenance.
- Off: agents update only when you ask.
- **Update {n} PCs now** updates every online PC with an older agent at once. Each goes offline for a few seconds.

### 23.4 https certificate

Shows the names and addresses the certificate covers. To reach the console by a DNS name or a public IP, type them
in **Addresses the console is reached by** (comma separated) and press **Make certificate**. The server restarts (about
30 seconds). Then **Download certificate** and install it again on the computers you use the console from.

### 23.5 Backups

Owner only. A backup has everything NetGuardian needs to be itself again, on this computer or another: the database, the
keys, the licences, the https certificate the PCs trust, the settings, the logo and the uploaded and collected files.

- **Download backup**: all of it in one file (`.ngbackup`), encrypted with a password you choose, to keep wherever you like: a
  USB stick, another computer, the cloud. Write the password down: without it nobody can open the backup.
- **Automatic backups**: one every day, the newest 14 are kept. Choose their folder there: another disk or a network folder
  (`\\server\folder`, with its user and password). On the server's own disk they would be lost with it. They are not encrypted:
  use a folder only administrators can enter. **Make one now** makes one at once.
- **Restore file** and **Restore**, beside each automatic backup: see [section 27.4](#274-restoring-a-backup).

Not included: the network boot image (build it again), the logs, and the collected work saved in your own folder.

### 23.6 Licences

Owner only. The AnyGuardian licences of this server: which programs each one covers and how many PCs it counts.

- **Installation id (licence)** and **Server key (licence)**: send both lines to whoever gives you NetGuardian; they
  make your licence from them.
- **Add licence**: paste the licence as you received it (it starts with `AG2.`). It only works on this server.
- Each licence shows how many PCs it uses (for example *12 of 30 PCs*). When a licence is full, a new PC cannot join;
  removing a PC from the console frees its place. A PC that is reinstalled keeps its place.
- A server activated with an earlier activation code keeps NetGuardian and DeskGuardian without a PC limit; you do
  not need to do anything.
- BugGuardian and VisorGuardian are free: they need no licence, with or without NetGuardian.
- **Paired programs**: when DeskGuardian or BootGuardian asks to work with this server, its request appears here with an
  8-character code. Check the program shows the same code, then press **Pair**. A paired program renews its permit
  every day; **Unpair** stops it, but its PCs keep their places (it may still be running without a connection).
  **Free its PCs** releases the places of that program only, for a program that is gone for good (it is logged); an
  unpaired program then disappears from the list.
- If a new licence allows fewer PCs than you have, the PCs already in keep working, but no new PC joins until you are
  under the limit again.
- **DeskGuardian:** when NetGuardian installs DeskGuardian on a PC for the first time, that PC takes a place of a
  licence that includes DeskGuardian (the same place it already uses for NetGuardian, if the licence covers both).
  Without a free place it is not installed and the console names the PCs. Updates and repairs never need a place, and
  PCs that already had DeskGuardian before this version take none. Removing the PC, or uninstalling DeskGuardian from
  it, frees the place. A server activated with an earlier code installs DeskGuardian without limit, as before.
- **BootGuardian:** a PC takes a place of a licence that includes BootGuardian the first time you send it a capture or
  restore from the console (the same place it uses for NetGuardian, if it is enrolled and the licence covers both).
  Without a free place nothing is sent and the window names the PCs. A recovery older than this version must be updated
  first: it does not send the PC's identity. BootGuardian never says a PC is gone, so its places are freed only with
  **Free the BootGuardian PCs** in this section. BootGuardian used on its own, from its own window, is not counted.

### 23.7 Telegram alerts

See [section 24](#24-telegram-alerts).

### 23.8 Diagnostic access

Creates a read-only **Diagnostic code** so NetGuardian support can see this server's malfunctions in BugGuardian.
Choose a **Name** and a **Duration** (1, 7 or 30 days, or **6 months**), then copy the code: it is shown only once. It expires by itself;
**Revoke** ends it at once. Keep 6 months for support you trust to look at any time, and revoke it when you no longer need it.

### 23.9 File folders

Where files are sent, collected and kept: see [section 15.3](#153-file-folders).

### 23.10 Tablets (Samsung Knox)

Owner only. Connects with **Samsung Knox Manage** to see its tablets and give them orders. Off until you turn it on: nothing of it
shows in the menu and Samsung is not contacted. It was written from Samsung's published specification and has not been tried yet with a
real Knox Manage: try it first with one tablet.

It needs a Knox Manage licence (Knox Mobile Enrollment and Knox Configure do not give orders) and the server needs internet.

1. In the Knox Manage console, **API Integration > Add API client**: give it an id and a secret.
2. In **Settings > Tablets (Samsung Knox)** write the region (the start of your console's address, such as `eu01`), the tenant, the id
   and the secret, tick **Turn on the "Tablets" page** and press **Test and save**. Nothing is saved if Knox does not accept them.

Admins need the *Samsung Knox tablets* right. The **Tablets** page lists them with their model, serial number, user, state and last
connection, and can **Lock** (with a message), **Unlock**, **Restart** and **Send notice** to several at once. Knox delivers each order when the
tablet is connected. **Add to the inventory** enters the selected ones, so that they can be placed in rooms and have their repairs noted.

Wiping a tablet or unenrolling it is not here on purpose: do it in the Knox Manage console. The secret is kept in the server's `config.inf`
(`[Knox]` section) and is never shown.

---

## 24. Telegram alerts

A message on your phone when a PC or the server has a problem. The server sends them itself, so it must reach
`api.telegram.org`. Owner only.

### 24.1 Set-up

1. In Telegram, write to **@BotFather**, send `/newbot` and follow its steps. It gives you a token.
2. Paste the **Bot token** and save it.
3. Write anything to your bot (or add it to a group), press **Find chat** and **Choose** yours.
4. Tick **Which alerts** you want and turn them **On**.
5. **Send a test**.

The section shows **Last sent**, how many alerts are waiting and the last error (they are retried).

### 24.2 Message format

Each alert reads well in the phone's notification preview: what happened first, in bold, then the PC.

```
🟦 Blue screen
━━━━━━━━━━━━━━
🖥 LAB1-PC07 · Lab 1
📝 Code 0x0000009F (driver power state failure)
🕒 10/12/2026 09:41
🏫 North High School
```

The lines are the alert, the PC and its group, the description, the date and time (the school's time zone), and the
site. The site is the name NetGuardian has in `anyguardian.inf` (`[Apps] NetGuardian=`; without that file, the name
in `config.inf`), the same one the console shows in its header. The texts follow the server's language.
Related events are grouped: a power cut that switches off many PCs at once, or a maintenance alert for many PCs, is
one message. Its title says how many PCs (`· 12 PCs`), a 🏫 line counts them by group (`Lab 1: 8 · Lab 2: 4`), and the
🖥 line names them when there are 10 or fewer.

### 24.3 Available alerts

| Alert | When |
|---|---|
| **Attempt at a Windows administrator's password** | Wrong passwords for a PC's administrator account |
| **Blue screen** | A PC crashed (known when it starts again) |
| **Power cut or sudden shutdown** | A PC went off without shutting Windows down (power cut, cable or button) |
| **Dangerous malware (Microsoft Defender)** | Defender found malware |
| **Defender off** | Real-time protection off for more than 3 minutes |
| **Disk failing** | A disk is failing |
| **Backup failed** | The server's daily backup failed |
| **Low disk space** | A PC is running out of disk |
| **Restore failed** | A restore did not finish |
| **Hardware changed** | A part or device was added, removed or disconnected, named by what it is and its maker: "Disconnected: Projector Hitachi", "Disconnected: Mouse Logitech" (reported only if still missing a minute later). Screens and internal parts are checked when the PC connects and once a day; USB mice, keyboards and webcams, every hour. The model and serial number are in **Log** |
| **DeskGuardian could not be installed** | A DeskGuardian deployment failed |
| **Server error** | The server had an error |
| **High temperature** | A PC's processor reached 85 °C or more; at most 2 alerts a day per PC |
| **Antivirus out of date** | A PC's Defender signatures are more than 7 days old |
| **Restart pending** | A PC has been waiting more than 3 days to restart (after Windows updates) |
| **Not connected** | A PC has not connected for more than 7 days |
| **Fault** | Someone reported a fault with a PC's QR label (what they wrote is not sent) |
| **Unprotected after maintenance** | A PC ended its night maintenance without its protection |
| **Morning summary** | Once a day, at the time and on the days you choose (07:45, Monday to Friday): per classroom, how many PCs are ready, how many are off, and which have a problem and why |
| **The web filter does not answer** | AdGuard Home has been silent, or OpenDNS has not filtered, for 3 minutes ([section 25.5](#255-web-filter-adguard-home)). Once, until it answers again |

The first seven, **High temperature**, **Antivirus out of date**, **Restart pending** and **The web filter does not answer** are on by default.
**Not connected** is off by default: in the holidays it would fire for almost every PC. **Fault** and **Unprotected after
maintenance** are off too, and so is **Morning summary**. A PC that is off counts as off, not as faulty. If the server is off at
that time and for the next half hour, that day has no summary.

**Antivirus out of date**, **Restart pending** and **Not connected** are checked once an hour. Each is sent once per PC, and again only after it was solved and came back;
when several PCs are found at once they come in one message. Turning one of them on later also tells you about PCs
that were already in that state.

Notes: PC names and administrator account names go through Telegram. The server cannot report that it is itself off.
Blue screens and power cuts are known when the PC starts again, and may be lost under the write filter.

---

## 25. Network: UniFi, MikroTik and web filter

Both tabs appear in the left menu only when the integration is set up in ConfigGuardian on the server's PC.

### 25.1 UniFi

Shows the access points and WiFis of the school's UniFi console (refreshed every 30 seconds): name, model, IP and
state of each AP; bands, security and whether each WiFi is hidden.

With **Manage UniFi** permission you can also:

- **New WiFi**, **Edit** and delete WiFis: name, password (**Generate** makes one), bands, network, hidden, on/off;
- choose **Which APs broadcast it**: **Every AP**, a list, or by UniFi tags;
- **Share the WiFi**: the network name, password and a QR code to join, with **Print**.

Every change is summarised and confirmed first, with warnings (for example "The password changes: connected devices
will have to join again").

Set-up (ConfigGuardian > Integrations > UniFi): the console's address, an API key from UniFi Network (with write
access to make changes) and the site name. **Check** pins the console's certificate; the key is only ever sent to that
certificate.

### 25.2 MikroTik

Shows and changes the school's MikroTik router: **Interfaces** (grouped by bridge, with their IPs), **DHCP** (servers,
ranges, gateways, DNS, lease time and leases) and **Firewall** (**Filter** and **NAT** rules).

Every change is **on trial for 2 minutes**: before applying it, a copy (`/export`) is saved on the router. If nobody
presses **Keep change**, the router undoes it by itself, so a mistake that cuts off the console fixes itself.
**Undo now** reverts at once. Only one change can be on trial at a time.

The tab warns when a change touches the interface or IP the server reaches the router through.

Set-up (ConfigGuardian > Integrations > MikroTik): the router's address, a user and password for `api-ssl`, and
**Check** to pin its certificate. RouterOS 6.43 or later. **Open WebFig** opens the router's own web page.

### 25.3 BootGuardian (optional)

When the server is connected to a BootGuardian server, a dialog lets technicians capture a disk image from one PC and
deploy images to others over the network. This integration is configured by the vendor and its window is in Spanish.
It needs a licence that covers BootGuardian ([section 23.6](#236-licences)); without one the imaging actions stay hidden.

### 25.4 System images

**Images** is available to the owner of the connected organisation with a BootGuardian licence and the restore right. **Old RAW cloning (disk copy)** opens the existing
disk-copy workflow.

- To capture one PC, open its menu and choose **Capture system image…**. Choose **Recovery copy** for a copy
  that can be applied back to that PC and its original system disk. Choose **Prepare for cloning and capture**
  to prepare Windows for use on other PCs. **Capture a recovery copy first** is selected by default for this
  option. When the copy completes, open it in **Batches** and choose **Prepare for cloning and capture**.
- To deploy, select PCs or a classroom and choose **Apply image…**. Pick a ready WIM from **System image**
  and select **Check PCs**. Review **Excluded PCs** and the disk warnings. PCs with additional partitions
  are excluded. Enter the **Windows language** if prompted. In **Advanced** you can set **At most N at once**
  and **Wait for my approval after each pilot** for deployment images. At **Confirm deployment**, type the
  requested PC name, classroom name or PC count. Only the listed eligible PCs are sent, and their system disks
  will be erased. If disk validation changes, review the new check and confirm again.
- Open **Images** and select **Batches** to see each PC's status and bytes copied. Use **Approve** for a family
  waiting for approval, **Retry** for an eligible failed PC, or **Cancel PC** or **Cancel batch** to stop active
  work. Confirm cancellation and read the reported bootability and finishing notices.

Before the first use:

- The server needs NetGuardian 0.1.84 or later (0.1.83 did not include the imaging program) and BootGuardian 0.2.0 or
  later in integrated mode.
- After updating the server, press **Prepare again** in the network boot settings. Until then PCs start the previous
  recovery image, which cannot capture or apply images.
- A complete capture and deployment has not been tested on real PCs yet. Applying an image erases the whole disk: try it
  first on one PC that has a backup, not on a whole classroom.

---

### 25.5 Web filter (AdGuard Home)

Stops pornography on the whole school network: PCs, phones, tablets and Chromebooks, with nothing installed on them. The filter is
**AdGuard Home**, a free program of its own; NetGuardian controls it. Needs the *Web filter* right.

**Set-up, once:**

1. Install [AdGuard Home](https://github.com/AdguardTeam/AdGuardHome#getting-started) on a computer that is always on and has a **fixed IP**. The
   NetGuardian server's own PC will do, unless it is already a DNS server (a Windows domain controller, for example). On Windows: unzip it
   in `C:\AdGuardHome` and run `AdGuardHome.exe -s install` there as administrator.
2. Open `http://127.0.0.1:3000` on that computer and follow its assistant: web page on port **3000**, DNS server on port **53**, a user and a
   long password.
3. In that computer's firewall, allow port 53 (UDP and TCP) from the school network.
4. In **ConfigGuardian > Integraciones > Filtro web**: the address (`127.0.0.1:3000` if it is on the server's PC), that computer's IP on the
   network, the user and the password. Save and restart the service.

**The page:**

- **Adult filter** and **Safe search** (Google, Bing and others leave out explicit results; YouTube goes to restricted mode).
- **Pause**: 15 or 30 minutes, 1 or 2 hours, for the whole network. It comes back by itself.
- **The school's websites**: type one and **Check** it, **Always allow** it or **Always block** it, with everything under it. Rules you wrote in
  AdGuard itself stay.
- **Blocked in the last 24 hours**: what, which device and how many times. It is data about minors: **Keep** one day or **Nothing**. AdGuard
  comes set to keep 90 days; the page says so until you choose.

**Compulsory for the whole network** (needs the MikroTik set up, and its right): **Make it compulsory** tells the router to

- hand out AdGuard as the DNS, and `1.1.1.3` second;
- send to AdGuard the questions of whoever has another DNS set by hand;
- ask AdGuard itself every 30 seconds. If it does not answer, everyone is sent to `1.1.1.3`, which also filters pornography but does not know
  your lists; when it answers, back to AdGuard. The page says when that is so;
- close port 853, one of the ways of encrypted DNS.

As any change to the router, it is on trial for 2 minutes: open a website from a PC of each network before keeping it. The page also says
**Halfway** when someone changes those rules on the router, or puts another before them; **Put it right** mends it. **Stop forcing it** removes only those rules and puts the earlier DNS back.

If the router was connected before 0.1.94, the page asks for one more permission for its user the first time, and gives the line to type in
WinBox: the router needs it to ask AdGuard. Turning AdGuard off takes up to half a minute to be noticed.

**With a Windows domain**, the PCs must keep the domain's DNS, so that network's DHCP stays as it is and the page says so. On the domain
controller set AdGuard as the forwarder. The page then shows the controller instead of each PC.

**What it does not do:** it sees the name of a website, not its content, so Reddit or X are open or closed whole. A VPN or mobile data get round
it. Browsers can use their own encrypted DNS: run **Browsers: turn encrypted DNS off** from the script library on the PCs. It does not cover
IPv6.

**With OpenDNS instead of AdGuard Home.** The same page, with a free service of Cisco: no computer to keep on, and less to control. Turn it on
in **ConfigGuardian > Integraciones > Filtro web (OpenDNS)**; only one of the two filters can be on. Two kinds:

- **FamilyShield**: no account. It blocks pornography and cannot be customised.
- **My account**: a free OpenDNS Home account. Type its user, its password and the name its network has in the OpenDNS panel, and allow dynamic
  IP updates for that network there.

The page then shows:

- whether pornography is **really** being filtered: every time it asks OpenDNS for its own test website;
- the school's public IP. OpenDNS knows whose rules to apply by that address, so NetGuardian sends it when it changes; **Send the IP now** does
  it at once;
- **Check a website**, and **Compulsory for the whole network** as above, with OpenDNS's two servers. The router goes to the second one while the
  first does not answer. Names created in the MikroTik's own DNS stop working;
- **Open my OpenDNS panel**: categories, and allowed or blocked websites, are changed there. OpenDNS gives other programs no way to do it, nor
  to see what was blocked.

The Telegram alert *The web filter does not answer* also tells when OpenDNS stops filtering for 3 minutes. The NetGuardian server must go out
to the internet through the same connection as the school.

### 25.6 Websites on the PCs

**Web filter > On the PCs** is what NetGuardian's own agent blocks, in Chrome, Edge and Firefox, on the PCs with Windows; also when a laptop is away
from the school. Needs the *Restrictions* right, and works with or without AdGuard Home or OpenDNS. When one of those is on, the page has two
tabs: **On the PCs** and **On the network**.

**The school's websites** count for every PC with Windows. Type one and choose:

- **Always block**: it never opens, with everything under it.
- **Allow while internet is blocked**: it opens also while internet is blocked or cut for a class (up to 30).

Only an administrator who sees every PC can change them. PCs that are off get them when they connect. A website always blocked does not open either
when a timetable or a class cut allows it; if they allow the main site (`google.com`) and only a part of it is blocked (`mail.google.com`), that part opens.

**Internet on the PCs**: choose PCs, by group or by name, and then:

- **Block internet**: until you open it again, also after a restart. Only the school's allowed websites and the console open. Other programs with
  their own connection can still get out.
- **Open internet**: takes that away, and a class cut too.
- **Cut for a while…**: the same as **Classroom > Cut internet…** ([section 13.4](#134-cut-internet-and-give-internet-back)).
- **Blocks by timetable…**: rules by days and hours, in the school's time zone. Each has a **Rule name**, **Days**, **From** and **To**;
  **Websites** to block, or the only ones allowed (one per line); and **Programs that are closed** (for example `steam.exe`) as soon as they
  start. The school's allowed websites do not open during an *Allow only these websites* rule.

Firefox notices once reopened. Rules apply every 2 seconds, also when the PC cannot reach the server.

## 26. Companion programs

### 26.1 ConfigGuardian

On the server's PC (Start menu; asks for administrator rights). Tabs:

- **Centro**: the school's name, welcome text and logo. In the console the logo goes beside the school's name. On what the
  PCs show (locked screen, messages, restart notices, polls, the blocked internet page) it goes over the lower right corner
  of NetGuardian's icon. The PCs' windows draw `.png` and `.ico`; with an `.svg` they show only NetGuardian's icon.
- **Aspecto**: theme, light/dark, language, and each program's displayed name.
- **Programas**: AnyGuardian programs on this PC.
- **Integraciones**: UniFi, MikroTik and the web filter (AdGuard Home); the first two with **Check** to pin the device's certificate, and the "prepare the router"
  help.

On saving it offers to restart the **NetGuardian Server** service. The PCs get the new look when they reconnect. On
managed PCs ConfigGuardian only shows the values and explains they are changed on the server.

### 26.2 BugGuardian

A read-only window for NetGuardian support: the server's malfunctions, PCs' problems and server logs. On the server's
PC it offers this school the first time; you only paste a diagnostic code (**Settings > Diagnostic access**).

Each problem says what is wrong, **Why** and **What to do**, and keeps the original message. **PC breakdown** marks the faults of the PC
itself, apart from the programs': a failing or worn disk (which one, and how worn), a worn battery, blue screens with what usually
causes that code, heat, sudden shutdowns, a changed part, and the faults the school's staff report with the PC's label (the kind, not
what they wrote). Filter them with **Source**. **Copy as report** takes the explanation too.

### 26.3 VisorGuardian

Opens, in a readable window, the diagnostic tool's report (`diagnostico-<PC>.json`) and the console's exported CSV files
(counts, the PCs to look at first, filters, table or PC by PC). Drop the file on the window, choose it, or open it with
`VisorGuardian.exe <file>`.

### 26.4 Diagnostic tool

*Diagnóstico de NetGuardian* is in the Start menu of every PC with the agent. For a PC that will not install, download
it from the token dialog ([section 7.1](#71-create-a-group-and-a-token)), take it on a USB drive and press **Generar informe**. It checks, from the network, the DNS, ports,
https and certificate of each server address; on the server itself (as administrator) it also checks its files,
`config.inf`, ports, firewall, scheduled task and backups, even when the server cannot start. It shows what it found
and what to do, and saves a file for support. Windows may warn that it does not recognise the program: press **More
info** and **Run anyway**.

### 26.5 Desktop and Android apps

- **NetGuardian desktop app** (`NetGuardianConsola.exe`): the console in its own window. It asks for the server address
  the first time, and can launch DeskGuardian sessions.
- **Android app**: opens only after the fingerprint, face or phone PIN (again after a minute away). It keeps a list of
  schools and shows whether each answers. Adding a school accepts its certificate fingerprint once; a different
  certificate later is refused.

### 26.6 DeskGuardian

An optional remote desktop tool. When the server carries the DeskGuardian package, **Install DeskGuardian** deploys it
to PCs with a password per PC kept encrypted, and **Control with DeskGuardian** opens a session without asking for that
password (passwordless access, DeskGuardian 0.1.4 or later). The server can repair PCs whose DeskGuardian differs from
its package (`[DeskGuardian] Reparar` in `config.inf`). The PC details show its state.

Two PCs with the same DeskGuardian ID (cloned disks, or network adapters that repeat their address) cannot be controlled
with it: NetGuardian refuses rather than open the wrong PC, and says which PCs share it. Select one of them and use
**Remote → New DeskGuardian ID** (needs the *Run commands* right). It works on several PCs at once. Anyone connected is
cut off, the password stays, and the new ID shows in Results. With the write filter on, do it in maintenance.

---

## 27. Server administration

### 27.1 Folders

| Path | Contents |
|---|---|
| `C:\Program Files\NetGuardian Server\` | The server program |
| `C:\ProgramData\AnyGuardian\NetGuardian\Server\` | Data: database, `config.inf`, `secret.key`, certificate (`tls\`), uploads |
| `...\Server\backups\` | Daily backups (unless `CarpetaCopias` says otherwise) |
| `...\Server\logs\server-<date>.log` | Server log, kept 30 days |
| `...\Server\updates\` | Downloaded versions and `install-<version>.log` |
| `C:\ProgramData\AnyGuardian\anyguardian.inf` | The school's brand, shared by every AnyGuardian program |

### 27.2 config.inf

`C:\ProgramData\AnyGuardian\NetGuardian\Server\config.inf`. Only the PC's administrators can change it. Each key has a
comment above it. The console only changes `NombresHttps`, the folders of `[Aula]`, the backups' folder and `[Knox]`.
After changing something here, restart the service:

```bat
sc stop "NetGuardian Server"
sc start "NetGuardian Server"
```

| Section | Key | Meaning |
|---|---|---|
| Red | `Puerto` | http port (default 8080) |
| Red | `PuertoHttps` | https port (default 8443) |
| Red | `RedirigirHttps` | 1: http pages go to https; 0: no |
| Red | `NombresHttps` | Public names or IPs for the certificate, comma separated ([section 23.4](#234-https-certificate)) |
| Aula | `CarpetaPCs` | Folder on the PCs where files are sent |
| Aula | `CarpetaPCsRecogida` | Folder on the PCs files are collected from (empty: the same as `CarpetaPCs`) |
| Aula | `CarpetaRecogida` | Folder of the server or the network for collected files (empty: zips only) |
| Aula | `UsuarioRecogida`, `ContrasenaRecogida` | Account for that network folder |
| Seguridad | `ClaveRecuperacion` | Key for "Forgot your password?" (empty: not offered) |
| Avanzado | `CarpetaCopias` | Folder of the server or the network for the daily backups (empty: the data folder) |
| Avanzado | `UsuarioCopias`, `ContrasenaCopias` | Account for that network folder |
| Avanzado | `BaseDeDatos` | Your own Postgres (empty: the embedded database) |
| Actualizaciones | `Automaticas` | 1: new versions install themselves; 0: the owner installs them |
| Actualizaciones | `Hora` | Hour of the automatic install, 0-23 (default 3) |
| Actualizaciones | `Origen` | Where updates come from (empty: NetGuardian's site; `no`: do not look) |
| Actualizaciones | `PilotoAgentes` | Limit agent updates to one group (and its subgroups) |
| DeskGuardian | `Automatico` | 1: PCs without DeskGuardian, or with an older one, install it by themselves, once per version; 0: only from the console |
| DeskGuardian | `Reparar` | 1 (default): reinstall the server's DeskGuardian on PCs that report another build |
| UniFi | `Activa`, `Direccion`, `ClaveApi`, `HuellaCertificado`, `Sitio` | The UniFi page. Set it up with ConfigGuardian ([section 25.1](#251-unifi)) |
| MikroTik | `Activa`, `Direccion`, `Usuario`, `Contrasena`, `HuellaCertificado`, `WebFig` | The MikroTik page. Set it up with ConfigGuardian ([section 25.2](#252-mikrotik)) |
| FiltroWeb | `Activa`, `Direccion`, `Usuario`, `Contrasena`, `IpDns` | The Web filter page. Set it up with ConfigGuardian ([section 25.5](#255-web-filter-adguard-home)) |
| OpenDNS | `Activa`, `Modo` (`familia` or `cuenta`), `Usuario`, `Contrasena`, `Red` | The Web filter page with OpenDNS instead of AdGuard Home. Set it up with ConfigGuardian |
| Knox | `Activa`, `Region`, `Cliente`, `Inquilino`, `ClaveCliente` | The Tablets page. Set it up in **Settings > Tablets** ([section 23.10](#2310-tablets-samsung-knox)) |

A key with a wrong value falls back to its default and is noted in the server log. The server never fails to start
because of it.

Changing the http port needs no firewall change (the rule allows the server program). PCs already installed keep
using the address they were installed with: reinstall the agent with the new address.

### 27.3 anyguardian.inf

Change it with ConfigGuardian rather than by hand.

| Section | Key | Meaning |
|---|---|---|
| Marca | `Centro` | The organisation's name (max. 60) |
| Marca | `Logo` | `brand\logo.png` (or .svg/.ico, at most 1 MB) inside the AnyGuardian folder |
| Marca | `Tema` | Pizarra, Tinta, Ladrillo, Grafito, Ciruela or Océano |
| Marca | `Modo` | auto, claro (light) or oscuro (dark) |
| Marca | `Idioma` | es or en |
| Marca | `Bienvenida` | Sign-in page text (max. 200) |
| Apps | `NetGuardian`, `BugGuardian`, `VisorGuardian`, `DeskGuardian`, `ConfigGuardian` | Each program's displayed name (max. 40) |
| Gestion | `Origen` | local (changed on this PC) or servidor (written by the agent) |

### 27.4 Restoring a backup

In **Settings > Backups**, press **Restore file** (a downloaded backup and its password) or **Restore** beside an automatic one.
The server opens and checks it, and shows the school, the date and how many PCs and admins it has. Nothing changes until
you press **Restore and restart**. It takes about a minute; then sign in with the users and passwords of the backup.

- Whatever changed after the backup is gone from the console. PCs added later have to be enrolled again.
- Orders that were waiting for a PC when the backup was made are not sent.
- What was there before is kept in a `before-restore-<date>` folder of the server's data. Delete it when you no longer need it.
- The name, logo and colours come back a few minutes later, and the server restarts once more.
- A backup from a newer version is refused: update the server first.

If the console does not open, as administrator:

1. `sc stop "NetGuardian Server"`
2. `"C:\Program Files\NetGuardian Server\netguardian-server.exe" restore <folder of an automatic backup>`
3. `sc start "NetGuardian Server"`

With your own Postgres, use `pg_dump` instead.

### 27.5 Moving or rebuilding the server

1. Turn the old server off, if it still works: there cannot be two at once.
2. Install the same or a newer version on the new PC and give it the old one's address (name or IP), so that the agents find it.
   If the address changes, reinstall the agent on the PCs.
3. On that same PC open `http://localhost:8080`. On the first screen, under **Do you have a backup?**, press **Restore file**.
   No activation code is needed. For an automatic backup, use the command above with its folder.
4. The http port is the one in the backup.

### 27.6 Agent command line

For testing on your own PC without changing anything:

```bat
netguardian-agent enroll --server http://server:8080 --token lk_... --data-dir C:\temp\agent
netguardian-agent run --data-dir C:\temp\agent --dry-run --simulate-uwf
```

---

## 28. Troubleshooting

| Problem | What to do |
|---|---|
| The browser warns about the certificate | Install the server certificate in "Trusted Root Certification Authorities" ([3.3](#33-https-and-the-certificate)) and use an address it covers ([23.4](#234-https-certificate)) |
| A PC does not appear after installing | Check it reaches `http://server:8080`; run the diagnostic tool on it ([26.4](#264-diagnostic-tool)) |
| Agent install stops with error 2502 or 2503 | Use the PowerShell command in the token dialog ([7.2](#72-install-the-agent)) |
| A PC "jumps" between two entries | Same board id: merge or keep both from the notice ([7.4](#74-may-be-the-same-pc)) |
| A command stays **Queued** | The PC is off or offline; see **Pending actions** ([11.2](#112-commands-to-pcs-that-are-off)) |
| Rename, IP change or uninstall is refused | Protection (write filter) is on: turn it off first |
| A program installed by hand disappeared | The PC restored: install it with **Save as the new baseline** or in maintenance and save a baseline |
| **Restore not available** | The edition has no restore: use Education/Enterprise with UWF, or Pro/Home for user folders |
| **Last restore: Failed** | See the reason in the PC's details and the Log; save a new baseline if the profiles changed a lot |
| **Power on** does nothing | Enable Wake-on-LAN in the BIOS and the network card; the PC must have been on once with the agent |
| **Show my screen** is greyed | Open the console over https |
| Internet cut does not stop a program | Only browsers are cut; programs with their own connection can still go out |
| No Telegram alerts | **Send a test**; check the server reaches `api.telegram.org` and the last error shown |
| Agents stay on an old version | **Settings > Agent updates**; under the write filter they wait for maintenance |
| The console says **Reconnecting…** | The server is restarting or unreachable; it reconnects by itself |
| **Credentials** asks for a secure connection | Open the console over https ([3.3](#33-https-and-the-certificate)) |
| Vault password forgotten | Use the recovery code ([6.5](#65-credentials)); without it the vault cannot be opened |
| Something else | Create a diagnostic code for support ([23.8](#238-diagnostic-access)) |

Server log: `C:\ProgramData\AnyGuardian\NetGuardian\Server\logs\server-<date>.log`. Agent errors show in each PC's
**History > Agent warnings and errors**.

---

## 29. Security and privacy

- **Signed commands**: every command is signed with the school's key; agents refuse anything else. Agent and server
  updates are checked against signatures and hashes before they run.
- **Encrypted connections**: the console uses https; agents move to an encrypted connection pinned to the server's key.
- **Permissions and scope**: give each admin only the rights and groups they need. PC types hide staff PCs. Changing an admin's access,
  disabling them or giving them a new password signs them out everywhere, and what they had open (the live list, remote control, a
  terminal) ends within half a minute.
- **The console's page** cannot be shown inside another site's page, and the browser runs only the console's own programs in it.
- **Powerful rights**: **Run commands** (scripts and the administrator terminal) and **Remote control** give full control
  of a PC. Grant them only to trusted technicians. There is no two-factor sign-in yet: these rights rely on the
  permission, the school's signature and the Log.
- **The Log** keeps who did what. The terminal's contents and votes in anonymous polls are never recorded.
- **What leaves the school**: only Telegram alerts (PC and administrator account names), update checks, and what you
  share with support through a diagnostic code.
- **Credentials** are encrypted in the browser with each admin's vault password ([section 6.5](#65-credentials)): neither the server
  nor a backup can read them.
- **Backups** contain the server's keys: whoever has one can give orders to every PC. The downloaded ones are encrypted with your
  password; the automatic ones are not, so keep their folder for administrators only.
- **Students** should use standard accounts; protection and restrictions do not stop a local administrator.

---

## 30. Appendix

### 30.1 Permissions

| Section | Permissions |
|---|---|
| View | **See PCs, activity and log** · **Export data** |
| PC types | **See teachers' PCs** · **See Administration PCs** · **See Classroom PCs** · **See Office PCs** ([section 8.2](#82-pc-types)) |
| Restore and protection | **Restore** · **Save baseline** · **Turn protection on and off** · **When they restore** |
| Power | **Restart and shut down** · **Power on (Wake-on-LAN)** |
| Classroom | **Lock screens** · **Send messages** (also polls and Show my screen) · **Remote control** (also View screen and the classroom view) |
| PC settings | **Restrictions (USB, internet)** · **See and end running programs** · **Rename PCs** · **Change a PC's IP** · **Other PC settings** |
| Deployment | **Windows Update and antivirus** · **Install software (MSI)** · **Send files** · **Run commands** (scripts, the administrator terminal, services, errors and warnings) |
| Administration | **Manage groups** · **Scheduled tasks** · **Alerts** · **Manage users and install PCs** |
| UniFi | **See the UniFi network (access points and WiFis)** · **Manage UniFi** |
| MikroTik | **Manage the MikroTik router** |
| Web filter | **Web filter** ([section 25.5](#255-web-filter-adguard-home)) |
| Network boot | **Network boot** ([section 17.10](#1710-network-boot)) |
| Tablets | **Samsung Knox tablets** ([section 23.10](#2310-tablets-samsung-knox)) |
| Students | **Students**: the list, user supervision and the usage record ([section 8.7](#87-students-and-user-supervision)) |

UniFi, MikroTik, Web filter and Tablets show only when they are set up.

### 30.2 Profiles

| Profile | Permissions |
|---|---|
| **Teacher** | See PCs, Restore, Lock screens, Send messages |
| **Technician** | Everything except Manage users, Manage UniFi, Web filter, Samsung Knox tablets and seeing Administration, Classroom and Office PCs |
| **Read only** | See PCs, activity and log |

Change any tick and the profile shows **Custom**. What the Technician lacks is never part of a profile: grant it one admin at a time.

### 30.3 Script library

| Category | Scripts |
|---|---|
| Network | Show the network settings · Test internet and DNS · Flush the DNS cache · Turn encrypted DNS off in the browsers · Repair the network stack (needs a restart) · Set Windows up for Wake-on-LAN |
| Printing | Clear a stuck print queue · Show printers and jobs |
| Windows Update | Show pending updates · Last installed updates · Repair Windows Update · Secure Boot certificates (2023) |
| System and maintenance | Free disk space · Check the disk · Change the sleep time · Restart into the BIOS/UEFI · Restart in safe mode (once) · Apply group policies · Sync the clock · Check Windows files (sfc) · Repair the Windows image (DISM) · Uptime and last restart · Programs that start with Windows |
| Users | User profiles and their size · Delete profiles unused for 90 days · Who is signed in · Sign in automatically as Alumno |
| Antivirus (Defender) | Defender quick scan · Update Defender signatures · Threats Defender found |

**Delete profiles unused for 90 days** never deletes Administrator or Alumno profiles, nor one signed in. Do not use it
on PCs with protection installed, not even in maintenance: every restart puts profiles back to the baseline, so they
all look unused. **Check the disk** leaves the repair for the next restart; with protection on, run it in maintenance.

**Secure Boot certificates (2023)** only reads. The 2011 certificates expired in 2026: a PC without the new ones starts as
usual but gets no new start-up protections. Its answer, in Spanish, is `AL DÍA` (up to date), `CERTIFICADOS PUESTOS`
(installed, Windows has not finished), `PENDIENTE` (missing: install Windows updates, then look for a newer BIOS),
`NO SE APLICA` (Secure Boot is off or absent) or `SIN DATOS` (could not be read).

**Change the sleep time** sets how long a PC takes to go to sleep by itself, from 5 minutes to 5 hours or **Never**. Choose it apart for
**Plugged in** and **On battery**; **Leave as it is** does not touch one of them. It applies to everyone who uses the PC, in the power plan it
has now, and its answer says the time before and after. **Never** also turns off hibernating by itself. A PC asleep shows as off in the
console. If a group policy sets the time, the answer says so and the policy wins. With protection on, run it in maintenance.

**Set Windows up for Wake-on-LAN** turns on wake by magic packet on the wired network cards and turns off Fast
Startup; Wake-on-LAN must also be on in each PC's BIOS/UEFI. **Restart into the BIOS/UEFI** works only on UEFI PCs and
restarts after 30 seconds. **Restart in safe mode (once)** starts Windows once in safe mode with networking, with the
agent running so the PC stays in the console; the next restart goes back to normal Windows.

### 30.4 Features that need a recent agent

| Feature | Agent |
|---|---|
| Programs list, health | 0.1.25 |
| Exports of sign-ins and problems | 0.1.51 |
| Merging the same PC | 0.1.61 |
| Telegram alerts from PCs, polls | 0.1.70 |
| Windows Update, restart pending, last session | 0.1.71 |
| Administrator terminal, high temperature alert, Connection column | 0.1.72 |
| Restart pending alert (counts from the server's 0.1.74 on) | 0.1.71 |
| Partitions | 0.1.79 |
| Growing C: up to the most Windows allows on an MBR disk | 0.1.82 |
| Night updates and shutdown, start-up times, end time of the internet cut | 0.1.85 |
| USB devices in the hardware alerts, projectors told from monitors | 0.1.86 |
| The PC's clock on the server's time, the new DeskGuardian ID shown at once | 0.1.88 |
| A restart shown as done only once Windows has started again | 0.1.89 |

Agents update themselves from the server ([section 23.3](#233-agent-updates)).
