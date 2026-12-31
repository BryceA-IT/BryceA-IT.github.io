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
    This guide records a complete build on Windows Server 2025. The build started with MySQL 8.0.46 and was then upgraded to MySQL 8.4.13. Part 4 gives the steps for a new MySQL 8.4 installation, so some of its windows, and those in part 5, are from MySQL 8.0.

    Some screenshots in parts 1, 2, 5, and 6 are from an earlier installation. They can show older version numbers and a different server name, but the steps are the same. The HTTPS procedure in part 11 is not part of this build.

    Select a screenshot to enlarge it.

## 1. Prerequisites

You need a Windows Server with the desktop experience, an administrator account, and an internet connection. Download these six packages before you start.

| Package | Version in this build | Download |
| --- | --- | --- |
| WordPress | 7.2 | [wordpress.org/download](https://wordpress.org/download/) |
| MySQL Server, Windows x64 MSI | 8.4.13 | [dev.mysql.com/downloads/mysql/8.4](https://dev.mysql.com/downloads/mysql/8.4.html) |
| MySQL Workbench, Windows x64 MSI | 8.0.47 | [dev.mysql.com/downloads/workbench/8.0](https://dev.mysql.com/downloads/workbench/8.0.html) |
| PHP, x64 Non Thread Safe, Zip | 8.6.1 | [php.net/downloads](https://www.php.net/downloads.php) |
| Visual C++ Redistributable, x64 | 14.52.37025 | [Microsoft Learn](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170) |
| IIS URL Rewrite Module, x64 | 2.1 | [iis.net/downloads](https://www.iis.net/downloads/microsoft/url-rewrite) |

!!! warning "Check the versions before a new build"
    - **MySQL:** Use MySQL 8.4, which is a long-term support version. Do not start a new build with MySQL 8.0. It reached end of life in April 2026 and gets no more security updates.
    - **PHP:** PHP 8.6 needs WordPress 7.2 or later. Earlier WordPress versions do not support it.

??? note "Screenshots of the download pages"
    These pages show older version numbers. Download the current versions.

    <figure markdown="span">
    ![WordPress download page with the Download WordPress 6.7.2 button](../assets/images/wordpress/01-wordpress-download.png){ loading=lazy }
    <figcaption>WordPress: select the download button.</figcaption>
    </figure>

    <figure markdown="span">
    ![PHP 8.4.4 download page with the VS17 x64 Non Thread Safe Zip link](../assets/images/wordpress/02-php-nts-download.png){ loading=lazy }
    <figcaption>PHP: select the Zip file under "x64 Non Thread Safe". IIS with FastCGI uses the Non Thread Safe build.</figcaption>
    </figure>

    <figure markdown="span">
    ![Table of Visual C++ Redistributable downloads for ARM64, X86, and X64](../assets/images/wordpress/03-vc-redist-download.png){ loading=lazy }
    <figcaption>Visual C++ Redistributable: select the X64 link, because the PHP build is x64.</figcaption>
    </figure>

## 2. Install IIS

1. Open **Server Manager**.

    <figure markdown="span">
    ![Server Manager dashboard on the new server](../assets/images/wordpress/04-server-manager.png){ loading=lazy }
    <figcaption>The Server Manager dashboard before the IIS role is installed.</figcaption>
    </figure>

2. Select **Manage**, then **Add Roles and Features**.

    <figure markdown="span">
    ![Manage menu open in Server Manager with Add Roles and Features at the top](../assets/images/wordpress/05-manage-menu.png){ loading=lazy }
    <figcaption>The Manage menu is at the top right of Server Manager.</figcaption>
    </figure>

3. On **Before you begin**, select **Next**.

    <figure markdown="span">
    ![Before you begin page of the Add Roles and Features Wizard](../assets/images/wordpress/06-before-you-begin.png){ loading=lazy }
    <figcaption>Make sure that the server has a strong administrator password, a static IP address, and current updates.</figcaption>
    </figure>

4. On **Installation Type**, keep **Role-based or feature-based installation** and select **Next**.

    <figure markdown="span">
    ![Installation type page with Role-based or feature-based installation selected](../assets/images/wordpress/07-installation-type.png){ loading=lazy }
    <figcaption>Role-based installation configures one server.</figcaption>
    </figure>

5. On **Server Selection**, select the local server and select **Next**.
6. On **Server Roles**, select **Web Server (IIS)**. Select **Add Features** in the window that opens, then select **Next**.

    <figure markdown="span">
    ![Server roles list that contains Web Server (IIS)](../assets/images/wordpress/08-server-roles.png){ loading=lazy }
    <figcaption>Web Server (IIS) is near the bottom of the list.</figcaption>
    </figure>

7. On **Features** and on **Web Server Role (IIS)**, select **Next**.
8. On **Role Services**, keep the default selections and add the services in this table.

    | Role service | Necessary for WordPress | Purpose |
    | --- | --- | --- |
    | CGI (under **Application Development**) | **Yes** | Supplies the FastCGI module that runs PHP |
    | Custom Logging (under **Health and Diagnostics**) | No | Log files in a custom format |
    | Logging Tools (under **Health and Diagnostics**) | No | Tools to manage and analyze the logs |

    !!! tip "Install only what you use"
        WordPress needs only CGI. Each additional service gives an attacker more to work with.

9. Select **Next**. On **Confirmation**, select **Install**.

    <figure markdown="span">
    ![Confirmation page that lists the selected IIS role services](../assets/images/wordpress/09-confirm-install.png){ loading=lazy }
    <figcaption>Compare the list with your selections before you install.</figcaption>
    </figure>

    <figure markdown="span">
    ![Installation progress page that lists the Web Server role services and CGI](../assets/images/wordpress/10-install-progress.png){ loading=lazy }
    <figcaption>The installation is in progress. CGI is in the list under Application Development.</figcaption>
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

    <figure markdown="span">
    ![Visual C++ v14 Redistributable x64 installer, version 14.52.37025, with the license check box](../assets/images/wordpress/12-vc-redist-install.png){ loading=lazy }
    <figcaption>The Install button becomes available after you accept the license terms.</figcaption>
    </figure>

3. Restart the server if the installer tells you to.

## 4. Install MySQL

The installation uses two packages. MySQL Server is the database, and MySQL Workbench is the tool that manages it.

### Install MySQL Server

1. Run the MySQL Server MSI file, for example `mysql-8.4.13-winx64.msi`. Select **Next**. If the license page opens, accept the terms and select **Next**.

    <figure markdown="span">
    ![Welcome page of the MySQL Server 8.4 Setup Wizard](../assets/images/wordpress/13-mysql-setup-welcome.png){ loading=lazy }
    <figcaption>The setup wizard installs the server files.</figcaption>
    </figure>

2. Select **Typical**, then **Install**.

    <figure markdown="span">
    ![Choose Setup Type page with Typical, Custom, and Complete](../assets/images/wordpress/14-mysql-setup-type.png){ loading=lazy }
    <figcaption>Typical includes all that WordPress needs.</figcaption>
    </figure>

3. Keep **Run MySQL Configurator** selected, then select **Finish**.

    <figure markdown="span">
    ![Last page of the MySQL Server Setup Wizard with Run MySQL Configurator selected](../assets/images/wordpress/15-mysql-setup-complete.png){ loading=lazy }
    <figcaption>MySQL Server does not start until MySQL Configurator is complete.</figcaption>
    </figure>

### Configure MySQL Server

1. On **Welcome**, select **Next**. If **Data Directory** opens, keep the default folder and select **Next**.

    <figure markdown="span">
    ![Welcome page of MySQL Configurator for MySQL Server 8.4.13](../assets/images/wordpress/16-configurator-welcome.png){ loading=lazy }
    <figcaption>MySQL Configurator starts after the setup wizard. You can also start it from the Start menu.</figcaption>
    </figure>

2. On **Type and Networking**, set **Config Type** to **Server Computer**. Set the firewall option as shown in the note, then select **Next**.

    !!! note "Is MySQL on the same server as WordPress?"
        - **Same server (this guide):** Clear **Open Windows Firewall ports for network access**. WordPress connects through `localhost`, so other computers do not need access to MySQL.
        - **Different servers:** Keep the option selected. Then change the firewall rule so that only the WordPress server can connect. In step 4, set **Host** to the address of the WordPress server, not `localhost`.

    <figure markdown="span">
    ![Type and Networking page with Server Computer selected and the firewall option clear](../assets/images/wordpress/17-mysql-type-and-networking.png){ loading=lazy }
    <figcaption>The firewall option is clear, because MySQL and WordPress are on the same server.</figcaption>
    </figure>

3. On **Accounts and Roles**, set a strong root password. Keep it in a password manager.

    <figure markdown="span">
    ![Accounts and Roles page with empty root password fields and the Add User button](../assets/images/wordpress/18-mysql-accounts-and-roles.png){ loading=lazy }
    <figcaption>The root password is at the top. The Add User button is on the right.</figcaption>
    </figure>

4. Select **Add User**. Set these values for the WordPress account, then select **OK**.

    | Field | Value |
    | --- | --- |
    | User Name | `wp_user` |
    | Host | `localhost` |
    | Role | `DB Admin`. Part 5 removes this role. |
    | Password | A strong, unique password |

    <figure markdown="span">
    ![MySQL User Account window for the account wp_user](../assets/images/wordpress/19-mysql-user-account.png){ loading=lazy }
    <figcaption>Set Host to localhost, not All Hosts (%). WordPress connects from the same server.</figcaption>
    </figure>

5. Select **Next**. On **Windows Service**, keep the default values, then select **Next**. The default service name is `MySQL84`.
6. On **Server File Permissions**, keep the first option, then select **Next**.

    <figure markdown="span">
    ![Server File Permissions page with full access for the service account and the administrators group only](../assets/images/wordpress/20-server-file-permissions.png){ loading=lazy }
    <figcaption>The first option prevents access to the database files by other users.</figcaption>
    </figure>

7. On **Sample Databases**, keep all the options clear, then select **Next**. WordPress does not use them.
8. On **Apply Configuration**, select **Execute**. When all the steps are complete, select **Next**.
9. On **Configuration Complete**, select **Finish**.

    <figure markdown="span">
    ![Configuration Complete page of MySQL Configurator](../assets/images/wordpress/21-configuration-complete.png){ loading=lazy }
    <figcaption>MySQL Server now operates as a Windows service.</figcaption>
    </figure>

### Install MySQL Workbench

1. Run the MySQL Workbench MSI file.
2. Keep the default options and complete the installation.

??? example "Upgrade a MySQL 8.0 server to MySQL 8.4"
    Use this procedure if the server already has MySQL 8.0. This build used it to go from 8.0.46 to 8.4.13. The upgrade keeps the databases and the accounts.

    1. Make sure that the MySQL 8.0 service operates. Make a backup of the server.
    2. Do the steps in [Install MySQL Server](#install-mysql-server) with the MySQL 8.4 MSI file.
    3. On **MySQL Server Installations**, select **Perform an in-place upgrade**. Enter the root password and select **Connect**. Make sure that **Version** shows the MySQL 8.0 server, then select **Next**.

        <figure markdown="span">
        ![MySQL Server Installations page with the in-place upgrade option selected](../assets/images/wordpress/22-upgrade-in-place.png){ loading=lazy }
        <figcaption>This page opens only if MySQL Configurator finds a MySQL server.</figcaption>
        </figure>

    4. On **Backup Data**, select **Run a mysqldump backup prior to upgrade**, then select **Next**.

        <figure markdown="span">
        ![Backup Data page with the mysqldump backup option selected](../assets/images/wordpress/23-upgrade-backup.png){ loading=lazy }
        <figcaption>The backup lets you restore the data if the upgrade fails.</figcaption>
        </figure>

    5. On **Server File Permissions**, keep the first option, then select **Next**.
    6. On **Apply Configuration**, select **Execute**. Do not stop the procedure. MySQL Configurator removes MySQL 8.0 as the last step.

        <figure markdown="span">
        ![Apply Configuration page during the upgrade from MySQL 8.0.46 to 8.4.13](../assets/images/wordpress/24-upgrade-apply.png){ loading=lazy }
        <figcaption>The upgrade of the system tables can take a long time.</figcaption>
        </figure>

    7. Select **Next**, then **Finish**. Open the WordPress site and make sure that it operates.

## 5. Create the WordPress database

### Create the schema

1. Open MySQL Workbench and select the local instance. If there is no local instance, select **+** and create a connection to `localhost`, port `3306`, with the user `root`.

    !!! note "Version warning in MySQL Workbench"
        MySQL Workbench 8.0 can show a warning about the version of a MySQL 8.4 server. Select **Continue Anyway**. If a Workbench page does not operate correctly, use the SQL statements at the end of this part.

    <figure markdown="span">
    ![MySQL Workbench home page with the Local instance MySQL80 connection](../assets/images/wordpress/25-workbench-home.png){ loading=lazy }
    <figcaption>The connection name contains the service name. For a new MySQL 8.4 installation, this is MySQL84.</figcaption>
    </figure>

2. Enter the root password.

    <figure markdown="span">
    ![Connect to MySQL Server window that asks for the root password](../assets/images/wordpress/26-workbench-password.png){ loading=lazy }
    <figcaption>Use the root password from part 4.</figcaption>
    </figure>

3. Select **Create a new schema** ![Icon of a database cylinder with a plus sign](../assets/images/wordpress/27-create-schema-icon.png){ .ui-icon .off-glb } in the toolbar.
4. Set the name to `wordpress`. Set the character set to `utf8mb4`, then select **Apply**.

    <figure markdown="span">
    ![New schema page in MySQL Workbench with the name wordpress and the character set utf8mb4](../assets/images/wordpress/28-new-schema.png){ loading=lazy }
    <figcaption>Keep the default collation.</figcaption>
    </figure>

5. In **Apply SQL Script to Database**, select **Apply**, then **Finish**.

    <figure markdown="span">
    ![Apply SQL Script to Database window with the statement CREATE SCHEMA wordpress DEFAULT CHARACTER SET utf8mb4](../assets/images/wordpress/29-apply-sql-script.png){ loading=lazy }
    <figcaption>Make sure that the statement contains the name wordpress and the character set utf8mb4.</figcaption>
    </figure>

### Set the account privileges

!!! warning "Do not use root or an administrator role for WordPress"
    Root and the `DB Admin` role control every database on the server. If an attacker gets the password from `wp-config.php`, an account with rights to one schema limits the damage.

1. In the **Management** section, select **Users and Privileges**.

    <figure markdown="span">
    ![Management menu in MySQL Workbench with Users and Privileges](../assets/images/wordpress/30-management-menu.png){ loading=lazy }
    <figcaption>If you do not see this menu, select the Administration tab in the left panel.</figcaption>
    </figure>

2. Select `wp_user` in the list. Make sure that **Limit to Hosts Matching** is `localhost`.

    <figure markdown="span">
    ![Login tab for the account wp_user with the host localhost](../assets/images/wordpress/31-wp-user-account.png){ loading=lazy }
    <figcaption>The account can connect only from this server. If wp_user is not in the list, select Add Account and create it with these values.</figcaption>
    </figure>

3. Open the **Administrative Roles** tab. The `DB Admin` role from part 4 gives `wp_user` all the global privileges.

    <figure markdown="span">
    ![Administrative Roles tab for wp_user with all roles and global privileges selected](../assets/images/wordpress/32-admin-roles-set.png){ loading=lazy }
    <figcaption>Before the change: wp_user can control the full MySQL server.</figcaption>
    </figure>

4. Select **Revoke All Privileges** and confirm.

    <figure markdown="span">
    ![Administrative Roles tab for wp_user with no roles and no global privileges selected](../assets/images/wordpress/33-admin-roles-clear.png){ loading=lazy }
    <figcaption>After the change: wp_user has no global privileges.</figcaption>
    </figure>

    !!! warning "Continue with the next steps"
        `wp_user` cannot open the database now. WordPress needs the privileges on the `wordpress` schema that the next two steps give. **Revoke All Privileges** also removes schema privileges, so if you use it again later, do the next two steps again.

5. Open the **Schema Privileges** tab and select **Add Entry**. Select **Selected schema**, select `wordpress`, then select **OK**.

    <figure markdown="span">
    ![New Schema Privilege Definition window with the wordpress schema selected](../assets/images/wordpress/34-select-schema.png){ loading=lazy }
    <figcaption>The privileges apply to this schema only. The first line of your window shows the account that you selected, wp_user.</figcaption>
    </figure>

6. Select **Select "ALL"**, then **Apply**. Keep **GRANT OPTION** clear.

    <figure markdown="span">
    ![Schema Privileges tab for wp_user with all rights on the wordpress schema except GRANT OPTION](../assets/images/wordpress/35-schema-privileges-granted.png){ loading=lazy }
    <figcaption>The result: wp_user has all rights on the wordpress schema, without GRANT OPTION.</figcaption>
    </figure>

7. Open a query tab and make sure that no global privileges remain.

    ```sql
    SHOW GRANTS FOR 'wp_user'@'localhost';
    ```

    The result must have only two lines: `GRANT USAGE ON *.*`, which gives no privileges, and `GRANT ALL PRIVILEGES` on `wordpress`. WordPress needs no other privileges.

??? example "The same result with SQL"
    Use these statements if you did not create `wp_user` in part 4. Run them as root in a Workbench query tab. Replace the password first.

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
    ![Local disk C with the php folder selected](../assets/images/wordpress/36-php-folder.png){ loading=lazy }
    <figcaption>The php folder is at the root of drive C.</figcaption>
    </figure>

2. Press ++win+r++, enter `systempropertiesadvanced`, and select **OK**.

    <figure markdown="span">
    ![Run window with the command systempropertiesadvanced](../assets/images/wordpress/37-run-dialog.png){ loading=lazy }
    <figcaption>This command opens the Advanced tab of System Properties.</figcaption>
    </figure>

3. Select **Environment Variables**.

    <figure markdown="span">
    ![Advanced tab of System Properties with the Environment Variables button](../assets/images/wordpress/38-system-properties.png){ loading=lazy }
    <figcaption>The button is at the bottom of the tab.</figcaption>
    </figure>

4. Under **System variables**, select **Path**, then **Edit**.

    <figure markdown="span">
    ![Environment Variables window with Path selected under System variables](../assets/images/wordpress/39-environment-variables.png){ loading=lazy }
    <figcaption>Use the lower list. The upper list applies only to the current user.</figcaption>
    </figure>

5. Select **New** and enter `C:\php`. Select **OK** in each of the three windows.

    <figure markdown="span">
    ![Edit environment variable window with c:\php as the last entry](../assets/images/wordpress/40-path-entry.png){ loading=lazy }
    <figcaption>Windows can now find the PHP programs from any folder.</figcaption>
    </figure>

### Configure php.ini

1. In `C:\php`, copy `php.ini-production` and name the copy `php.ini`.

    <figure markdown="span">
    ![The php folder with the file php.ini-production selected](../assets/images/wordpress/41-php-ini-production.png){ loading=lazy }
    <figcaption>PHP supplies php.ini-production as a template.</figcaption>
    </figure>

    <figure markdown="span">
    ![The php folder with the new php configuration settings file selected](../assets/images/wordpress/42-php-ini-copy.png){ loading=lazy }
    <figcaption>The copy shows as php with the type Configuration settings, because Windows hides the file extension.</figcaption>
    </figure>

2. Create the folder `C:\php\tmp`. PHP keeps uploads there until WordPress moves them.

    <figure markdown="span">
    ![The php folder with the new tmp folder selected](../assets/images/wordpress/43-php-tmp-folder.png){ loading=lazy }
    <figcaption>The tmp folder is outside the public site.</figcaption>
    </figure>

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

    <figure markdown="span">
    ![PowerShell output of php -v, php --ini, and php -m with PHP 8.6.1 and the loaded modules](../assets/images/wordpress/44-php-cli-test.png){ loading=lazy }
    <figcaption>PHP 8.6.1 loads C:\php\php.ini, and the module list contains mysqli.</figcaption>
    </figure>

| Setting | Reason |
| --- | --- |
| `cgi.force_redirect = 0` | PHP does not run under IIS if this check is on. |
| `fastcgi.impersonate = 1` | PHP runs with the identity that IIS gives to the request. Part 8 sets that identity. |
| `extension_dir` | Tells PHP where the extension files are. |
| `extension=mysqli` | WordPress uses it to connect to MySQL. WordPress core does not use `pdo_mysql`, but some plugins do. |
| `upload_tmp_dir` | Keeps temporary uploads out of the public site. |
| `post_max_size = 25M` | Stays below the default IIS request limit of approximately 28.6 MB. |

## 7. Connect PHP to IIS

### Add the handler mapping

1. In **Server Manager**, select **Tools**, then **Internet Information Services (IIS) Manager**.

    <figure markdown="span">
    ![Tools menu in Server Manager with Internet Information Services (IIS) Manager selected](../assets/images/wordpress/45-tools-menu.png){ loading=lazy }
    <figcaption>The Tools menu is at the top right of Server Manager.</figcaption>
    </figure>

2. In the **Connections** panel, select the server name.
3. Open **Handler Mappings**. In the **Actions** panel, select **Add Module Mapping**.

    <figure markdown="span">
    ![IIS Manager features for the server with Handler Mappings selected](../assets/images/wordpress/46-handler-mappings.png){ loading=lazy }
    <figcaption>Make sure that the server name is selected on the left, not a site.</figcaption>
    </figure>

4. Set these values.

    | Field | Value |
    | --- | --- |
    | Request path | `*.php` |
    | Module | `FastCgiModule` |
    | Executable | `C:\php\php-cgi.exe` |
    | Name | `PHP-FastCGI` |

    <figure markdown="span">
    ![Add Module Mapping window with the PHP FastCGI values](../assets/images/wordpress/47-add-module-mapping.png){ loading=lazy }
    <figcaption>The four values are complete. Do not select OK before the next step.</figcaption>
    </figure>

5. Select **Request Restrictions**. Select **Invoke handler only if request is mapped to**, select **File or folder**, then select **OK**.

    <figure markdown="span">
    ![Request Restrictions window with File or folder selected](../assets/images/wordpress/48-request-restrictions.png){ loading=lazy }
    <figcaption>IIS sends a request to PHP only if the file or folder exists.</figcaption>
    </figure>

6. Select **OK**. When IIS asks if you want to create a FastCGI application, select **Yes**.

    <figure markdown="span">
    ![Message that asks to create a FastCGI application for the executable](../assets/images/wordpress/49-create-fastcgi-application.png){ loading=lazy }
    <figcaption>Yes adds php-cgi.exe to the FastCGI applications.</figcaption>
    </figure>

### Add the default document

1. Select the server name again and open **Default Document**.

    <figure markdown="span">
    ![IIS Manager features for the server with Default Document selected](../assets/images/wordpress/50-default-document.png){ loading=lazy }
    <figcaption>Default Document is in the IIS section.</figcaption>
    </figure>

2. Select **Add**, enter `index.php`, and select **OK**.

    <figure markdown="span">
    ![Add Default Document window with the name index.php](../assets/images/wordpress/51-add-default-document.png){ loading=lazy }
    <figcaption>The Add command is in the Actions panel on the right.</figcaption>
    </figure>

### Test PHP

1. Open PowerShell as administrator. Restart IIS and create a test page.

    ```powershell
    iisreset
    Set-Content -Path C:\inetpub\wwwroot\test.php -Value '<?php phpinfo();'
    ```

    <figure markdown="span">
    ![PowerShell output of iisreset and the Set-Content command](../assets/images/wordpress/52-test-page-commands.png){ loading=lazy }
    <figcaption>IIS restarted, and the test page is in the root of the default site.</figcaption>
    </figure>

2. Go to `http://localhost/test.php`. The PHP information page opens. **Server API** must show `CGI/FastCGI`.

    <figure markdown="span">
    ![PHP information page for PHP 8.6.1 with Server API CGI/FastCGI](../assets/images/wordpress/53-phpinfo.png){ loading=lazy }
    <figcaption>PHP operates through FastCGI and uses C:\php\php.ini.</figcaption>
    </figure>

3. Delete the test page. It shows configuration data that attackers can use.

    ```powershell
    Remove-Item C:\inetpub\wwwroot\test.php
    ```

    <figure markdown="span">
    ![PowerShell window after the Remove-Item command](../assets/images/wordpress/54-remove-test-page.png){ loading=lazy }
    <figcaption>The command shows no output when it is successful.</figcaption>
    </figure>

## 8. Deploy WordPress

### Copy the files

1. Extract the WordPress Zip file into `C:\inetpub\wwwroot`.

    <figure markdown="span">
    ![Extract Compressed Folders window with the destination C:\inetpub\wwwroot](../assets/images/wordpress/55-extract-wordpress.png){ loading=lazy }
    <figcaption>Remove the folder name that Windows adds to the end of the path.</figcaption>
    </figure>

2. The Zip file contains a `wordpress` folder, so the result is `C:\inetpub\wwwroot\wordpress`. Make sure that `wp-login.php` is directly in that folder.

    <figure markdown="span">
    ![The wwwroot folder with the new wordpress folder](../assets/images/wordpress/56-wwwroot-folder.png){ loading=lazy }
    <figcaption>The wordpress folder is adjacent to the default IIS files.</figcaption>
    </figure>

    <figure markdown="span">
    ![The wordpress folder with the file wp-login.php selected](../assets/images/wordpress/57-wp-login-file.png){ loading=lazy }
    <figcaption>wp-login.php is directly in the wordpress folder. Later parts of this guide create wp-config.php and web.config.</figcaption>
    </figure>

### Create the site

1. In IIS Manager, expand **Sites**. Select **Default Web Site**, then select **Stop** in the **Actions** panel. This makes port 80 available.
2. Right-click **Sites** and select **Add Website**.

    <figure markdown="span">
    ![Shortcut menu of Sites in IIS Manager with Add Website selected](../assets/images/wordpress/58-add-website-menu.png){ loading=lazy }
    <figcaption>The Add Website command is in the shortcut menu of Sites.</figcaption>
    </figure>

3. Set these values, then select **OK**.

    | Field | Value |
    | --- | --- |
    | Site name | `WordPress` |
    | Application pool | `WordPress` (IIS creates it) |
    | Physical path | `C:\inetpub\wwwroot\wordpress` |
    | Binding | `http`, port `80` |
    | Host name | Empty, or the DNS name of the site |

    <figure markdown="span">
    ![Add Website window with the values for the WordPress site](../assets/images/wordpress/59-add-website.png){ loading=lazy }
    <figcaption>IIS sets the application pool name when you enter the site name.</figcaption>
    </figure>

4. Select **Application Pools**, then open the `WordPress` pool. Set **.NET CLR version** to **No Managed Code**.

    <figure markdown="span">
    ![Application Pools list with the WordPress pool selected](../assets/images/wordpress/60-application-pools.png){ loading=lazy }
    <figcaption>IIS created the WordPress pool with the site.</figcaption>
    </figure>

    <figure markdown="span">
    ![Edit Application Pool window with No Managed Code selected](../assets/images/wordpress/61-edit-application-pool.png){ loading=lazy }
    <figcaption>PHP does not use the .NET runtime.</figcaption>
    </figure>

5. Select the **WordPress** site and open **Authentication**.

    <figure markdown="span">
    ![IIS Manager with the WordPress site and the Authentication feature selected](../assets/images/wordpress/62-site-authentication.png){ loading=lazy }
    <figcaption>Select the site here, not the server.</figcaption>
    </figure>

6. Select **Anonymous Authentication**, then **Edit** in the **Actions** panel. Select **Application pool identity**, then **OK**.

    <figure markdown="span">
    ![Authentication list with Anonymous Authentication enabled](../assets/images/wordpress/63-anonymous-authentication.png){ loading=lazy }
    <figcaption>Anonymous Authentication is on by default.</figcaption>
    </figure>

    <figure markdown="span">
    ![Edit Anonymous Authentication Credentials window with Application pool identity selected](../assets/images/wordpress/64-application-pool-identity.png){ loading=lazy }
    <figcaption>This setting replaces the default IUSR account.</figcaption>
    </figure>

### Set the file permissions

PHP now runs as the virtual account `IIS AppPool\WordPress`. Give that account permission to change the site files and the upload folder. Run these commands in PowerShell as administrator.

```powershell
icacls "C:\inetpub\wwwroot\wordpress" /grant "IIS AppPool\WordPress:(OI)(CI)M"
icacls "C:\php\tmp" /grant "IIS AppPool\WordPress:(OI)(CI)M"
```

<figure markdown="span">
![PowerShell output of the two icacls commands with no failures](../assets/images/wordpress/65-file-permissions.png){ loading=lazy }
<figcaption>Each command must show "Failed processing 0 files".</figcaption>
</figure>

| Permission model | Advantage | Disadvantage |
| --- | --- | --- |
| Modify on the full site (used here) | WordPress can update itself, its plugins, and its themes. | A compromised plugin can change site files. |
| Modify on `wp-content` only | WordPress core files stay read-only. | An administrator must install core updates manually. |

## 9. Run the WordPress installer

1. Go to `http://localhost`. If the site has a DNS name, use that name, because WordPress saves this address as the site URL.
2. Select a language, then select **Continue**.

    <figure markdown="span">
    ![WordPress language page with English (United States) selected](../assets/images/wordpress/66-wp-language.png){ loading=lazy }
    <figcaption>WordPress opens this page because wp-config.php does not exist yet.</figcaption>
    </figure>

3. Read the introduction page, then select **Let's go!**
4. Enter the database values, then select **Submit**.

    | Field | Value |
    | --- | --- |
    | Database Name | `wordpress` |
    | Username | `wp_user` |
    | Password | The `wp_user` password from part 4 |
    | Database Host | `localhost` |
    | Table Prefix | `wp_` |

    <figure markdown="span">
    ![WordPress database page with the values for the wordpress schema](../assets/images/wordpress/67-wp-database.png){ loading=lazy }
    <figcaption>Use the wp_user account, not root.</figcaption>
    </figure>

5. Select **Run the installation**. WordPress creates `wp-config.php` with unique security keys.

    <figure markdown="span">
    ![WordPress page that confirms the database connection with the Run the installation button](../assets/images/wordpress/68-wp-run-installation.png){ loading=lazy }
    <figcaption>This page confirms that WordPress can connect to MySQL.</figcaption>
    </figure>

6. Enter the site title, an administrator user name, a strong password, and an email address. Do not use `admin` as the user name.

    <figure markdown="span">
    ![WordPress site information page with the site title, user name, and password fields](../assets/images/wordpress/69-wp-site-information.png){ loading=lazy }
    <figcaption>For a lab, select the option that discourages search engines. For a public site, keep it clear.</figcaption>
    </figure>

7. Select **Install WordPress**, then log in at `/wp-admin`.

    <figure markdown="span">
    ![WordPress login page](../assets/images/wordpress/70-wp-login.png){ loading=lazy }
    <figcaption>Log in with the administrator account from step 6.</figcaption>
    </figure>

## 10. Enable permalinks

Permalinks give posts readable addresses, for example `/sample-post/`. IIS needs the URL Rewrite module for this.

1. Run the URL Rewrite installer from part 1, then close and open IIS Manager again.

    <figure markdown="span">
    ![License page of the IIS URL Rewrite Module 2 installer](../assets/images/wordpress/71-url-rewrite-license.png){ loading=lazy }
    <figcaption>Accept the license terms, then select Install.</figcaption>
    </figure>

    <figure markdown="span">
    ![Last page of the IIS URL Rewrite Module 2 installer](../assets/images/wordpress/72-url-rewrite-complete.png){ loading=lazy }
    <figcaption>Select Finish to close the installer.</figcaption>
    </figure>

2. In WordPress, go to **Settings → Permalinks**. Select **Post name**, then **Save Changes**.

    <figure markdown="span">
    ![WordPress Permalinks page with Post name selected](../assets/images/wordpress/73-permalinks.png){ loading=lazy }
    <figcaption>Post name uses the structure /%postname%/.</figcaption>
    </figure>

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

<figure markdown="span">
![The uploads folder with the web.config file](../assets/images/wordpress/74-uploads-web-config.png){ loading=lazy }
<figcaption>The web.config file is directly in the uploads folder and applies to all its subfolders.</figcaption>
</figure>

### Protect wp-config.php

1. Open `wp-config.php` as administrator. Add this line above the comment that says "stop editing". It removes the theme and plugin code editors from the dashboard.

    ```php
    define( 'DISALLOW_FILE_EDIT', true );
    ```

    <figure markdown="span">
    ![wp-config.php with the DISALLOW_FILE_EDIT line above the stop editing comment](../assets/images/wordpress/75-wp-config-line.png){ loading=lazy }
    <figcaption>The new line is between the two comments.</figcaption>
    </figure>

2. Make the file read-only for PHP.

    ```powershell
    icacls "C:\inetpub\wwwroot\wordpress\wp-config.php" /inheritance:r /grant:r "BUILTIN\Administrators:F" "NT AUTHORITY\SYSTEM:F" "IIS AppPool\WordPress:R"
    ```

    <figure markdown="span">
    ![PowerShell output of the icacls command for wp-config.php with no failures](../assets/images/wordpress/76-wp-config-permissions.png){ loading=lazy }
    <figcaption>The application pool can now read the file but not change it.</figcaption>
    </figure>

### Add HTTPS

!!! info "Not part of this build"
    This procedure is from vendor documentation. The site in this build uses HTTP only. Use HTTPS for each site that other computers can open.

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
| Upload a `.php` file in **Media** | WordPress refuses the file type. |
| Request a `.php` file in `/wp-content/uploads/` | IIS returns error 404.7. |
| Request `/test.php` | The site returns a "not found" page. |
| Connect to port 3306 from a different computer | The connection fails. |

<figure markdown="span">
![Site Health page with the status Good and six recommended improvements](../assets/images/wordpress/77-site-health.png){ loading=lazy }
<figcaption>Site Health shows no critical issues. One recommendation is for HTTPS, which is not part of this build.</figcaption>
</figure>

<figure markdown="span">
![Upload Media page with the message that the file type of wp-activate.php is not allowed](../assets/images/wordpress/78-php-upload-refused.png){ loading=lazy }
<figcaption>WordPress refuses a .php file. The 20 MB limit agrees with the value in php.ini.</figcaption>
</figure>

<figure markdown="span">
![IIS error 404.7 for the address of wp-activate.php in the uploads folder](../assets/images/wordpress/79-php-request-blocked.png){ loading=lazy }
<figcaption>The web.config file in the uploads folder blocks the .php file. For this test, copy a .php file into the folder, then delete it.</figcaption>
</figure>

## Troubleshooting

| Symptom | Probable cause | Correction |
| --- | --- | --- |
| HTTP 500.0, "FastCGI process exited unexpectedly" | The Visual C++ runtime is missing or has the wrong architecture. | Install the x64 redistributable, then run `php -v`. |
| HTTP 404.3 on a `.php` page | The PHP handler mapping is missing. | Do part 7 again. |
| HTTP 403.14 | `index.php` is not a default document. | Add it in **Default Document**. |
| "Your PHP installation appears to be missing the MySQL extension" | `mysqli` is not loaded. | Check `extension_dir` and `extension=mysqli`, then run `iisreset`. |
| "Error establishing a database connection" | A value in `wp-config.php` is wrong, MySQL is stopped, or `wp_user` has no privileges on the `wordpress` schema. | Check the values and the MySQL service (`MySQL84` by default). Then do the schema privilege steps in part 5 again. |
| WordPress asks for FTP data during an update | PHP cannot write to the site folder. | Do the permission step in part 8 again. |
| Posts show 404, but the home page opens | The rewrite rule or the URL Rewrite module is missing. | Do part 10 again. |

## References

- [PHP manual: Installation with IIS for Windows](https://www.php.net/manual/en/install.windows.iis.php)
- [Microsoft: FastCGI handler mapping for PHP](https://learn.microsoft.com/iis/configuration/system.webserver/fastcgi/)
- [Microsoft: Security isolation for web sites](https://learn.microsoft.com/iis/manage/configuring-security/ensure-security-isolation-for-web-sites)
- [Microsoft: Application pool identities](https://learn.microsoft.com/iis/manage/configuring-security/application-pool-identities)
- [WordPress: Requirements](https://wordpress.org/about/requirements/)
- [WordPress: WordPress and PHP 8.6](https://make.wordpress.org/core/2026/11/23/wordpress-and-php-8-6/)
- [WordPress: Server environment](https://make.wordpress.org/hosting/handbook/server-environment/)
- [WordPress: wp-config.php reference](https://developer.wordpress.org/apis/wp-config-php/)
- [MySQL 8.4: Server configuration with MySQL Configurator](https://dev.mysql.com/doc/refman/8.4/en/mysql-configurator-workflow-server.html)
- [MySQL 8.4: Upgrading MySQL on Windows](https://dev.mysql.com/doc/refman/8.4/en/windows-upgrading.html)
- [MySQL Workbench: Users and privileges](https://dev.mysql.com/doc/workbench/en/wb-mysql-connections-navigator-management-users-and-privileges.html)
- [MySQL 8.4: Choosing an installation package for Windows](https://dev.mysql.com/doc/refman/8.4/en/windows-choosing-package.html)
