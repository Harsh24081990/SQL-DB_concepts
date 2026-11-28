Since you're using a **Windows desktop**, you can completely uninstall PostgreSQL, remove its old configuration and data, and then install a fresh copy with a new password.

I'll explain the process step by step.

**Important:** The steps below will permanently delete your existing PostgreSQL databases. If you installed PostgreSQL only for learning or practice and don't need the old databases, you can proceed.

## **Step 1: Uninstall PostgreSQL**

1. Press `Win + R`.
2. Type `appwiz.cpl` and press Enter.
3. Find **PostgreSQL** in the installed programs list.
4. Select it and click **Uninstall**.
5. Follow the uninstall wizard.

You might also see related applications:

- **pgAdmin 4** – GUI tool for managing PostgreSQL.
- **Stack Builder** – Tool for installing additional PostgreSQL components.
- **PostgreSQL ODBC Driver** – Database connectivity driver.

You can uninstall these as well if you want a completely fresh setup.

## **Step 2: Delete old PostgreSQL folders**

After uninstalling, check whether the following folders still exist.

| Folder path                         | Action            |
| ----------------------------------- | ----------------- |
| `C:\Program Files\PostgreSQL`       | Delete            |
| `C:\Program Files (x86)\PostgreSQL` | Delete if present |
| `%APPDATA%\postgresql`              | Delete if present |
| `%APPDATA%\pgAdmin`                 | Delete if present |

To open the AppData folders, press `Win + R`, paste the folder path, and press Enter.

**Note:** `C:\Program Files\PostgreSQL` can contain the database data directory. Delete it only when you are certain you no longer need those databases.

Deleting `%APPDATA%\pgAdmin` also resets locally saved pgAdmin settings and server connections.

## **Step 3: Remove old PostgreSQL Windows service**

Sometimes PostgreSQL leaves behind a Windows service even after uninstalling.

1. Press `Win + R`.
2. Type `services.msc`.
3. Look for a service named something like `postgresql-x64-16` or `postgresql-x64-17`.

If no PostgreSQL service exists, skip this step.

If one remains, open **Command Prompt as Administrator** and run:

```
sc stop postgresql-x64-16
sc delete postgresql-x64-16
```

Replace `postgresql-x64-16` with the actual service name shown in its Properties.

Only delete the service after confirming it belongs to the old PostgreSQL installation.

## **Step 4: Clean PostgreSQL from environment variables**

1. Search Windows for `Edit the system environment variables`.
2. Click **Environment Variables**.
3. Under **System variables**, select `Path` and click **Edit**.
4. Remove any outdated PostgreSQL entry, for example:

```
C:\Program Files\PostgreSQL\16\bin
```

Do not remove unrelated entries.

Once completed, restart your computer.

## **Step 5: Download and install PostgreSQL**

Download PostgreSQL from the official website:

[PostgreSQL official Windows download](https://www.postgresql.org/download/windows/?utm_source=chatgpt.com)

The official site provides a Windows installer through EDB.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.postgresql.org\&sz=32)

PostgreSQL



[Postgres Installer - A Step by Step Guide to install PostgreSQL | EDB](https://images.openai.com/static-rsc-4/xobUDKTTQVihkD5z1xYDOZms2kpzhdCK6d6DVKIlAHgWx-hjk30fFDvpplOpdbbQYO7xlnVcKjRojiMm0HlbY8UsI9VTqvaorY6P6ucUdMWyimhKZdklK5_MZemV2z8gp5Pjf8r_peG3MP8FX5EIzojEzqm6DZOBqJegFg3v3ao?purpose=inline)

During installation, use these settings:

| Setting                | Recommended value                        |
| ---------------------- | ---------------------------------------- |
| PostgreSQL version     | 18 (or 17 if required for compatibility) |
| Installation directory | Default                                  |
| PostgreSQL Server      | Selected                                 |
| pgAdmin 4              | Selected                                 |
| Command Line Tools     | Selected                                 |
| Stack Builder          | Optional                                 |
| Data directory         | Default                                  |
| Password               | Create a new strong password             |
| Port                   | `5432`                                   |
| Locale                 | Default                                  |

The installer will ask you to create a password for the PostgreSQL `postgres` superuser.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.enterprisedb.com\&sz=32)

Installing PostgreSQL on Windows



**Remember this password.** You will need it when connecting to PostgreSQL from pgAdmin, Python, or other applications.

## **Step 6: Verify the installation**

After installation:

1. Open **SQL Shell (psql)** from the Windows Start menu.
2. Press Enter to accept the default server, database, port and username.
3. Enter your newly created PostgreSQL password.

Once connected, run:

```
SELECT version();
```

If PostgreSQL returns its version, the installation is working.

You can also open pgAdmin 4 and connect to your local server.


Continue with this option&#x20;
