# WordPress on Windows Server with IIS

This guide installs WordPress on one Windows Server. Internet Information Services (IIS) serves the site, PHP runs through FastCGI, and MySQL stores the content.

<div class="flow" role="img" aria-label="Request path: the browser connects to IIS, IIS sends PHP requests through FastCGI to php-cgi.exe, PHP runs WordPress, and WordPress reads and writes the MySQL database.">
<div class="flow__node"><b>Browser</b><span>HTTP or HTTPS</span></div>
<div class="flow__link"></div>
<div class="flow__node flow__node--key"><b>IIS</b><span>Site: WordPress</span></div>
<div class="flow__link"></div>
<div class="flow__node flow__node--key"><b>PHP</b><span>FastCGI, php-cgi.exe</span></div>
<div class="flow__link"></div>
<div class="flow__node"><b>WordPress</b><span>Site files and code</span></div>
<div class="flow__link"></div>
<div class="flow__node flow__node--key"><b>MySQL</b><span>Local, port 3306</span></div>
</div>

!!! info "Status of this project"
    Parts 1 to 6 record the original build from March 2025, with its screenshots and with [these corrections](#changes-from-the-original-build). That build stopped after the first `php.ini` changes. Parts 7 to 12 complete the procedure from vendor documentation. They were not part of the original build, so they have no screenshots.

    Select a screenshot to enlarge it.

## 1. Prerequisites

You need a Windows Server with the desktop experience, an administrator account, and an internet connection. Download these four packages before you start.

| Package | Version in this build | Download |
| --- | --- | --- |
| WordPress | 6.7.2 | [wordpress.org/download](https://wordpress.org/download/) |
| MySQL Installer | 8.0.41 | [dev.mysql.com/downloads/installer](https://dev.mysql.com/downloads/installer/) |
| PHP, x64 Non Thread Safe, Zip | 8.4.4 | [php.net/downloads](https://www.php.net/downloads.php) |
| Visual C++ Redistributable, x64 | 14.42.34438.0 | [Microsoft Learn](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170) |

!!! warning "Use supported versions for a new build"
    MySQL 8.0 reached end of life in April 2026. WordPress now recommends PHP 8.3 or later, and MySQL 8.4 or later or MariaDB 10.11 or later. MySQL 8.4 does not use MySQL Installer. It uses an MSI package with MySQL Configurator, so the windows in part 4 will look different.

??? note "Screenshots of the download pages"
    <figure markdown="span">
    ![WordPress download page with the Download WordPress 6.7.2 button](../assets/images/wordpress/01-wordpress-download.png){ loading=lazy }
    <figcaption>WordPress: select the download button.</figcaption>
    </figure>

    <figure markdown="span">
    ![MySQL Installer 8.0.41 download page with a web installer and a full installer](../assets/images/wordpress/02-mysql-installer-download.png){ loading=lazy }
    <figcaption>MySQL: the 352.2 MB package contains all the products. The 2.1 MB package downloads them during the installation.</figcaption>
    </figure>

    <figure markdown="span">
    ![PHP 8.4.4 download page with the VS17 x64 Non Thread Safe Zip link](../assets/images/wordpress/03-php-nts-download.png){ loading=lazy }
    <figcaption>PHP: select the Zip file under "x64 Non Thread Safe". IIS with FastCGI uses the Non Thread Safe build.</figcaption>
    </figure>

    <figure markdown="span">
    ![Table of Visual C++ Redistributable downloads for ARM64, X86, and X64](../assets/images/wordpress/04-vc-redist-download.png){ loading=lazy }
    <figcaption>Visual C++ Redistributable: select the X64 link, because the PHP build is x64.</figcaption>
    </figure>

## 2. Install IIS

1. Open **Server Manager**.

    <figure markdown="span">
    ![Server Manager dashboard on the new server](../assets/images/wordpress/05-server-manager.png){ loading=lazy }
    <figcaption>The Server Manager dashboard before the IIS role is installed.</figcaption>
    </figure>

2. Select **Manage**, then **Add Roles and Features**.

    <figure markdown="span">
    ![Manage menu open in Server Manager with Add Roles and Features at the top](../assets/images/wordpress/06-manage-menu.png){ loading=lazy }
    <figcaption>The Manage menu is at the top right of Server Manager.</figcaption>
    </figure>

3. On **Before you begin**, select **Next**.

    <figure markdown="span">
    ![Before you begin page of the Add Roles and Features Wizard](../assets/images/wordpress/07-before-you-begin.png){ loading=lazy }
    <figcaption>Make sure that the server has a strong administrator password, a static IP address, and current updates.</figcaption>
    </figure>

4. On **Installation Type**, keep **Role-based or feature-based installation** and select **Next**.

    <figure markdown="span">
    ![Installation type page with Role-based or feature-based installation selected](../assets/images/wordpress/08-installation-type.png){ loading=lazy }
    <figcaption>Role-based installation configures one server.</figcaption>
    </figure>

5. On **Server Selection**, select the local server and select **Next**.
6. On **Server Roles**, select **Web Server (IIS)**. Select **Add Features** in the window that opens, then select **Next**.

    <figure markdown="span">
    ![Server roles list that contains Web Server (IIS)](../assets/images/wordpress/09-server-roles.png){ loading=lazy }
    <figcaption>Web Server (IIS) is near the bottom of the list.</figcaption>
    </figure>

7. On **Features** and on **Web Server Role (IIS)**, select **Next**.
8. On **Role Services**, keep the default selections and add the services in this table.

    | Role service | Necessary for WordPress | Purpose |
    | --- | --- | --- |
    | CGI | **Yes** | Supplies the FastCGI module that runs PHP |
    | Custom Logging, Logging Tools | No | More options for log analysis |
    | IIS Management Scripts and Tools | No | Management from the command line |
    | ASP.NET 4.8 | No | Only for .NET applications on the same server |
    | FTP Service | No | File transfer to the server |
    | IIS 6 Management Compatibility | No | Only for older management scripts |

    !!! tip "Install only what you use"
        The original build included all these services. WordPress needs only CGI. Each additional service, FTP in particular, gives an attacker more to work with.

9. Select **Next**. On **Confirmation**, select **Install**.

    <figure markdown="span">
    ![Confirmation page that lists the selected IIS role services](../assets/images/wordpress/10-confirm-install.png){ loading=lazy }
    <figcaption>Compare the list with your selections before you install.</figcaption>
    </figure>

10. When the installation is complete, open Microsoft Edge and go to `http://localhost`. The IIS welcome page opens.

    <figure markdown="span">
    ![IIS welcome page open at localhost in Microsoft Edge](../assets/images/wordpress/11-iis-default-page.png){ loading=lazy }
    <figcaption>This page confirms that IIS operates.</figcaption>
    </figure>

## 3. Install the Visual C++ Redistributable

PHP for Windows and MySQL need this runtime. Install it before you install them.

1. Run `vc_redist.x64.exe`.
2. Accept the license terms and select **Install**.
3. Restart the server if the installer tells you to.

## 4. Install MySQL

1. Run the MySQL Installer. Select **Custom**, then **Next**.

    <figure markdown="span">
    ![MySQL Installer setup type page with Custom selected](../assets/images/wordpress/12-mysql-setup-type.png){ loading=lazy }
    <figcaption>Custom installs only the products that you select.</figcaption>
    </figure>

2. Select **MySQL Server** and move it to the right column with the arrow. Do the same for **MySQL Workbench**.

    <figure markdown="span">
    ![MySQL Server 8.0.41 and MySQL Workbench 8.0.41 in the Products To Be Installed column](../assets/images/wordpress/13-mysql-select-products.png){ loading=lazy }
    <figcaption>The two products are ready to install.</figcaption>
    </figure>

3. Select **Next**, then **Execute**. When the installation is complete, select **Next** until **Type and Networking** opens.
4. Set **Config Type** to **Server Computer**. Clear **Open Windows Firewall ports for network access**, then select **Next**.

    <figure markdown="span">
    ![Type and Networking page with Server Computer selected and the firewall option still selected](../assets/images/wordpress/14-mysql-type-and-networking.png){ loading=lazy }
    <figcaption>The screenshot shows the default firewall selection. Clear it, because WordPress connects to MySQL on the same server.</figcaption>
    </figure>

5. On **Authentication Method**, keep the recommended option and select **Next**.
6. On **Accounts and Roles**, set a strong root password. Keep it in a password manager.

    <figure markdown="span">
    ![Accounts and Roles page with empty root password fields](../assets/images/wordpress/15-mysql-accounts-and-roles.png){ loading=lazy }
    <figcaption>Part 5 creates a separate account for WordPress.</figcaption>
    </figure>

7. Select **Next** until **Apply Configuration** opens, then select **Execute**.
8. Select **Finish**, then **Next**, then **Finish**. MySQL Workbench starts.

## 5. Create the WordPress database

### Create the schema

1. In MySQL Workbench, select the local instance.

    <figure markdown="span">
    ![MySQL Workbench home page with the Local instance MySQL80 connection](../assets/images/wordpress/16-workbench-home.png){ loading=lazy }
    <figcaption>The local connection uses port 3306.</figcaption>
    </figure>

2. Enter the root password.

    <figure markdown="span">
    ![Connect to MySQL Server window that asks for the root password](../assets/images/wordpress/17-workbench-password.png){ loading=lazy }
    <figcaption>Use the password from part 4.</figcaption>
    </figure>

3. Select **Create a new schema** ![Icon of a database cylinder with a plus sign](../assets/images/wordpress/18-create-schema-icon.png){ .ui-icon .off-glb } in the toolbar.
4. Set the name to `wordpress`. Set the character set to `utf8mb4`, then select **Apply**.
5. In **Apply SQL Script to Database**, select **Apply**, then **Finish**.

### Create the database account

!!! warning "Do not use root for WordPress"
    The original build gave WordPress the root account, and the screenshots show it. Root controls every database on the server. If an attacker gets the password from `wp-config.php`, a separate account limits the damage to one schema.

1. In the **Management** section, select **Users and Privileges**.

    <figure markdown="span">
    ![Management menu in MySQL Workbench with Users and Privileges](../assets/images/wordpress/19-management-menu.png){ loading=lazy }
    <figcaption>If you do not see this menu, select the Administration tab in the left panel.</figcaption>
    </figure>

2. Select **Add Account**. On the **Login** tab, set these values, then select **Apply**.

    | Field | Value |
    | --- | --- |
    | Login Name | `wp_user` |
    | Limit to Hosts Matching | `localhost` |
    | Password | A strong, unique password |

3. Select `wp_user` in the list, then open the **Schema Privileges** tab.

    <figure markdown="span">
    ![Schema Privileges tab with no entries](../assets/images/wordpress/20-schema-privileges-empty.png){ loading=lazy }
    <figcaption>The original build selected root here. Select wp_user.</figcaption>
    </figure>

4. Select **Add Entry**. Select **Selected schema**, select `wordpress`, then select **OK**.

    <figure markdown="span">
    ![New Schema Privilege Definition window with the wordpress schema selected](../assets/images/wordpress/21-select-schema.png){ loading=lazy }
    <figcaption>The privileges apply to this schema only.</figcaption>
    </figure>

5. Select **Select "ALL"**, then **Apply**. Keep **GRANT OPTION** clear.

    <figure markdown="span">
    ![Schema Privileges tab with all rights on the wordpress schema except GRANT OPTION](../assets/images/wordpress/22-schema-privileges-granted.png){ loading=lazy }
    <figcaption>The result: all rights on the wordpress schema, without GRANT OPTION.</figcaption>
    </figure>

??? example "The same result with SQL"
    Run these statements as root in a Workbench query tab. Replace the password first.

    ```sql
    CREATE DATABASE IF NOT EXISTS wordpress CHARACTER SET utf8mb4;
    CREATE USER 'wp_user'@'localhost' IDENTIFIED BY 'replace-with-a-strong-password';
    GRANT ALL PRIVILEGES ON wordpress.* TO 'wp_user'@'localhost';
    SHOW GRANTS FOR 'wp_user'@'localhost';
    ```

## 6. Install PHP

### Extract the files and set the path

1. Extract the PHP Zip file into a new folder, `C:\php`. Make sure that `php-cgi.exe` is directly in that folder.

    <figure markdown="span">
    ![Local disk C with the php folder selected](../assets/images/wordpress/23-php-folder.png){ loading=lazy }
    <figcaption>The php folder is at the root of drive C.</figcaption>
    </figure>

2. Press ++win+r++, enter `systempropertiesadvanced`, and select **OK**.

    <figure markdown="span">
    ![Run window with the command systempropertiesadvanced](../assets/images/wordpress/24-run-dialog.png){ loading=lazy }
    <figcaption>This command opens the Advanced tab of System Properties.</figcaption>
    </figure>

3. Select **Environment Variables**.

    <figure markdown="span">
    ![Advanced tab of System Properties with the Environment Variables button](../assets/images/wordpress/25-system-properties.png){ loading=lazy }
    <figcaption>The button is at the bottom of the tab.</figcaption>
    </figure>

4. Under **System variables**, select **Path**, then **Edit**.

    <figure markdown="span">
    ![Environment Variables window with Path selected under System variables](../assets/images/wordpress/26-environment-variables.png){ loading=lazy }
    <figcaption>Use the lower list. The upper list applies only to the current user.</figcaption>
    </figure>

5. Select **New** and enter `C:\php`. Select **OK** in each of the three windows.

    <figure markdown="span">
    ![Edit environment variable window with c:\php as the last entry](../assets/images/wordpress/27-path-entry.png){ loading=lazy }
    <figcaption>Windows can now find the PHP programs from any folder.</figcaption>
    </figure>

### Configure php.ini

1. In `C:\php`, copy `php.ini-production` and name the copy `php.ini`.
2. Create the folder `C:\php\tmp`. PHP keeps uploads there until WordPress moves them.
3. Open `php.ini` in a text editor as administrator. Set these values. If a line starts with `;`, remove the `;` to enable it.

    ```ini title="C:\php\php.ini"
    ; IIS and FastCGI
    cgi.force_redirect = 0
    cgi.fix_pathinfo = 1
    fastcgi.impersonate = 1
    fastcgi.logging = 0

    ; Extensions
    extension_dir = "C:\php\ext"
    extension=curl
    extension=fileinfo
    extension=gd
    extension=intl
    extension=mbstring
    extension=exif
    extension=mysqli
    extension=openssl
    extension=pdo_mysql
    extension=zip

    ; Uploads
    upload_tmp_dir = "C:\php\tmp"
    upload_max_filesize = 20M
    post_max_size = 25M
    memory_limit = 256M
    ```

4. Open a new PowerShell window and test the configuration.

    ```powershell
    php -v
    php --ini
    php -m
    ```

    `php --ini` must show `C:\php\php.ini` as the loaded file. `php -m` must list `mysqli`, and there must be no startup warnings.

| Setting | Reason |
| --- | --- |
| `cgi.force_redirect = 0` | PHP does not run under IIS if this check is on. |
| `fastcgi.impersonate = 1` | PHP runs with the identity that IIS gives to the request. Part 8 sets that identity. |
| `extension_dir` | Tells PHP where the extension files are. |
| `extension=mysqli` | WordPress uses it to connect to MySQL. WordPress core does not use `pdo_mysql`, but some plugins do. |
| `upload_tmp_dir` | The original build used `wp-content\temp`, which is in the public site. This folder is not. |
| `post_max_size = 25M` | Stays below the default IIS request limit of approximately 28.6 MB. |

## 7. Connect PHP to IIS

### Add the handler mapping

1. In **Server Manager**, select **Tools**, then **Internet Information Services (IIS) Manager**.
2. In the **Connections** panel, select the server name.
3. Open **Handler Mappings**. In the **Actions** panel, select **Add Module Mapping**.
4. Set these values.

    | Field | Value |
    | --- | --- |
    | Request path | `*.php` |
    | Module | `FastCgiModule` |
    | Executable | `C:\php\php-cgi.exe` |
    | Name | `PHP-FastCGI` |

5. Select **Request Restrictions**. Select **Invoke handler only if request is mapped to**, select **File or Folder**, then select **OK**.
6. Select **OK**. When IIS asks if you want to create a FastCGI application, select **Yes**.

### Add the default document

1. Select the server name again and open **Default Document**.
2. Select **Add**, enter `index.php`, and select **OK**.

### Test PHP

1. Open PowerShell as administrator. Restart IIS and create a test page.

    ```powershell
    iisreset
    Set-Content -Path C:\inetpub\wwwroot\test.php -Value '<?php phpinfo();'
    ```

2. Go to `http://localhost/test.php`. The PHP information page opens. **Server API** must show `CGI/FastCGI`.
3. Delete the test page. It shows configuration data that attackers can use.

    ```powershell
    Remove-Item C:\inetpub\wwwroot\test.php
    ```

## 8. Deploy WordPress

### Copy the files

Extract the WordPress Zip file into `C:\inetpub\wwwroot`. The Zip file contains a `wordpress` folder, so the result is `C:\inetpub\wwwroot\wordpress`. Make sure that `wp-login.php` is directly in that folder.

### Create the site

1. In IIS Manager, expand **Sites**. Select **Default Web Site**, then select **Stop** in the **Actions** panel. This makes port 80 available.
2. Right-click **Sites** and select **Add Website**. Set these values, then select **OK**.

    | Field | Value |
    | --- | --- |
    | Site name | `WordPress` |
    | Application pool | `WordPress` (IIS creates it) |
    | Physical path | `C:\inetpub\wwwroot\wordpress` |
    | Binding | `http`, port `80` |
    | Host name | Empty, or the DNS name of the site |

3. Select **Application Pools**, then open the `WordPress` pool. Set **.NET CLR version** to **No Managed Code**.
4. Select the **WordPress** site and open **Authentication**. Select **Anonymous Authentication**, then **Edit**. Select **Application pool identity**, then **OK**.

### Set the file permissions

PHP now runs as the virtual account `IIS AppPool\WordPress`. Give that account permission to change the site files and the upload folder. Run these commands in PowerShell as administrator.

```powershell
icacls "C:\inetpub\wwwroot\wordpress" /grant "IIS AppPool\WordPress:(OI)(CI)M"
icacls "C:\php\tmp" /grant "IIS AppPool\WordPress:(OI)(CI)M"
```

| Permission model | Advantage | Disadvantage |
| --- | --- | --- |
| Modify on the full site (used here) | WordPress can update itself, its plugins, and its themes. | A compromised plugin can change site files. |
| Modify on `wp-content` only | WordPress core files stay read-only. | An administrator must install core updates manually. |

## 9. Run the WordPress installer

1. Go to `http://localhost`. If the site has a DNS name, use that name, because WordPress saves this address as the site URL.
2. Select a language, then select **Let's go!**
3. Enter the database values, then select **Submit**.

    | Field | Value |
    | --- | --- |
    | Database Name | `wordpress` |
    | Username | `wp_user` |
    | Password | The password from part 5 |
    | Database Host | `localhost` |
    | Table Prefix | `wp_` |

4. Select **Run the installation**. WordPress creates `wp-config.php` with unique security keys.
5. Enter the site title, an administrator user name, a strong password, and an email address. Do not use `admin` as the user name.
6. Select **Install WordPress**, then log in at `/wp-admin`.

## 10. Enable permalinks

Permalinks give posts readable addresses, for example `/sample-post/`. IIS needs the URL Rewrite module for this.

1. Install [URL Rewrite](https://www.iis.net/downloads/microsoft/url-rewrite) from Microsoft, then close and open IIS Manager again.
2. In WordPress, go to **Settings → Permalinks**. Select **Post name**, then **Save Changes**.
3. Open a post. If it opens at its new address, the configuration is complete.

WordPress writes the rule to `web.config` in the site folder. If it cannot write the file, create it with this content.

```xml title="C:\inetpub\wwwroot\wordpress\web.config"
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
  <system.webServer>
    <rewrite>
      <rules>
        <rule name="WordPress" patternSyntax="Wildcard">
          <match url="*" />
          <conditions>
            <add input="{REQUEST_FILENAME}" matchType="IsFile" negate="true" />
            <add input="{REQUEST_FILENAME}" matchType="IsDirectory" negate="true" />
          </conditions>
          <action type="Rewrite" url="index.php" />
        </rule>
      </rules>
    </rewrite>
  </system.webServer>
</configuration>
```

## 11. Secure the site

### Block PHP in the uploads folder

Visitors can request files from the uploads folder, so PHP must not run there. Create this file. If the `uploads` folder does not exist, create it first.

```xml title="C:\inetpub\wwwroot\wordpress\wp-content\uploads\web.config"
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
  <system.webServer>
    <security>
      <requestFiltering>
        <fileExtensions>
          <add fileExtension=".php" allowed="false" />
        </fileExtensions>
      </requestFiltering>
    </security>
  </system.webServer>
</configuration>
```

### Protect wp-config.php

1. Open `wp-config.php` as administrator. Add this line above the comment that says "stop editing". It removes the theme and plugin code editors from the dashboard.

    ```php
    define( 'DISALLOW_FILE_EDIT', true );
    ```

2. Make the file read-only for PHP.

    ```powershell
    icacls "C:\inetpub\wwwroot\wordpress\wp-config.php" /inheritance:r /grant:r "BUILTIN\Administrators:F" "NT AUTHORITY\SYSTEM:F" "IIS AppPool\WordPress:R"
    ```

### Add HTTPS

1. Get a certificate for the DNS name of the site. Use a public certificate authority for a public site, or an internal one for a lab.
2. Import the certificate in IIS Manager under **Server Certificates**.
3. Select the **WordPress** site, then **Bindings**, then **Add**. Set the type to `https`, the port to `443`, and select the certificate.
4. In WordPress, go to **Settings → General**. Change the two site addresses to `https://`.

### Keep the server current

- Install updates for Windows, PHP, MySQL, WordPress, plugins, and themes.
- Delete plugins and themes that you do not use.
- Back up the `wordpress` schema and the `wp-content` folder, and test a restore.

## 12. Validate the installation

| Test | Expected result |
| --- | --- |
| Open the site in a browser | The WordPress home page opens. |
| Log in at `/wp-admin` | The dashboard opens. |
| Go to **Tools → Site Health** | There are no critical issues. |
| Upload an image in **Media** | The image shows in the library. |
| Open a post at its permalink | The post opens without a 404 error. |
| Request a `.php` file in `/wp-content/uploads/` | IIS returns a 404 error. |
| Request `/test.php` | The site returns a "not found" page. |
| Connect to port 3306 from a different computer | The connection fails. |

## Troubleshooting

| Symptom | Probable cause | Correction |
| --- | --- | --- |
| HTTP 500.0, "FastCGI process exited unexpectedly" | The Visual C++ runtime is missing or has the wrong architecture. | Install the x64 redistributable, then run `php -v`. |
| HTTP 404.3 on a `.php` page | The PHP handler mapping is missing. | Do part 7 again. |
| HTTP 403.14 | `index.php` is not a default document. | Add it in **Default Document**. |
| "Your PHP installation appears to be missing the MySQL extension" | `mysqli` is not loaded. | Check `extension_dir` and `extension=mysqli`, then run `iisreset`. |
| "Error establishing a database connection" | A value in `wp-config.php` is wrong, or MySQL is stopped. | Check the values and the `MySQL80` service. |
| WordPress asks for FTP data during an update | PHP cannot write to the site folder. | Do the permission step in part 8 again. |
| Posts show 404, but the home page opens | The rewrite rule or the URL Rewrite module is missing. | Do part 10 again. |

## Changes from the original build

| Original | This guide | Reason |
| --- | --- | --- |
| WordPress uses the MySQL root account | A `wp_user` account with rights to one schema | Least privilege |
| MySQL port open in Windows Firewall | Port closed | The database is local |
| Temporary uploads in `wp-content\temp` | `C:\php\tmp` | Keeps temporary files out of the public site |
| Keyboard shortcut "Ctrl + R" | ++win+r++ | The original shortcut does not open the Run window |
| Procedure stopped at `php.ini` | Handler, site, permissions, installer, permalinks, security, and tests | Completes the installation |

## References

- [PHP manual: Installation with IIS for Windows](https://www.php.net/manual/en/install.windows.iis.php)
- [Microsoft: FastCGI handler mapping for PHP](https://learn.microsoft.com/iis/configuration/system.webserver/fastcgi/)
- [Microsoft: Security isolation for web sites](https://learn.microsoft.com/iis/manage/configuring-security/ensure-security-isolation-for-web-sites)
- [Microsoft: Application pool identities](https://learn.microsoft.com/iis/manage/configuring-security/application-pool-identities)
- [WordPress: Requirements](https://wordpress.org/about/requirements/)
- [WordPress: Server environment](https://make.wordpress.org/hosting/handbook/server-environment/)
- [WordPress: wp-config.php reference](https://developer.wordpress.org/apis/wp-config-php/)
- [MySQL 8.4: Choosing an installation package for Windows](https://dev.mysql.com/doc/refman/8.4/en/windows-choosing-package.html)
