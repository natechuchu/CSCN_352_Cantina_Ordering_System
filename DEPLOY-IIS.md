# Deploying Cantina Orders to IIS on ORRR-W2025

The app is a single ASP.NET Core site. IIS hosts it, the pages and the API come from the same address, and the orders are stored in one SQLite file on the server.

This guide starts from the **raw source code** downloaded from GitHub. You install the .NET 10 SDK on the server, build (publish) the app there straight into the IIS site folder, then set up IIS.

| Setting | Value |
|---|---|
| Server | `ORRR-W2025` |
| Source code folder | `C:\Source\CSCN_352_Cantina_Ordering_System-main` |
| Site folder (published app) | `C:\inetpub\CantinaOrders` |
| Database file | `C:\inetpub\CantinaOrders\App_Data\cantina.db` (created on first start) |
| IIS site name | `CantinaOrders` |
| Application pool | `CantinaOrders` (No Managed Code) |
| Port | `8080` |
| Address from workstations | `http://ORRR-W2025:8080` |

Port 8080 keeps the Default Web Site on port 80 untouched. If you'd rather use port 80, stop the Default Web Site and use 80 everywhere this guide says 8080.

**Requirements:**
- Run all commands in **PowerShell as Administrator**. Each IIS step also gives the IIS Manager (GUI) route, which is better for screenshots.
- The server needs **internet access** during setup. It downloads the installers, the source code, and the SQLite package the build pulls from NuGet, the .NET package library.

---

## Part A: Install the software (one time)

You need three things:

| Software | What it's for |
|---|---|
| **IIS** | The web server |
| **.NET 10 SDK** | Builds the source code into a runnable app (`dotnet publish`) |
| **ASP.NET Core 10 Hosting Bundle** | Adds the .NET 10 runtime and the **ASP.NET Core Module**, which is how IIS runs the app. The SDK doesn't include this module, so you need both. |

Install them in this order. The Hosting Bundle must come **after** IIS.

### A1. Install the IIS role

**GUI:** Server Manager → Manage → Add Roles and Features → Server Roles → **Web Server (IIS)** → keep the default role services → Install.

**PowerShell:**

```powershell
Install-WindowsFeature Web-Server -IncludeManagementTools
```

Check it: browse to `http://localhost` on the server. You should see the blue IIS welcome page.

### A2. Install the .NET 10 SDK

1. In a browser on the server, go to <https://dotnet.microsoft.com/download/dotnet/10.0>.
2. In the **SDK 10.0.x** column, under **Windows**, click **x64** next to "Installers". This downloads `dotnet-sdk-10.0.x-win-x64.exe`.
3. Run it, accept the license, and click **Install**. It takes a minute or two and needs no restart.
4. **Close PowerShell and open a new one as Administrator**, so it picks up the new `dotnet` command.
5. Check it:

   ```powershell
   dotnet --list-sdks    # should show 10.0.x [C:\Program Files\dotnet\sdk]
   ```

**Shortcut:** if `winget` works on your server, this one command replaces steps 1–3:

```powershell
winget install --id Microsoft.DotNet.SDK.10 --exact --source winget
```

### A3. Install the ASP.NET Core 10 Hosting Bundle

1. On the same download page, in the **ASP.NET Core Runtime 10.0.x** column, under **Windows**, click **Hosting Bundle**. This downloads `dotnet-hosting-10.0.x-win.exe`.
2. Run it and click **Install**.
3. Restart IIS so it loads the new module:

   ```powershell
   net stop was /y
   net start w3svc
   ```

4. Check it:

   ```powershell
   Get-WebGlobalModule -Name AspNetCoreModuleV2    # should list the module and its DLL path
   ```

> If you installed the Hosting Bundle before IIS, run the bundle installer again and choose **Repair**.

---

## Part B: Get the source code and publish it

### B1. Download the source code

1. In a browser on the server, open the GitHub repo and click **Code → Download ZIP**. This gives you `CSCN_352_Cantina_Ordering_System-main.zip`. If the repo is private, sign in to GitHub first.
2. Unzip it into `C:\Source`. Run this from the folder where the zip was saved, usually `Downloads`:

   ```powershell
   Unblock-File .\CSCN_352_Cantina_Ordering_System-main.zip     # it came from the internet
   Expand-Archive .\CSCN_352_Cantina_Ordering_System-main.zip -DestinationPath C:\Source -Force
   ```

3. Check that the project file is where the next step expects it:

   ```powershell
   Test-Path C:\Source\CSCN_352_Cantina_Ordering_System-main\CantinaOrders\CantinaOrders.csproj    # True
   ```

**If Git is installed:** you can clone instead of downloading the zip, then use `C:\Source\CSCN_352_Cantina_Ordering_System` (no `-main`) as the source folder in the rest of this guide.

```powershell
git clone https://github.com/natechuchu/CSCN_352_Cantina_Ordering_System.git C:\Source\CSCN_352_Cantina_Ordering_System
```

If the download includes a `publish` folder, ignore it. The next step builds a fresh copy from the source.

> **Keep the source in a short folder like `C:\Source`.** The build creates files deep inside the project folder. Under a long path such as `C:\Users\<name>\Downloads\...\`, they can pass Windows' 260-character limit and the publish fails with `MSB3030`.

### B2. Publish the app into the site folder

"Publishing" turns the source code into the files IIS runs. It:

- downloads the SQLite package from NuGet
- compiles the C# code into `CantinaOrders.dll` and `CantinaOrders.exe`
- generates `web.config`, which tells IIS to hand requests to the ASP.NET Core Module
- copies the web pages (`wwwroot`)

Without this step, IIS has nothing it can run.

```powershell
cd C:\Source\CSCN_352_Cantina_Ordering_System-main
dotnet publish CantinaOrders -c Release -r win-x64 --self-contained false -o C:\inetpub\CantinaOrders
```

| Option | Meaning |
|---|---|
| `CantinaOrders` | The project folder to build |
| `-c Release` | An optimized build, not a debug build |
| `-r win-x64` | Build for 64-bit Windows only, which leaves out the SQLite files for other operating systems |
| `--self-contained false` | Use the .NET runtime installed by the Hosting Bundle instead of bundling a copy |
| `-o C:\inetpub\CantinaOrders` | Put the result straight into the IIS site folder (created if missing) |

The first run takes a minute while it downloads packages. It should end with:

```text
CantinaOrders -> C:\inetpub\CantinaOrders\
```

### B3. Check the output and create App_Data

```powershell
New-Item -ItemType Directory -Force C:\inetpub\CantinaOrders\App_Data | Out-Null
Get-ChildItem C:\inetpub\CantinaOrders
```

You should see `web.config`, `CantinaOrders.dll`, `CantinaOrders.exe`, `e_sqlite3.dll`, a `wwwroot` folder, and the empty `App_Data` folder. The app creates the database inside `App_Data` the first time it runs.

---

## Part C: Create the site in IIS

### C1. Create the application pool

**GUI:** IIS Manager → *ORRR-W2025* → **Application Pools** → Add Application Pool:

- Name: `CantinaOrders`
- .NET CLR version: **No Managed Code**
- Managed pipeline mode: Integrated

**PowerShell:**

```powershell
Import-Module WebAdministration
New-WebAppPool -Name CantinaOrders
Set-ItemProperty IIS:\AppPools\CantinaOrders -Name managedRuntimeVersion -Value ''
```

"No Managed Code" is correct here. ASP.NET Core runs through the ASP.NET Core Module, not the old .NET Framework CLR.

### C2. Create the website

**GUI:** IIS Manager → **Sites** → Add Website:

- Site name: `CantinaOrders`
- Application pool: **Select…** → `CantinaOrders`
- Physical path: `C:\inetpub\CantinaOrders`
- Binding: http, All Unassigned, port **8080**, host name blank

**PowerShell:**

```powershell
New-Website -Name CantinaOrders -Port 8080 -PhysicalPath C:\inetpub\CantinaOrders -ApplicationPool CantinaOrders
```

### C3. Give the app pool NTFS permissions

The site runs as the virtual account **`IIS AppPool\CantinaOrders`**. That account exists only after step C1.

| Folder | Permission | Why |
|---|---|---|
| `C:\inetpub\CantinaOrders` | Read & execute | Load the app and serve the pages |
| `C:\inetpub\CantinaOrders\App_Data` | **Modify** | SQLite writes the database plus its `-wal` and `-shm` side files here |

Grant write access on `App_Data` only, not the whole site. If the app were ever compromised, it couldn't rewrite its own code. The app pool needs no access to `C:\Source`. Only you use that folder, to build.

**GUI:** right-click the folder → Properties → Security → Edit → Add → click **Locations…** and choose the **server itself (ORRR-W2025)**, not the ORRR domain. Type `IIS AppPool\CantinaOrders`, click Check Names, then OK, and tick the permission.

**PowerShell:**

```powershell
icacls "C:\inetpub\CantinaOrders" /grant "IIS AppPool\CantinaOrders:(OI)(CI)RX"
icacls "C:\inetpub\CantinaOrders\App_Data" /grant "IIS AppPool\CantinaOrders:(OI)(CI)M"
icacls "C:\inetpub\CantinaOrders\App_Data"   # check: the account should show (M)
```

### C4. Open the firewall port

**GUI:** Windows Defender Firewall with Advanced Security → Inbound Rules → New Rule → Port → TCP **8080** → Allow → profiles **Domain** and **Private** → name it `Cantina Orders (TCP 8080)`.

**PowerShell:**

```powershell
New-NetFirewallRule -DisplayName 'Cantina Orders (TCP 8080)' -Direction Inbound -Protocol TCP -LocalPort 8080 -Action Allow -Profile Domain,Private
Get-NetConnectionProfile    # the lab network should show DomainAuthenticated
```

---

## Part D: Test it

### D1. On the server

```powershell
Invoke-RestMethod http://localhost:8080/api/menu | Format-Table    # 10 menu items
Test-Path C:\inetpub\CantinaOrders\App_Data\cantina.db             # True after the first request
```

Then browse to `http://localhost:8080`. You should see the floor plan with a green **Live** badge.

### D2. From a workstation

```powershell
Test-NetConnection ORRR-W2025 -Port 8080    # TcpTestSucceeded : True
```

Browse to `http://ORRR-W2025:8080`. If the name doesn't resolve, which is common on the Linux workstation, use the server's full DNS name or its IP address from `ipconfig`.

```bash
curl http://ORRR-W2025:8080/api/menu
```

### D3. View and add data from two devices (the assignment demo)

Open the site on two machines at once, for example the Windows workstation and the Linux workstation. Sign each one in as a different user if you can, such as WaiterBot002 and WaiterBot003.

| # | Device | Action | Expected |
|---|---|---|---|
| 1 | Workstation A | Order page → Table 4 → add 2× Blue Milk and 1× Bantha Burger | Ticket shows a ξ23.00 subtotal |
| 2 | Workstation B | Floor page, no refresh | Within 5 seconds Table 4 turns amber with ξ23.00. Click it to see the items |
| 3 | Workstation B | Add Items → add 1× Corellian Ale | Subtotal ξ30.00 |
| 4 | Workstation A | Watch the ticket | Updates to ξ30.00 within 5 seconds |
| 5 | Workstation A | Close order | Table 4 goes back to cyan on both screens |
| 6 | Workstation B | History page | Order listed with its items and ξ30.00 |

**Screenshots to capture:**

- [ ] Server Manager or `Get-WindowsFeature Web-Server` showing IIS installed
- [ ] `dotnet --list-sdks` showing the .NET 10 SDK
- [ ] `Get-WebGlobalModule -Name AspNetCoreModuleV2` (Hosting Bundle installed)
- [ ] The `dotnet publish` command and its `CantinaOrders -> C:\inetpub\CantinaOrders\` line
- [ ] IIS Manager: the `CantinaOrders` app pool set to No Managed Code
- [ ] IIS Manager: the `CantinaOrders` site with its port 8080 binding
- [ ] `icacls` output for `App_Data` showing `IIS AppPool\CantinaOrders:(M)`
- [ ] The firewall rule
- [ ] Each step of the D3 demo, with the machine's name visible (run `hostname` in a window beside the browser)

---

## Part E: Updating the app later

1. Get the new source code: download and unzip it again as in B1, or run `git pull` in the clone.
2. Stop the app pool, publish over the old copy, and start the pool again. While the site runs, IIS holds `CantinaOrders.dll` open, so the publish fails unless the pool is stopped.

   ```powershell
   Import-Module WebAdministration
   Stop-WebAppPool CantinaOrders
   while ((Get-WebAppPoolState CantinaOrders).Value -ne 'Stopped') { Start-Sleep -Seconds 1 }

   cd C:\Source\CSCN_352_Cantina_Ordering_System-main
   dotnet publish CantinaOrders -c Release -r win-x64 --self-contained false -o C:\inetpub\CantinaOrders

   Start-WebAppPool CantinaOrders
   ```

3. On each workstation, press **Ctrl+F5** so the browser picks up the new pages.

Publishing never touches `App_Data`, so every order is kept. **Don't delete the site folder before publishing.** That would delete the database.

**Back up the orders:** stop the pool, copy `App_Data\cantina.db*` somewhere safe, then start the pool.

**Start with an empty database:** stop the pool, delete `App_Data\cantina.db*`, then start the pool. The menu is added again automatically.

---

## Troubleshooting

### Installing and publishing

| What you see | Likely cause | Fix |
|---|---|---|
| `dotnet : The term 'dotnet' is not recognized` | The SDK isn't installed, or PowerShell was open during the install | Finish A2, then open a **new** PowerShell window |
| `NETSDK1045: The current .NET SDK does not support targeting .NET 10.0` | An older SDK is installed, not 10 | Install the **.NET 10** SDK (A2). Check with `dotnet --list-sdks` |
| `MSB1009: Project file does not exist` | `dotnet publish` was run from the wrong folder | `cd` into the folder that contains the `CantinaOrders` subfolder (B1 step 3) |
| `NU1301: Unable to load the service index for source https://api.nuget.org/...` | The server can't reach NuGet to download the SQLite package | Check internet or proxy access from the server. If it has none, publish on another machine and copy that output folder to `C:\inetpub\CantinaOrders` |
| `MSB3030: Could not copy the file "...\obj\Release\...\compressed\publish\...br" because it was not found` | The source folder's path is too long (over 260 characters) | Move the source to a short folder such as `C:\Source` and publish again |
| `MSB3027` / `The process cannot access the file ... because it is being used by another process` | The site is running and holds the DLL open | Stop the app pool first (Part E), then publish again |

### Running the site

| What you see | Likely cause | Fix |
|---|---|---|
| **HTTP Error 500.19** (configuration data is invalid) | The ASP.NET Core Module isn't installed | Install or repair the Hosting Bundle (A3), then restart IIS |
| **500.31** Failed to locate ASP.NET Core framework | The .NET 10 runtime is missing | Install the **.NET 10** Hosting Bundle (A3) |
| **500.30** In-process start failure | The app crashed while starting, usually because it couldn't create `App_Data` or the database | Check that `App_Data` exists (B3) and the C3 permissions. See "Find the real error" below |
| **503** Service Unavailable | The app pool is stopped | IIS Manager → Application Pools → start `CantinaOrders`. Event Viewer → System says why it stopped |
| **403** or **404** on the home page | IIS is pointed at the source code, not the published app | The site's physical path must be `C:\inetpub\CantinaOrders`, the folder that contains `web.config` |
| Pages load, but adding an item shows "Request failed (500)" | The app can read but not write `App_Data` | `icacls ...\App_Data /grant "IIS AppPool\CantinaOrders:(OI)(CI)M"` |
| Works on the server but not from a workstation | Firewall or name resolution | `Test-NetConnection ORRR-W2025 -Port 8080`. Check the C4 rule. Try the IP address |
| Live badge says "Offline · retrying" | The browser can't reach the API | Same checks as above. Confirm `http://ORRR-W2025:8080/api/menu` returns data |
| Old pages after an update | Browser cache | Ctrl+F5 |
| Headings aren't in the futuristic font | No internet access for Google Fonts | Cosmetic only. The pages fall back to Segoe UI |

**Find the real error.** Open Event Viewer → Windows Logs → **Application** and look for source **IIS AspNetCore Module V2**. For more detail, turn on the app's own log for a short time:

1. Create `C:\inetpub\CantinaOrders\logs`, and grant the app pool Modify on it the same way as `App_Data`.
2. In `C:\inetpub\CantinaOrders\web.config`, change `stdoutLogEnabled="false"` to `"true"`.
3. Reload the page and read the newest `logs\stdout_*.log`.
4. Set it back to `"false"` when you're done. The logs grow without limit, and the next publish resets this setting anyway.
