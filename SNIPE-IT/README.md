# Installing Snipe-IT on Windows Server (IIS Stack)

## Overview

I set out to deploy Snipe-IT, an open-source IT asset management platform, on a Windows Server instance using IIS instead of the more common Linux/Apache-Nginx route. Snipe-IT is a Laravel application, so under the hood this is really an exercise in getting PHP, Composer, and a MySQL-compatible database talking to IIS correctly — plus a handful of Windows-specific fixes that don't come up on Linux at all (DOS 8.3 path handling for backups, missing HTTP verbs on IIS, NTFS permissions for two separate IIS service accounts).

I'm documenting this the same way I documented the LAMP, LEMP, MERN, and MEAN stacks: numbered steps in the imperative for anything you can follow along and repeat, first-person notes wherever I hit something that wasn't in the official docs, or that behaved differently than expected.

**Stack:** Windows Server 2025, IIS, PHP 8.2+, MariaDB, Composer, Snipe-IT (Laravel 12)

---

## Prerequisites

Before you start, make sure you have:

- A Windows Server instance (2025) with administrator access
- A static IP or resolvable hostname for the server
- Internet access on the server for downloading PHP, Composer, and Snipe-IT

---

## Step 1: Install IIS and the CGI Role

1. Open **Server Manager** → **Add Roles and Features**.
2. On **Server Roles**, select **Web Server (IIS)** and accept the additional features it prompts for.
3. On **Role Services**, expand **Application Development** and check **CGI**.
4. Complete the wizard and let it install.

If you're running **Server Core** (no GUI), use PowerShell instead:
```powershell
Install-WindowsFeature Web-Server, Web-CGI -IncludeManagementTools
Get-WindowsFeature -Name Web-CGI
```

![Step 01 - IIS role installation](screenshots/windows-snipeit-01-iis-role-installed.png)

> I include CGI explicitly here because it's easy to miss — it's nested under Application Development, not listed as a top-level checkbox, and without it FastCGI (which PHP needs) won't be available at all. On Server 2025 this behaves the same as on 2019/2022; nothing about IIS/CGI changed here.

---

## Step 2: Install PHP

1. Download PHP (8.2–8.5, **Non-Thread-Safe / NTS** build) from [windows.php.net/download](https://windows.php.net/download/).
2. Install the **Visual C++ Redistributable for Visual Studio 2015–2022** first ([x64](https://aka.ms/vs/17/release/vc_redist.x64.exe) / [x86](https://aka.ms/vs/17/release/vc_redist.x86.exe)) — the VC16/VC17 PHP builds depend on it.
3. Extract the PHP zip to `C:\php`.
4. Copy `php.ini-production` to `php.ini` in that same folder.
5. Open `php.ini` and uncomment the following extensions:
   ```
   extension=curl
   extension=fileinfo
   extension=mbstring
   extension=openssl
   extension=pdo_mysql
   extension=mysqli
   extension=zip
   extension=gd
   extension=sodium
   extension=exif
   extension=ldap   ; only if you're using LDAP
   ```
6. Run `C:\php\php.exe -m` in cmd to view the PHP modules list.

![Step 02 - php.ini extensions enabled](screenshots/windows-snipeit-02-php-ini-extensions.png)

![Step 02-0 - php.ini extensions enabled](screenshots/windows-snipeit-02-0-php-ini-extensions.png)

> On earlier Windows Server versions I'd have installed **PHP Manager for IIS** here via the Web Platform Installer to avoid hand-editing `applicationHost.config`. That's no longer an option on Server 2025 — Microsoft retired the Web Platform Installer at the end of 2022, and the download link now just returns a discontinuation notice. So this build goes through the manual FastCGI handler mapping in Step 3 instead, which is a few more clicks but isn't actually harder.
>
> Two extensions worth a special note: `bcmath` didn't appear in `php.ini-production` on this build at all, and turned out to be compiled statically into `php.exe` — it showed up in the module list without ever needing an `extension=` line, so I left that line out entirely rather than have it throw a harmless-but-noisy "module could not be found" warning on every request. `gd`, on the other hand, genuinely needed its `extension=gd` line uncommented — Composer wouldn't proceed past `composer install` without it (`tecnickcom/tc-lib-barcode` requires it for barcode rendering).

---

## Step 3: Register PHP as a FastCGI Handler in IIS

1. Open **IIS Manager** → select the server node → **Handler Mappings**.
2. Click **Add Module Mapping**.
3. Fill in:
   ```
   Request path: *.php
   Module: FastCgiModule
   Executable: C:\php\php-cgi.exe
   Name: PHP via FastCGI
   ```
4. When prompted to create a FastCGI application, click **Yes**.

![Step 03 - PHP FastCGI handler mapping](screenshots/windows-snipeit-03-fastcgi-handler-mapping.png)

---

## Step 4: Install MariaDB

1. Download and install **MariaDB 12.3+** for Windows.
2. During setup, set a root password and note it down.
3. Once installed, open a command prompt and confirm the service is running:
   ```
   sc query MariaDB
   ```

![Step 04 - MariaDB service running](screenshots/windows-snipeit-04-mariadb-service-running.png)

---

## Step 5: Create the Database and User

1. Open the MariaDB/MySQL client:
   ```
   mysql -u root -p
   ```
2. Create a dedicated database and user (don't reuse `root` for the app):
   ```sql
   CREATE DATABASE snipeit;
   CREATE USER 'IT'@'localhost' IDENTIFIED BY 'your_strong_password';
   GRANT ALL PRIVILEGES ON snipeit.* TO 'IT'@'localhost';
   FLUSH PRIVILEGES;
   ```

![Step 05 - Snipe-IT database created](screenshots/windows-snipeit-05-database-created.png)

---

## Step 6: Install Composer and Git

1. Download and run **Composer-Setup.exe** from [getcomposer.org](https://getcomposer.org/download/), leaving Developer Mode unchecked, and browse to `C:\php\php.exe` when asked for the PHP executable.
2. Install **Git for Windows** from [git-scm.com](https://git-scm.com/downloads).

![Step 06 - Composer install confirmation](screenshots/windows-snipeit-06-composer-installed.png)

---

## Step 7: Download Snipe-IT

1. Open a command prompt (not PowerShell — Artisan and Composer sometimes get in an argument with PowerShell's quoting rules).
2. Clone the repository into your IIS web root:
   ```
   git clone https://github.com/snipe/snipe-it.git C:\inetpub\wwwroot\snipe-it
   cd C:\inetpub\wwwroot\snipe-it
   composer install --no-dev --prefer-source
   ```

![Step 07 - Snipe-IT cloned and dependencies installed](screenshots/windows-snipeit-07-composer-install-complete.png)

---

## Step 8: Configure the Environment File

1. Copy `.env.example` to `.env` in the Snipe-IT root.
2. Open `.env` in **Notepad++** (not Notepad — it can silently convert straight quotes into curly quotes, which breaks Laravel's config parser) and set:
   ```
   APP_URL=http://assets.portal.local
   DB_HOST=127.0.0.1
   DB_DATABASE=snipeit
   DB_USERNAME=IT
   DB_PASSWORD=your_strong_password
   ```
3. Set `DB_DUMP_PATH` to the **DOS 8.3 short path** of your MariaDB `bin` folder (this is required for backups to work later):
   ```
   cmd /c for %A in ("C:\Program Files\MariaDB 12.3\bin") do @echo %~sA
   ```
   Take the output (something like `C:\Progra~1\MariaDB~1\bin`) and double the backslashes in `.env`:
   ```
   DB_DUMP_PATH=C:\\Progra~1\\MariaDB~1\\bin
   ```
4. Generate the application key:
   ```
   php artisan key:generate
   ```

![Step 08 - .env configured](screenshots/windows-snipeit-08-env-configured.png)

> This `DB_DUMP_PATH` step is the one I'd have skipped entirely if I hadn't read ahead — it doesn't affect day-to-day use of Snipe-IT at all, only `/admin/backup` and `php artisan snipeit:backup`, so it's the kind of thing that looks fine for weeks and then fails silently the first time someone tries to take a backup.

---

## Step 9: Create the IIS Website

1. Open **IIS Manager** → right-click **Sites** → **Add Website**.
2. Fill in:
   ```
   Site name: Snipe IT
   Physical path: C:\inetpub\wwwroot\snipe-it\public
   Binding type: http
   IP address: All Unassigned (or a specific IP)
   Port: 80
   Host name: assets.portal.local
   ```
3. Click **OK**.

![Step 09 - IIS site created](screenshots/windows-snipeit-09-iis-site-created.png)

> Snipe-IT ships its own `web.config` with the rewrite rules already defined, so unlike older guides you may find online, there's no need to manually convert an `.htaccess` file for IIS.

---

## Step 10: Enable Additional HTTP Verbs

IIS doesn't allow `DELETE`, `PUT`, or `PATCH` by default, which Snipe-IT's API and frontend both rely on.

1. Select your site in **IIS Manager** → open **Handler Mappings**.
2. Open each PHP mapping (there may be more than one).
3. Click **Request Restrictions** → **Verbs** tab.
4. Add `DELETE,PUT,PATCH` so the field reads:
   ```
   GET,HEAD,POST,DELETE,PUT,PATCH
   ```
5. Save, and repeat for every PHP mapping listed.

![Step 10 - Handler mapping verbs updated](screenshots/windows-snipeit-10-handler-mapping-verbs.png)

> If IIS complains about the Executable field when saving, wrap the path in double quotes (e.g. `"C:\php\php-cgi.exe"`) and confirm **Yes** on the FastCGI application prompt that follows.

---

## Step 11: Set NTFS Permissions

IIS runs under two separate accounts, and both need full control over the folders Snipe-IT writes to:

| Directory | Reason |
|---|---|
| `C:\inetpub\wwwroot\snipe-it\bootstrap\cache` | Framework cache files |
| `C:\inetpub\wwwroot\snipe-it\public\uploads` | Uploaded asset and category images |
| `C:\inetpub\wwwroot\snipe-it\storage` | Uploaded files, backups, OAuth keys, app logs |
| `C:\Windows\temp` | Required for backups and file uploads |

For each directory:

1. Right-click the **parent** folder → **Properties** → **Security** tab → **Edit**.
2. Click **Add**, set location to the local machine, and type `IUSR` in the object name box.
3. Click **OK**, then give `IUSR` **Full Control**.
4. Click **OK** twice.
5. Repeat the entire process for `IIS_IUSRS`.

![Step 11 - NTFS permissions for IUSR and IIS_IUSRS](screenshots/windows-snipeit-11-ntfs-permissions.png)

> I initially set permissions for `IUSR` only and got a "permission denied" error the first time I uploaded a logo, since IIS_IUSRS turned out to be the account actually handling the write in this configuration. Both accounts need to be set on all four directories — it's not an either/or.

---

## Step 12: Run Migrations and Finish Setup

1. From a command prompt:
   ```
   cd C:\inetpub\wwwroot\snipe-it
   php artisan migrate
   ```
2. Visit your site's URL in a browser and complete the setup wizard (creating the first admin account).

![Step 12 - Snipe-IT setup wizard complete](screenshots/windows-snipeit-12-setup-wizard-complete.png)

---

## Troubleshooting Notes

I'm keeping this section in first person since these are the specific issues I hit, not universal steps.

- **"openssl.cnf is missing/invalid"** — this came up when testing SAML integration. On Windows, PHP looks for `openssl.cnf` via the `OPENSSL_CONF` environment variable first, then `SSLEAY_CONF`, then a compiled-in default path (commonly `C:\Program Files\Common Files\SSL\openssl.cnf`). Setting `OPENSSL_CONF` as a system environment variable pointing at the actual file location resolved it.
- **Backups failing silently** — traced back to `DB_DUMP_PATH` not being in DOS 8.3 format. Any space in the path (e.g. `C:\Program Files\MariaDB\bin`) breaks `mysqldump.exe` invocation from Laravel; the short-path trick in Step 8 is the fix.
- **WebP images not displaying** — IIS doesn't have a MIME type registered for `.webp` out of the box. Needed to add it manually under the site's MIME Types settings.
- **PHP Manager for IIS unavailable** — the Web Platform Installer, which used to be the easy way to install it, was retired by Microsoft at the end of 2022. On Server 2025 the FastCGI handler mapping has to be done manually through IIS Manager (Step 3), which is what this doc does by default.
- **Only one site loads after upgrading to PHP 8.5** — there's an [open PHP bug](https://github.com/php/php-src/issues/20573) where PHP 8.5 on IIS only spins up a single FastCGI instance instead of a pool, so the first site you open works but others start throwing HTTP 500 until IIS is restarted. If you hit this, either stay on PHP 8.4 for now or try changing the application pool identity from `NetworkService` to `ApplicationPoolIdentity`, which has worked as a workaround for others.
- **Composer failing with `ext-gd` missing** — `tecnickcom/tc-lib-barcode` (a Snipe-IT dependency used for barcode generation) requires the `gd` extension. It's not enabled by default in `php.ini-production`; uncommenting `extension=gd` and confirming it loads via `php -m` before re-running `composer install` resolved it.
- **`vendor/autoload.php` not found when running Artisan** — this just means `composer install` hasn't completed successfully yet. Running any `php artisan` command (including `key:generate` or `migrate`) before Composer has finished installing dependencies will fail with this error; run `composer install --no-dev --prefer-source` again and resolve whatever it's complaining about first.

---

## Result

Snipe-IT is now running under IIS, backed by MariaDB, with backups, file uploads, and the API's non-GET/POST verbs all functioning. Compared to the LAMP/LEMP builds, the extra friction on Windows was almost entirely in permissions (two accounts instead of one owning user) and path handling (DOS 8.3 short paths for backup tooling) rather than anything to do with Snipe-IT itself.
