# 🚀 AWS EC2 WordPress Deployment

> **Complete WordPress deployment on AWS EC2 using Amazon Linux 2023, Apache, PHP-FPM, php8.5-mysqlnd and MariaDB.**

![Architecture Diagram](architecture_diagram.png)

## 🎯 Project Objective

Deploy a complete WordPress website on an AWS EC2 instance, connect WordPress to MariaDB, troubleshoot the missing PHP MySQL connector, fix Apache ownership/permissions, complete the WordPress installation and verify the final website.

---

## 🏗️ Architecture

```text
USER / BROWSER
      │
      ▼
AWS SECURITY GROUP
HTTP :80  •  SSH :22
      │
      ▼
EC2 INSTANCE
Amazon Linux 2023 • t3.micro
      │
      ▼
APACHE HTTP SERVER
Port 80
      │
      ▼
WORDPRESS
PHP Web Application
      │
      ▼
PHP-FPM
Runs WordPress PHP code
      │
      ▼
PHP MYSQL CONNECTOR
php8.5-mysqlnd
      │
      ▼
MARIADB
Database Server
      │
      ▼
WORDPRESS DATABASE
Database: wordpress
```

### 🔄 Request Flow

```text
Browser
   ↓
Security Group
   ↓
EC2
   ↓
Apache
   ↓
WordPress
   ↓
PHP-FPM
   ↓
php8.5-mysqlnd
   ↓
MariaDB
   ↓
wordpress database
```

---

# 🧰 Technology Stack

| Layer | Technology |
|---|---|
| ☁️ Cloud | AWS EC2 |
| 🐧 Operating System | Amazon Linux 2023 |
| 🌐 Web Server | Apache HTTP Server |
| ⚙️ PHP Runtime | PHP-FPM |
| 🔌 PHP Database Connector | php8.5-mysqlnd |
| 🗄️ Database | MariaDB 11.8.8 |
| 📝 Application | WordPress |
| 📦 Database | wordpress |
| 💻 Instance Type | t3.micro |

---

# 📋 Project Overview

- **AWS Infrastructure:** WordPress is hosted on an EC2 instance running Amazon Linux 2023.
- **Network Access:** The Security Group is configured for HTTP on port `80` and SSH on port `22`.
- **Web Server:** Apache receives browser requests and serves the WordPress application.
- **PHP Layer:** PHP-FPM processes the PHP code used by WordPress.
- **Database Layer:** MariaDB stores WordPress application data.
- **PHP Connector:** `php8.5-mysqlnd` allows PHP/WordPress to communicate with MariaDB.
- **WordPress Files:** WordPress is downloaded and extracted under `/var/www/html/`.
- **Ownership:** `sudo chown -R apache:apache wordpress` makes Apache the owner of the WordPress directory.
- **Database Setup:** A dedicated `wordpress` database is created in MariaDB.
- **Installation:** WordPress database and administrator details are entered through the web installer.
- **Automatic Tables:** WordPress creates its required database tables automatically during installation.
- **Verification:** `SHOW TABLES;` is used to verify the WordPress tables.
- **Final Validation:** The WordPress login, dashboard, theme and public website are verified.

---

# 🛠️ Deployment Steps

## Step 01 — Launch the EC2 Instance

Select Amazon Linux 2023 and the required EC2 instance type.

![Step 01](screenshots/01_ec2_instance_details.png)

## Step 02 — Connect to EC2 Using SSH

Connect to the server using the PEM key and `ec2-user`.

![Step 02](screenshots/02_ssh_login.png)

## Step 03 — Test the WordPress Shell Script

Check the deployment script before executing it.

![Step 03](screenshots/03_shell_script_test.png)

## Step 04 — Set Script Execute Permission

Make the script executable and verify its permission.

![Step 04](screenshots/04_shell_script_permissions.png)

## Step 05 — Verify the EC2 Instance

Confirm that the EC2 instance is running.

![Step 05](screenshots/05_ec2_running.png)

## Step 06 — Verify Apache, PHP-FPM & MariaDB

Check that all required services are active.

![Step 06](screenshots/06_services_status.png)

## Step 07 — Download WordPress

Download the WordPress archive into `/var/www/html/`.

![Step 07](screenshots/07_wordpress_download.png)

## Step 08 — Extract & Verify WordPress Files

Extract WordPress, remove the archive and verify the files.

![Step 08](screenshots/08_wordpress_files.png)

## Step 09 — Create the WordPress Database

Set the MariaDB root password and create the `wordpress` database.

```sql
ALTER USER 'root'@'localhost' IDENTIFIED BY 'root';
CREATE DATABASE wordpress;
```

![Step 09](screenshots/09_mariadb_database.png)

## Step 10 — Identify the MySQL Connector Error

WordPress reports that the PHP MySQL extension is missing.

![Step 10](screenshots/10_mysql_connector_error.png)

## Step 11 — Install the PHP MySQL Connector

Install the connector required for PHP to communicate with MariaDB.

```bash
sudo yum install php8.5-mysqlnd.x86_64 -y
```

![Step 11](screenshots/11_mysql_connector_install.png)

## Step 12 — Verify the Connector Fix

Confirm that WordPress can proceed to database configuration.

![Step 12](screenshots/12_mysql_connector_fixed.png)

## Step 13 — Identify the WordPress Write Error

WordPress cannot create or write the required configuration file.

![Step 13](screenshots/13_wordpress_write_error.png)

## Step 14 — Set WordPress Write Permission

Give the WordPress directory the required write permission.

```bash
sudo chmod -R 775 wordpress
```

![Step 14](screenshots/14_apache_write_permission.png)

## Step 15 — Make Apache the WordPress Owner

Apache needs ownership of the WordPress directory so it can perform the required file operations.

```bash
sudo chown -R apache:apache wordpress
```

![Step 15](screenshots/15_apache_ownership.png)

## Step 16 — Enter WordPress Database Details

Enter the database name, username, password and database host.

![Step 16](screenshots/16_wordpress_database_form.png)

## Step 17 — Enter WordPress Installation Information

Enter the site title and administrator details.

![Step 17](screenshots/17_wordpress_install_info.png)

## Step 18 — Verify Installation Success

Confirm that WordPress has been installed successfully.

![Step 18](screenshots/18_installation_success.png)

## Step 19 — Verify WordPress Tables

After installation, WordPress automatically creates its required tables.

```sql
USE wordpress;
SHOW TABLES;
```

![Step 19](screenshots/19_wordpress_tables.png)

## Step 20 — Open the WordPress Login

Open the WordPress administrator login page.

![Step 20](screenshots/20_wordpress_login.png)

## Step 21 — Verify the WordPress Dashboard

Confirm that the WordPress administration dashboard is working.

![Step 21](screenshots/21_wordpress_dashboard.png)

## Step 22 — Open the Default WordPress Website

Verify the public WordPress website before customization.

![Step 22](screenshots/22_default_wordpress_site.png)

## Step 23 — Select & Activate a Theme

Choose and activate the required WordPress theme.

![Step 23](screenshots/23_theme_selection.png)

## Step 24 — Verify the Final WordPress Website

Confirm that the final themed WordPress website is live.

![Step 24](screenshots/24_final_wordpress_site.png)

---

# 🧠 Key Troubleshooting

### 1. WordPress MySQL Connector Error

**Problem:** WordPress could not communicate with the database because the required PHP MySQL connector was missing.

**Solution:**

```bash
sudo yum install php8.5-mysqlnd.x86_64 -y
```

### 2. WordPress File Write Error

**Problem:** WordPress could not write the required configuration file.

**Solution:**

```bash
sudo chmod -R 775 wordpress
sudo chown -R apache:apache wordpress
```

The ownership command is important because Apache must own the WordPress directory for the required application-level file operations.

### 3. Database Table Verification

After WordPress installation, verify that the tables were created automatically:

```sql
USE wordpress;
SHOW TABLES;
```

---

# 🔄 Complete Deployment Flow

```text
AWS EC2
   ↓
Amazon Linux 2023
   ↓
Apache + PHP-FPM + MariaDB
   ↓
WordPress Files
   ↓
php8.5-mysqlnd
   ↓
wordpress Database
   ↓
Automatic WordPress Tables
   ↓
WordPress Installation
   ↓
WordPress Dashboard
   ↓
Theme Configuration
   ↓
Final Website
```

---

# 💼 Skills Demonstrated

- AWS EC2
- Amazon Linux 2023
- SSH
- Security Groups
- Apache HTTP Server
- PHP-FPM
- PHP MySQL Connector
- MariaDB
- SQL
- Linux permissions
- Linux ownership
- WordPress deployment
- Shell scripting
- Troubleshooting
- Database verification
- WordPress administration

---

# 📁 Repository Structure

```text
aws-wordpress-final/
│
├── README.md
├── architecture_diagram.png
│
└── screenshots/
    ├── .gitkeep
    ├── 01_ec2_instance_details.png
    ├── 02_ssh_login.png
    ├── 03_shell_script_test.png
    ├── 04_shell_script_permissions.png
    ├── 05_ec2_running.png
    ├── 06_services_status.png
    ├── 07_wordpress_download.png
    ├── 08_wordpress_files.png
    ├── 09_mariadb_database.png
    ├── 10_mysql_connector_error.png
    ├── 11_mysql_connector_install.png
    ├── 12_mysql_connector_fixed.png
    ├── 13_wordpress_write_error.png
    ├── 14_apache_write_permission.png
    ├── 15_apache_ownership.png
    ├── 16_wordpress_database_form.png
    ├── 17_wordpress_install_info.png
    ├── 18_installation_success.png
    ├── 19_wordpress_tables.png
    ├── 20_wordpress_login.png
    ├── 21_wordpress_dashboard.png
    ├── 22_default_wordpress_site.png
    ├── 23_theme_selection.png
    └── 24_final_wordpress_site.png
```

---

# 🏆 Final Result

**WordPress was successfully deployed on AWS EC2 using Amazon Linux 2023, Apache, PHP-FPM and MariaDB. The missing PHP MySQL connector was identified and fixed, WordPress file ownership was configured for Apache, the database connection was completed, automatically generated WordPress tables were verified, and the final themed website was successfully validated.**
