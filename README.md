# NetGuardian

**Manage, protect and reset the shared Windows PCs of school labs, libraries and offices from one web console.**

NetGuardian is self-hosted: one server runs inside the school, a small agent runs on each PC, and staff use the
console in a browser. It needs an activation code, and its licence sets how many PCs it can have
([Licences](MANUAL.md#236-licences)).

[**Download the latest release**](https://github.com/kyndois/NetGuardian/releases/latest) ·
[User manual](MANUAL.md)

![The PCs page: every lab PC with its connection, protection and session](screenshots/pcs-list.png)

---

## What it does

**Keep every PC as it should be**
- Restores PCs to a saved state (the *baseline*): the whole disk on Windows Education and Enterprise (Unified Write
  Filter), the users' folders on Windows Pro and Home.
- Restore on restart, on sign-out, after idle time, hourly, daily, weekly or on demand.
- Maintenance mode, new baselines and software installs that survive the restore.

**PCs with Linux too**
- An agent for the most used distributions (.deb, .rpm and .tar.gz): power, rename, terminal, scripts, files and its own
  updates, in the same console. Restore, screens and programs are only for Windows for now.

**Run the classroom**
- Live thumbnails of every screen, view a screen, or take remote control in the browser.
- Messages, screen lock, show your screen on every PC, open a web page.
- Cut internet, until a time you choose, but leave the sites you allow, such as Google Classroom.
- See before the lesson how many PCs of the classroom are ready, and why the others are not; or get it by Telegram every
  morning.
- A map of each building, drawn in the console, with its floors, classrooms and offices, and their state.
- A map of the network that draws itself or that you place by hand over your buildings, with the devices of a rack together: what is connected to what, with every IP,
  who answers, and what UniFi or MikroTik detect, each with its type.
- Every switch and router drawn with its ports: who is on each, and which one it is by unplugging its cable. Their settings page and your
  sign-ins, one click away.
- Timetables: breaks and lunch of each year group, and bookings of the computer room or the library without clashes, for every row or only some, and all of them together on one page; a break leaves its room free, and the map shows which rooms are taken along the day.
- What each room has besides PCs: monitors, projectors, printers and more, with their brand and model.
- An inventory made your way: tables with your own columns (20 ready to switch on, or yours: options with colours, yes or no, text, real devices), a row per
  room, only the ones with issues if you like, where every device is, and all of it exported to Excel.
- A map of each classroom, with every PC in its place.
- Send files to the PCs and collect students' work as one zip per PC, with a warning when a folder was empty, a file open or the
  template unchanged, and again before a restart would erase it.
- Quick polls (anonymous by default) and class activity monitoring.

**Look after the PCs**
- Install MSI/EXE software silently, see and uninstall installed programs.
- Up to five programs in view: a mark beside every PC's name says whether it has them.
- A list of programs per classroom: see which PCs lack one or have it old, and bring only those up to date.
- Night maintenance: turn the PCs on, update Windows and programs, and shut them down when nobody is there.
- Fault reports with a QR label on each PC, scanned with a phone; which PCs fail the most and which start slowly.
- "Why is it not working?": the cause of an internet, printing, sound or speed problem in plain words, with safe fixes.
- Printers of a whole classroom: what is wrong, who lacks one, and add it by IP.
- Which PCs to replace first, and why; and whether an installed program is still there after the restore.
- Retry a command only on the PCs where it failed.
- Windows Update from the console, with protection handled for you.
- PowerShell script library (sleep time, updates, disk, printing…), an administrator terminal, running programs, services and event logs.
- Rename PCs, set IP addresses, Wake-on-LAN, restart and shut down with a countdown.
- Every PC on the server's time, and new DeskGuardian IDs for cloned PCs that share one.
- Network boot into a rescue system for PCs that do not start: diagnosis of disks, boot and Windows, and repairs
  from the console (boot files, MBR to GPT, chkdsk, sfc, half-installed updates).
- System images with a BootGuardian licence: capture a PC's Windows as a recovery copy or prepare it for cloning,
  then apply an image to a PC, a selection or a whole classroom, one PC per model first, with progress per PC.
- Block USB storage, sound, CD/DVD and internet, and block websites or programs by timetable.

**Know what is going on**
- One dashboard with what needs you, every command sent and the full log.
- Hardware health (disks, SSD wear, battery, CPU temperature), Wi-Fi or cable link speed.
- History of starts, shutdowns, wrong passwords and blue screens; CSV exports for inventories and reports.
- Telegram alerts: blue screens, power cuts, malware, Defender off or out of date, failing disks, hardware changes,
  high temperature, restarts pending for days, wrong administrator passwords and more.
- A register of repairs of PCs and devices, with cause, material and cost, an intervention log per PC, and the devices whose driver has a problem.
- A full log of what every admin did.

**Built for schools**
- Admin accounts with fine-grained permissions, limited to their own labs. Taking them away also ends what the admin had open.
- A vault for each admin's passwords and links, encrypted in the browser: in groups if you like; nobody else can open it, not even the owner.
- Groups by lab or building, and PC types that keep staff PCs out of reach.
- Clone a lab from one model PC: clones join by themselves in the right group.
- Full backups, daily or as one encrypted file to keep anywhere, restored from the console, also on a new server.
- Signed commands, https, and signed automatic updates for the server and the agents.
- The school's own name, logo, colours and language (English or Spanish).
- Optional UniFi (access points and WiFis) and MikroTik (interfaces, DHCP, firewall) pages.
- **User supervision**: PCs ask for the student's name and number at every sign-in, with a record of who used which PC and when.
- Websites blocked or allowed on the PCs, for the whole school, by timetable or while internet is cut.
- Optional **web filter** against pornography for the whole network, with the free AdGuard Home or OpenDNS: pause it, allow or block websites, see what
  it blocked, and make it compulsory on the MikroTik.
- AnyGuardian licences in **Settings → Licences**: DeskGuardian and BootGuardian pair with the server, and each
  licence counts its PCs once for every program. BugGuardian and VisorGuardian are free.

## Screenshots

| | |
|---|---|
| ![Classroom actions for the selected PCs](screenshots/classroom-menu.png) | ![Details of one PC](screenshots/pc-details.png) |
| **Classroom tools** for the selected PCs | **Details of each PC**: system, protection, hardware health, network |
| ![Dashboard](screenshots/dashboard.png) | ![Telegram alerts settings](screenshots/telegram-alerts.png) |
| **Dashboard**: what needs attention at a glance | **Telegram alerts**: choose what reaches your phone |

*Screenshots taken with simulated PCs.*

## Requirements

| | |
|---|---|
| **Server** | A Windows 10/11 or Windows Server PC (64-bit) that is always on, reachable by the PCs |
| **PCs** | Windows 10 or 11, 64-bit. Students on standard (non-administrator) accounts |
| **Full-disk restore** | Windows Education or Enterprise with the Unified Write Filter feature |
| **Console** | A current Chrome, Edge or Firefox |
| **Ports** | 8080 (agents, http) and 8443 (console, https), both configurable |

## Getting started

1. **Download** `netguardian-server.msi` from the [latest release](https://github.com/kyndois/NetGuardian/releases/latest).
2. **Install it** on the server PC. The wizard asks for the school's name, logo, theme, ports and folders.
3. **Open the console** at `https://<server>:8443`. Send the installation id it shows to your NetGuardian provider
   to get the activation code, then create the owner account.
4. **Trust the certificate**: on the sign-in page, download the server certificate and install it in *Trusted Root
   Certification Authorities* on the computers you use the console from.
5. **Add PCs**: create a group and an install token in the console, then install `netguardian-agent.msi` on each PC,
   by hand or silently:

   ```bat
   msiexec /i netguardian-agent.msi SERVER=http://server:8080 TOKEN=lk_... /qn
   ```

The PCs appear in the console within a minute. The full guide is in the [user manual](MANUAL.md).

## Updates

The server checks this repository every 6 hours. A new version is used only if it is signed by NetGuardian; it
installs by itself at night (or when the owner presses **Install**), and the agents on the PCs update themselves
from the server. Each release lists what changed.

## Release files

| File | What it is |
|---|---|
| `netguardian-server.msi` | The server installer, with the console and the agent for the PCs |
| `netguardian-update.json` | The signed description of the release that servers use to update themselves |

## Privacy

Everything stays on the school's server. Nothing is sent outside except the Telegram alerts you turn on (PC and
administrator account names), the update check against this repository, and what you choose to share with support
through a time-limited diagnostic code.
