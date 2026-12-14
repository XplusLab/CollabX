<p align="center">
  <img src="images/collabx-cover.png" alt="CollabX: team chat, shared views and time-saving tools for Revit" width="100%">
</p>

<p align="center">
  <a href="https://github.com/XplusLab/CollabX/releases/latest"><img src="https://img.shields.io/github/v/release/XplusLab/CollabX?style=for-the-badge&label=version&labelColor=101010&color=FF2B18" alt="Latest version"></a>
  <img src="https://img.shields.io/badge/Revit-2024%20to%202027-101010?style=for-the-badge&labelColor=101010&color=3A3936" alt="Revit 2024 to 2027">
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-101010?style=for-the-badge&labelColor=101010&color=3A3936" alt="Windows 10 and 11">
  <img src="https://img.shields.io/badge/trial-15%20days-101010?style=for-the-badge&labelColor=101010&color=FF2B18" alt="15-day trial">
</p>

<h3 align="center">Your project team's chat, next to the model.</h3>

<p align="center">
  Share a view, mark the problem, mention the right person<br>and track the issue until it's resolved.
</p>

<p align="center">
  <a href="https://github.com/XplusLab/CollabX/releases/latest"><b>⬇ Download the 15-day trial</b></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://archismail.gumroad.com/l/CollabX"><b>Subscribe on Gumroad</b></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="#install">Install</a>
</p>

---

## Talk about the model, in the model

<img src="images/screenshot-02-chat-in-revit.png" alt="The chat panel in Revit with a shared 3D view and an open issue" width="100%">

- **Channels, @mentions and private conversations** in a panel inside Revit
- **Shared views:** 3D views, plans, sections and sheets with markup. Colleagues click once to go to the same view.
- **Issues:** turn a message into an issue and mark it resolved when it's done
- **Photos, screenshots and emoji**
- **Request Sync:** ask a colleague to sync and release the elements you need

## One chat for every discipline

Architecture, structure, mechanical and electrical can share one project chat, even when each works in its own linked model.

- **Shared views across links:** camera, section box and pins open at the right place in the other model
- **Mention a discipline:** `@Mechanical` or `@Electrical` reaches everyone who works in that model
- **Issues for a discipline,** also straight from the Clash List
- **Link updates:** see when a linked model was synced, and reload it with one click

## Also outside Revit

<table>
  <tr>
    <td width="50%"><img src="images/screenshot-01-chat-desktop.png" alt="CollabX Desktop with several projects"></td>
    <td width="50%"><img src="images/screenshot-03-popups.png" alt="A pop-up with a shared view and a reply box"></td>
  </tr>
  <tr>
    <td valign="top"><b>CollabX Desktop</b><br>The chats of several projects in one window, without opening Revit. For chats in a shared folder, in Autodesk Docs or on a CollabX server.</td>
    <td valign="top"><b>Pop-ups you can answer</b><br>See the message and the shared view, reply, and keep drawing. Mute one conversation or everything.</td>
  </tr>
</table>

## Tools for everyday work

<table>
  <tr>
    <td width="50%"><img src="images/screenshot-05-model-check-and-clashes.png" alt="Model Check and Clash List"></td>
    <td width="50%"><img src="images/screenshot-06-batch-tools.png" alt="Export Sheets and Find and Replace"></td>
  </tr>
</table>

| Tool | What it does |
|---|---|
| **Who Changed** | Who created, last changed and holds the selected elements |
| **Model Check** | Warnings, imported CAD, in-place families, problem rooms and views not on sheets |
| **Element IDs** | Copy ids, or paste text to select the elements in it |
| **Export Sheets** | PDF and DWG with your own file names, saved sheet sets, and one master drawing with every sheet as an xref (needs AutoCAD) |
| **Make Sheets** | Many sheets from a list, for example from Excel |
| **Find and Replace** | In view, sheet and room names and numbers |
| **Excel Link** | Edit schedules in Excel and bring the changes back |
| **Clash List** | Find overlapping elements, also in linked models, and post them as issues |
| **Clean Up** | Remove unused views, imported CAD and unused families |

Tools that change the model show you the changes first, and you can undo them in one step.

## See who changed what

<img src="images/screenshot-07-model-log.png" alt="The Model Log with a chart and a list of changes" width="100%">

The **Model Log** shows who added, changed or deleted what, after each Sync with Central.

## Your chat, where you want it

<img src="images/screenshot-04-encryption-and-codes.png" alt="Inviting people with a code" width="100%">

| Storage | Good for |
|---|---|
| **Shared folder** | An office network. No server needed. |
| **Autodesk Docs (ACC)** | Teams on Autodesk Construction Cloud. Needs an Autodesk client ID, once per company. |
| **CollabX server** | Instant messages, on an office PC or in the cloud |
| **Inside the Revit model** | Nothing to set up, also for cloud models. Messages arrive when people sync. For one model only. |

New projects start **encrypted**: messages and photos are locked on the sender's computer, and only people with the project's code can read them. Names, times, channel names and issue status stay visible to whoever runs the storage.

---

## Install

1. Download **`CollabX-<version>-Revit2024-2027.msi`** from the [latest release](https://github.com/XplusLab/CollabX/releases/latest).
2. Close Revit, then run the file. It installs for your Windows user only, so you don't need admin rights.
3. Start Revit (2024, 2025, 2026 or 2027) and click **Always Load** when asked about CollabX.
4. Open a project and choose **CollabX ▸ Project Setup**. CollabX Desktop is in the Start menu.

<details>
<summary><b>My PC blocks MSI files</b></summary>
<br>

Download `CollabX-<version>-Revit2024-2027.zip` instead, extract it, and double-click `Install-CollabX.cmd`.
</details>

<details>
<summary><b>Windows blocks CollabX</b></summary>
<br>

The files don't have a digital signature yet. On PCs where **Smart App Control** is on, Windows can block them. Write to [info@xplus-studio.com](mailto:info@xplus-studio.com) if this happens to you.
</details>

<details>
<summary><b>How updates work</b></summary>
<br>

CollabX checks this page once a day and tells you about a new version. **CollabX ▸ Updates** downloads it, compares it with the published SHA-256 checksum, and installs it when you close Revit.
</details>

<details>
<summary><b>Setting up a CollabX server (optional)</b></summary>
<br>

Only needed if your team wants the CollabX server storage. Run `CollabX.Server-<version>-Setup.msi` once, on one PC that stays on (needs administrator rights). The **CollabX Server** window then shows the address and the admin key for Project Setup. Teammates don't install it.

For a Linux machine in the cloud, use `CollabX.Server-<version>-cloud.zip` and follow its `README.txt`.
</details>

## Trial and subscription

Use everything for **15 days**, without an account or a key. To continue, [subscribe on Gumroad](https://archismail.gumroad.com/l/CollabX) and paste the licence key from your receipt into **CollabX ▸ Licence**.

- One subscription is for **one person on one computer**. Every teammate needs their own.
- CollabX checks the key online about once a day and works up to 14 days offline.
- Without a subscription you can still read the chat.

## Support

[info@xplus-studio.com](mailto:info@xplus-studio.com) · [xplus-studio.com](https://xplus-studio.com)

---

<p align="center">
  <img src="images/collabx-icon.png" alt="CollabX icon" width="72"><br>
  <sub>© 2026 X+1 Studio. CollabX is commercial software under the <a href="LICENSE">CollabX license</a>; see <a href="NOTICE">NOTICE</a>.<br>
  Versions 0.2.0 and 0.2.1 were released under the Apache License 2.0.<br>
  Screenshots show sample projects. CollabX is not made or endorsed by Autodesk. Revit is a trademark of Autodesk, Inc.</sub>
</p>
