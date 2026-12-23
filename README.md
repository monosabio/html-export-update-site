# HTML Export for DBeaver Community

[Español](README.es.md)

HTML Export adds an **HTML Export** button to DBeaver's SQL result viewer, next to *Export data*. One click turns
the rows on screen into a standalone HTML report that you can filter, sort and chart in Edge or Chrome, and copy
into Outlook or Teams. The arrow next to the button also offers **Export complete result**: after you confirm, it
runs the query once more and exports every row, within fixed limits. The same options are in the right-click menu
of the result grid: **HTML Export**, right below *Open with*.

This repository is the extension's **update site**. DBeaver installs and updates HTML Export from this address:

```
https://monosabio.github.io/html-export-update-site/
```

The same address, opened in a browser, shows the available version, its installable ZIP (no GitHub account needed),
its SHA-256 and the signing key. Use the ZIP only when DBeaver cannot reach the site
([Install without network access](#install-without-network-access)).

## Requirements

HTML Export is **only the DBeaver extension**. It does not include, download or install Python or the report
generator: both must already be installed on your computer before HTML Export can produce a report.

| Component | Required version | Notes |
| --- | --- | --- |
| DBeaver Community | **26.2.5 or later** | Validated with 26.2.5 and 26.3.0; newer versions are tested automatically every week. HTML Export 0.8.0 and earlier only install in 26.2.5 |
| Java | 21 or newer | The Java bundled with DBeaver is enough (25 from DBeaver 26.3); nothing else to install |
| Python | **3.10 or newer** | On Windows, the real `python.exe` (not the Microsoft Store alias or a `.bat` launcher) |
| DBeaver Export generator | **26.19.1** or **26.20.0**, unmodified | A separate project, installed separately. HTML Export recognises the installed version and checks 9 of its files against that version's fixed SHA-256 values; it refuses any other version, any modified copy (including line-ending changes) and a folder that mixes files of both versions |
| Operating system | Windows 11 x64 or Linux x86_64 | Other systems have not been tested |

This site does not distribute the DBeaver Export generator. Without it you can install HTML Export, but you cannot
generate reports.

## Install

**Windows, DBeaver installed for all users** (for example in `C:\Program Files\DBeaver`): close DBeaver and start it with
right-click > **Run as administrator** to install HTML Export, until **Restart Now**. DBeaver can then write to its program
folder. Afterwards use DBeaver normally, without administrator rights. A DBeaver installed only for your user does not
need this.

1. Open DBeaver Community (26.2.5 or later).
2. Choose **Help > Install New Software...**.
3. Click **Add...**.
4. Enter **Name** `HTML Export` and **Location** `https://monosabio.github.io/html-export-update-site/`, then
   click **Add**.
5. Check **HTML Export for DBeaver Community** in the list and click **Next >** twice.
6. On **Review Licenses**, read the Apache License 2.0, choose **I accept the terms of the license agreement** and click
   **Finish**.
7. DBeaver asks two security questions (see [Security questions](#security-questions)):
   - **Trust Authorities**: check only the row `https://monosabio.github.io` and click **Trust Selected**;
   - **Trust Artifacts** ("Do you trust these signers?"): check the **PGP** row only if its fingerprint is
     `BBA987AAB8D738A0548DB03A88A1DE796ADEF15A` (the [signing key](#signing-key)), then click **Trust Selected**.
8. When DBeaver asks *Restart DBeaver to apply the software update?*, click **Restart Now**.
9. Run a query in a SQL editor: the **HTML Export** button appears in the result toolbar, next to *Export data*.
10. Set the paths of Python and the DBeaver Export generator ([Configure](#configure)).
11. Click **Verify configuration**.

### Install without network access

1. On a computer with Internet access, open https://monosabio.github.io/html-export-update-site/ and click
   **Download ZIP**.
2. Optionally, check the file: its SHA-256 must be the one shown on the page and in
   [downloads/SHA256SUMS](https://monosabio.github.io/html-export-update-site/downloads/SHA256SUMS). For example,
   `Get-FileHash <file>.zip` (Windows PowerShell) or `sha256sum <file>.zip` (Linux).
3. In DBeaver, choose **Help > Install New Software...**, click **Add...**, then **Archive...**, select the ZIP and click
   **Add**. Do not unzip it.
4. Continue from step 5 of [Install](#install): the same license and the same security questions, with the same
   fingerprint.

DBeaver does not look for updates in a ZIP. To update later, add the site URL as in
[Migrating from a ZIP installation](#migrating-from-a-zip-installation), or install the next ZIP the same way.

## Configure

Open **Window > Preferences > Editors > Data Editor > HTML Export**:

- **Python executable**: the full path, for example `C:\Program Files\Python313\python.exe` or `/usr/bin/python3`.
- **DBeaver Export engine folder**: the folder of the installed DBeaver Export 26.19.1 or 26.20.0 or 26.21.0 or 26.21.1 or 26.22.0 or 26.23.0 generator (or a later version signed by its author), which contains
  `formatear_html_dbeaver_v7.py` and `report/`.
- **Output folder for HTML reports**: an existing folder of yours.
- **Click on the HTML Export button**: *Export loaded rows* (default, no SQL) or *Export complete result* (always
  asks before running the query again; if the query cannot run again safely, it offers the loaded rows instead).
- **NULL cells in the report**: *Blank* (default, as DBeaver's own *Export data > HTML*) or *Text NULL*. This changes
  only what you see: the report's filters and totals treat NULL, empty text and the text NULL alike.
- Optionally, **Open the generated file automatically** and **Show a notification when finished**.

The first line of the page shows the installed HTML Export version and the DBeaver Export version it requires. The
report shows the SQL query above the table, with *Copy query*, as DBeaver's own HTML export does.

Click **Verify configuration**, then **Apply and Close**. The settings are kept when DBeaver restarts and when
HTML Export is updated.

## What the two export options do

- **Export loaded rows** (a click on the button, unless changed in the preferences): exports the rows DBeaver has already loaded, with the visible
  columns in their order. It never runs SQL again.
- **Export complete result** (the button's arrow): asks for confirmation, then **runs the result's query once
  more** and exports all of its rows. It accepts only a single read-only `SELECT` (or `WITH ... SELECT`) that it can
  verify; anything else is refused before anything runs. If the data changed so that the rows you already had are
  no longer the first rows of the new result, nothing is exported.
- Both options respect the same limits: at most **10,000 rows**, **256 columns**, **50,000 cells** and 2,000,000
  characters. Beyond a limit no report is written, not even a partial one.
- Re-running a query costs time on the database server and may be recorded in the database's audit or DBeaver's
  query history. Use *Export loaded rows* when that matters.

## Update

On Windows, if DBeaver is installed for all users, start it with **Run as administrator** for the update, as when
installing ([Install](#install)).

In DBeaver, **Help > Check for Updates** only looks for a new version of DBeaver itself; it does not update
extensions, and DBeaver does not check extensions on its own. To update HTML Export:

1. Choose **Help > Installation Information**, tab **Installed Software**.
2. Select **HTML Export for DBeaver Community** and click **Update...**.
3. When the newer version is listed, click **Next >**. If **Review Licenses** appears (the first time the Apache License 2.0
   is shown), accept it. Then click **Finish**.
4. Answer the security questions as when you installed it, then click **Restart Now**.

Your settings and your reports are not changed by an update. Older versions remain on this site: in
*Install New Software*, clear **Show only the latest versions of available software** and **Hide items that are
already installed** to see them.

## Migrating from a ZIP installation

If you installed an earlier HTML Export from a ZIP file (*Add > Archive*), DBeaver does not know this site yet, and
*Update...* would say *No updates found*. Do this once; there is no need to reinstall DBeaver or HTML Export:

1. Choose **Help > Install New Software...**, click **Add...**, enter **Name** `HTML Export` and **Location**
   `https://monosabio.github.io/html-export-update-site/`, then click **Add**.
2. When the list shows HTML Export, click **Cancel**. The site stays registered.
3. Choose **Help > Installation Information**, tab **Installed Software**, select HTML Export and click **Update...**.
4. Keep the new version checked, click **Next >**, accept the Apache License 2.0 on **Review Licenses**, click
   **Finish**, answer the security questions and click **Restart Now**.
5. Open **Window > Preferences > Editors > Data Editor > HTML Export**: your paths are still there. Click
   **Verify configuration**.

## Check the installed version

Choose **Help > Installation Information**, tab **Installed Software**. The row *HTML Export for DBeaver Community*
shows the version, for example `0.2.5.202611200208-5a52e82`. The [site page](https://monosabio.github.io/html-export-update-site/)
lists every published version with its ZIP and the ZIP's SHA-256.

## Uninstall

On Windows, if DBeaver is installed for all users, start it with **Run as administrator** to uninstall, as when
installing ([Install](#install)).

1. Choose **Help > Installation Information**, tab **Installed Software**.
2. Select **HTML Export for DBeaver Community** and click **Uninstall...**, then **Finish**.
3. Restart DBeaver.

DBeaver keeps working as before. Your reports and your settings are not deleted. To remove the update site too,
open **Window > Preferences > Install/Update > Available Software Sites** and remove *HTML Export*.

## Security questions

Installing over HTTPS guarantees that the files come unchanged from this site. It does not prove who published them,
so every version on this site is **signed with PGP**, and DBeaver asks before installing it:

- **Trust Authorities**: whether you trust content from `https://monosabio.github.io`.
- **Trust Artifacts**: *Do you trust these signers?*, with a **PGP** row that shows the key's fingerprint and name.
  Trust it only if the fingerprint is exactly the one below. DBeaver remembers the key (*Remember selected signers*),
  so later updates signed with it do not ask again.

If DBeaver shows *Do you trust unsigned content of unknown origin?* or a different fingerprint for HTML Export, click
**Cancel**: that is not a version published here.

**Never check "Always trust all content" or "Always trust all authorities"**: they turn these questions off for any
software from any site, now and in the future. The [site page](https://monosabio.github.io/html-export-update-site/)
also lists the SHA-256 of each published ZIP.

### Signing key

| | |
| --- | --- |
| Fingerprint | `BBA9 87AA B8D7 38A0 548D  B03A 88A1 DE79 6ADE F15A` |
| Without spaces | `BBA987AAB8D738A0548DB03A88A1DE796ADEF15A` |

DBeaver shows the fingerprint in lowercase without spaces, for example `bba987aab8d738a0548db03a88a1de796adef15a`.

## If the HTML Export button does not appear

1. Restart DBeaver once more.
2. Check **Help > Installation Information > Installed Software**. If HTML Export is not listed, install it again.
3. The button is in the toolbar of a **result** (SQL editor results or a table's data), not in the main toolbar.
4. DBeaver Community **26.2.5 or later** is required; in DBeaver 26.3 or later, HTML Export 0.9.0 or later is needed.
5. If DBeaver was started with `-clean` after installing, HTML Export may not load. Uninstall it, restart, and install
   it again.
6. If DBeaver cannot connect to the site, check **Window > Preferences > General > Network Connections** (proxy).
7. If HTML Export is listed in **Installed Software** but not in **Installation Details > Plug-ins**, or uninstalling it
   fails with *Unable to acquire application service*: DBeaver could not write to its program folder (Windows, DBeaver
   installed for all users without administrator rights). Close DBeaver, start it with **Run as administrator**,
   uninstall HTML Export, restart (again as administrator), install it again and click **Restart Now**. Then start
   DBeaver normally. An empty folder `C:\Program%20Files` left by those attempts can be deleted.

## If installing fails with *Error reading signed content*

Symptom: when installing or updating, DBeaver shows *An error occurred during the
org.eclipse.equinox.internal.p2.engine.phases.CheckTrust phase … Error reading signed content*, with a path such as
`…\DBeaverData\install-data\org.jkiss.dbeaver.product\features\local.quickhtml.export.feature_<version> (The system
cannot find the path specified)`.

Cause: DBeaver keeps the extensions of your user in that `install-data` folder, and its list `artifacts.xml` still
records that version of HTML Export while its folder is gone. It happened, for example, after installing a new DBeaver
with the `.exe` installer over the previous one. DBeaver believes it already has those files, does not download them,
and fails when it checks their signature. HTML Export itself is not damaged.

- **If the site offers a newer version than the one in the error**, install it: it uses other files and needs nothing
  else.
- **If it is the same version**, restore its files from the ZIP of that version, without administrator rights:

1. Close DBeaver.
2. On the [site page](https://monosabio.github.io/html-export-update-site/), click **Download ZIP**. The file name must
   carry the same version as the error, for example `html-export-p2-0.13.0.202612131549-f4bb18d.zip`.
3. In Windows PowerShell, set the version from the error and the downloaded ZIP, and look at the state (read only):

   ```powershell
   $v = '0.13.0.202612131549-f4bb18d'
   $zip = "$HOME\Downloads\html-export-p2-$v.zip"
   $p = "$env:APPDATA\DBeaverData\install-data\org.jkiss.dbeaver.product"
   Test-Path "$p\features\local.quickhtml.export.feature_$v", "$p\plugins\local.quickhtml.export_$v.jar"
   (Select-String -Path "$p\artifacts.xml" -SimpleMatch "id='local.quickhtml.export").Line.Trim()
   ```

   This is the problem if a `Test-Path` says `False` and the `<artifact …>` lines show that version. Otherwise,
   [report a problem](#report-a-problem).
4. Back up the folder:

   ```powershell
   Copy-Item -Recurse $p "$p-backup-$(Get-Date -Format yyyyMMdd-HHmmss)"
   ```

5. Check the ZIP: the result must be the SHA-256 shown on the page and in
   [downloads/SHA256SUMS](https://monosabio.github.io/html-export-update-site/downloads/SHA256SUMS).

   ```powershell
   (Get-FileHash $zip -Algorithm SHA256).Hash.ToLower()
   ```

6. Restore only what is missing, with the files of the ZIP unchanged:

   ```powershell
   Add-Type -AssemblyName System.IO.Compression.FileSystem
   $feature = "$p\features\local.quickhtml.export.feature_$v"
   $plugin = "$p\plugins\local.quickhtml.export_$v.jar"
   $z = [IO.Compression.ZipFile]::OpenRead($zip)
   try {
       $featureJar = $z.GetEntry("features/local.quickhtml.export.feature_$v.jar")
       $pluginJar = $z.GetEntry("plugins/local.quickhtml.export_$v.jar")
       if (-not $featureJar -or -not $pluginJar) { throw "This ZIP is not version $v" }
       if (-not (Test-Path $feature)) {
           $jar = "$env:TEMP\html-export-feature-$v.jar"
           [IO.Compression.ZipFileExtensions]::ExtractToFile($featureJar, $jar, $true)
           [IO.Compression.ZipFile]::ExtractToDirectory($jar, $feature)
           Remove-Item $jar
           "Restored $feature"
       }
       if (-not (Test-Path $plugin)) {
           New-Item -ItemType Directory -Force "$p\plugins" | Out-Null
           [IO.Compression.ZipFileExtensions]::ExtractToFile($pluginJar, $plugin)
           "Restored $plugin"
       }
   } finally {
       $z.Dispose()
   }
   ```

7. Start DBeaver and install HTML Export as in [Install](#install), with the same security questions. If it fails
   again, close DBeaver, restore the backup and [report a problem](#report-a-problem).

On Linux the folder is `~/.local/share/DBeaverData/install-data/org.jkiss.dbeaver.product`. With DBeaver installed
from the `.tar.gz` in a folder of your own, extensions stay inside that folder and not in `install-data`.

Do not edit `artifacts.xml`, do not delete the `install-data` folder (it holds the other extensions you installed) and
do not check *Always trust all content*.

## If Verify configuration or an export fails

HTML Export shows a technical code and a short explanation, never your data. The most common ones:

- **Python not found / not executable / incompatible**: point *Python executable* to a real Python 3.10+ executable.
- **Engine folder not found / engine file missing**: point *DBeaver Export engine folder* to the folder that contains
  `formatear_html_dbeaver_v7.py` and `report/`.
- **Engine file modified**: a generator file differs from versions 26.19.1 and 26.20.0 and 26.21.0 and 26.21.1 and 26.22.0 and 26.23.0, or the folder mixes files of
  both. Restore an unmodified copy of one version; on Windows,
  make sure Git did not convert line endings (`core.autocrlf`). Do not edit files to get around the check.
- **Engine signature invalid**: the engine's signed manifest (`dbx-engine.properties` and `dbx-engine.sig`) was
  changed or is not by the DBeaver Export author. Reinstall the engine from its Release without changing any file.
- **Engine needs a newer HTML Export**: that DBeaver Export version declares an engine contract or files this HTML
  Export does not support. Update HTML Export, or use an engine version it accepts.
- **Limit exceeded**: reduce the loaded rows or the visible columns.

## Report a problem

Open an issue in this repository. Please include:

- the HTML Export version (see [Check the installed version](#check-the-installed-version));
- your DBeaver version and operating system;
- the error code HTML Export showed, if any.

**Do not attach real data, reports or screenshots with confidential information.**

## License

HTML Export is licensed under the [Apache License 2.0](LICENSE) (see also [NOTICE](NOTICE)). Copyright 2026 Gaston
Wierny. It does not include DBeaver or the DBeaver Export generator. DBeaver is a trademark of its owner; HTML Export is
an independent project.

## Privacy

HTML Export runs locally. It sends no telemetry and makes no network calls; reports are written only to the folder
you choose.
