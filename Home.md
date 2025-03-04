# Guide to Install Frappe / ERPNext in Ubuntu 22.04 LTS

This guide provides step-by-step instructions to install Frappe Bench and deploy ERPNext on Ubuntu 22.04 LTS. Follow the steps carefully to set up your environment.

## Table of Contents

- [Pre-requisites](#pre-requisites)
- [Step 1: Update Server](#step-1-update-server)
- [Step 2: Create a New User](#step-2-create-a-new-user)
- [Step 3: Install Git](#step-3-install-git)
- [Step 4: Install software-properties-common](#step-4-install-software-properties-common)
- [Step 5: Install python3-dev and python3-venv](#step-5-install-python3-dev-and-python3-venv)
- [Step 6: Install setuptools and pip](#step-6-install-setuptools-and-pip)
- [Step 7: Install Redis Server](#step-7-install-redis-server)
- [Step 8: Install wkhtmltopdf](#step-8-install-wkhtmltopdf)
- [Step 9: Install MariaDB](#step-9-install-mariadb)
- [Step 10: Install MySQL Development Files](#step-10-install-mysql-development-files)
- [Step 11: Configure MariaDB for Unicode](#step-11-configure-mariadb-for-unicode)
- [Step 12: Install Node.js](#step-12-install-nodejs)
- [Step 13: Install NPM and Yarn](#step-13-install-npm-and-yarn)
- [Step 14: Bench Installation](#step-14-bench-installation)
- [Step 15: Setup Frappe-Bench Environment](#step-15-setup-frappe-bench-environment)
- [Step 16: ERPNext Installation on Frappe Environment](#step-16-erpnext-installation-on-frappe-environment)
- [Step 17: Production Deployment](#step-17-production-deployment)
- [Step 18: ERPNext SSL Installation with Nginx](#step-18-erpnext-ssl-installation-with-nginx)
- [Step 19: Troubleshooting Permissions (Optional)](#step-19-troubleshooting-permissions-optional)
- [Step 20: Fix JS and CSS Loading (Optional)](#step-20-fix-js-and-css-loading-optional)
- [Optional Modules Installation](#optional-modules-installation)
- [Thank You](#thank-you)

---

## Pre-requisites

Ensure the following software is installed on your server:

- **Python**: 3.10+
- **Node.js**: 18
- **Redis**: For caching and real-time updates
- **MariaDB**: 10.6.x (database backend)
- **Yarn**: 1.12+ (JavaScript dependency manager)
- **pip**: 22+ (Python dependency manager)
- **wkhtmltopdf**: Version 0.12.6 (with patched Qt for PDF generation)
- **cron**: For scheduled jobs (e.g., certificate renewal, backups)
- **NGINX**: For proxying multitenant sites in production

---

## Step 1: Update Server

Update and upgrade your Ubuntu packages:

```bash
sudo apt update && sudo apt upgrade -y
Check your current timezone:

bash
Copy
date
Set the correct timezone (example: Asia/Kolkata):

bash
Copy
sudo timedatectl set-timezone "Asia/Kolkata"
To list available timezones:

bash
Copy
timedatectl list-timezones
Reboot the server after the update:

bash
Copy
sudo reboot

## Step 2: Create a New User
For production, avoid using usernames like frappe or erpnext. Here we create a new user named erpnext:

bash
Copy
sudo adduser erpnext
sudo usermod -aG sudo erpnext
su - erpnext

## Step 3: Install Git
Install Git for version control:

bash
Copy
sudo apt install git -y

## Step 4: Install software-properties-common
Install this package to manage additional repositories:

bash
Copy
sudo apt install software-properties-common -y
If prompted with "Override local changes to /etc/pam.d/common-*?" select No.

Optional: Add the deadsnakes PPA for newer Python versions:

bash
Copy
sudo add-apt-repository ppa:deadsnakes/ppa -y
sudo apt update

## Step 5: Install python3-dev and python3-venv
These packages provide Python headers and virtual environment support:

bash
Copy
sudo apt install python3-dev python3-venv -y
Step 6: Install setuptools and pip
Install Python's package management tools:

bash
Copy
sudo apt install python3-setuptools python3-pip -y
Step 7: Install Redis Server
Install Redis, a prerequisite for ERPNext caching and real-time updates:

bash
Copy
sudo apt install redis-server -y
Step 8: Install wkhtmltopdf
Install wkhtmltopdf to enable PDF generation:

Install dependencies:

bash
Copy
sudo apt install xvfb libfontconfig1 fontconfig libxrender1 xfonts-base xfonts-75dpi -y
For amd64 systems, run:

bash
Copy
wget https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_amd64.deb && \
sudo dpkg -i wkhtmltox_0.12.6.1-3.jammy_amd64.deb && \
sudo cp /usr/local/bin/wkhtmlto* /usr/bin/ && \
sudo chmod a+x /usr/bin/wk* && \
sudo rm wk* && \
sudo apt --fix-broken install -y
For ARM64 systems, refer to the official documentation for equivalent commands.

Step 9: Install MariaDB
Install MariaDB server and client:

bash
Copy
sudo apt install mariadb-server mariadb-client -y
Secure your MariaDB installation:

bash
Copy
sudo mysql_secure_installation
Follow the prompts:

Press Enter for current password.
Choose Y for Unix socket authentication.
Set a new root password.
Remove anonymous users.
Disallow remote root login (unless remote access is needed).
Remove the test database.
Reload privilege tables.
Step 10: Install MySQL Development Files
Install the MySQL/MariaDB development files:

bash
Copy
sudo apt install libmysqlclient-dev -y
Step 11: Configure MariaDB for Unicode
Edit the configuration files to use Unicode encoding.

Modify the server configuration:

bash
Copy
sudo nano /etc/mysql/mariadb.conf.d/50-server.cnf
Change:

ini
Copy
collation-server = utf8mb4_general_ci
To:

ini
Copy
collation-server = utf8mb4_unicode_ci
Update my.cnf:

bash
Copy
sudo nano /etc/mysql/my.cnf
Ensure it contains:

ini
Copy
[mysqld]
character-set-client-handshake = FALSE
character-set-server = utf8mb4
collation-server = utf8mb4_unicode_ci
bind-address = 127.0.0.1

[mysql]
default-character-set = utf8mb4
Restart MariaDB:

bash
Copy
sudo service mysql restart
Step 12: Install Node.js
Install Node.js using NVM:

bash
Copy
sudo apt install curl && \
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/master/install.sh | bash && \
source ~/.profile && \
nvm install 18
Verify the installation:

bash
Copy
node -v
Step 13: Install NPM and Yarn
Install NPM and Yarn:

bash
Copy
sudo apt install npm
sudo npm install -g yarn
Step 14: Bench Installation
Install the bench CLI tool to manage Frappe deployments:

bash
Copy
sudo -H pip install frappe-bench
Step 15: Setup Frappe-Bench Environment
Initialize the bench environment. To install ERPNext Version 14 (the stable branch), run:

bash
Copy
bench init frappe-bench --verbose --frappe-branch version-14
Then, navigate to the bench directory:

bash
Copy
cd frappe-bench
Step 16: ERPNext Installation on Frappe Environment
Get the ERPNext app (Version 14):

bash
Copy
bench get-app erpnext --branch version-14
Install the mandatory Payments app:

bash
Copy
bench get-app payments --branch version-14
Create a new site:

bash
Copy
bench new-site erp.YOURDOMAIN.COM
Install ERPNext on the site:

bash
Copy
bench --site erp.YOURDOMAIN.COM install-app erpnext
Set the site as the default and start the bench:

bash
Copy
bench use erp.YOURDOMAIN.COM
bench start
Make sure your subdomain (e.g., erp.YOURDOMAIN.COM) is correctly configured in your DNS.

Step 17: Production Deployment
For a production setup, run the following to configure Supervisor and NGINX.

Automatic Method
Run this command twice:

bash
Copy
sudo bench setup production $USER
Manual Method
Setup Bench Supervisor
bash
Copy
sudo apt -y install supervisor
bench setup supervisor
sudo ln -s `pwd`/config/supervisor.conf /etc/supervisor/conf.d/frappe-bench.conf
Setup Bench NGINX
bash
Copy
bench setup nginx
sudo ln -s `pwd`/config/nginx.conf /etc/nginx/conf.d/frappe-bench.conf
After this, your site should be available on port 80.

Step 18: ERPNext SSL Installation with Nginx
Set up SSL certificates with Let's Encrypt.

Enable multitenant DNS:

bash
Copy
bench config dns_multitenant on
Install necessary Python packages:

bash
Copy
sudo pip install -U pyOpenSSL cryptography
sudo pip install certbot
Setup Let's Encrypt for your domain:

bash
Copy
sudo bench setup lets-encrypt erp.YOURDOMAIN.COM
For custom domains:

bash
Copy
sudo -H bench setup lets-encrypt tranqvillas.com --custom-domain www.tranqvillas.com
If you encounter errors such as "Some challenges have failed", ensure ports 80 and 443 are open:

bash
Copy
sudo iptables -I INPUT 6 -m state --state NEW -p tcp --dport 80 -j ACCEPT
sudo iptables -I INPUT 6 -m state --state NEW -p tcp --dport 443 -j ACCEPT
sudo netfilter-persistent save
sudo systemctl restart nginx
Step 19: Troubleshooting Permissions (Optional)
If you encounter an Error 13 during bench restart (Permission denied):

Add your user to the supervisor group:

bash
Copy
sudo addgroup supervisor
sudo usermod -aG supervisor erpnext
Log out and log back in, then edit /etc/supervisor/supervisord.conf:

bash
Copy
sudo nano /etc/supervisor/supervisord.conf
In the [unix_http_server] section, ensure it looks like:

ini
Copy
[unix_http_server]
file=/var/run/supervisor.sock   ; path to the socket file
chmod=0760                      ; socket file mode
chown=erpnext:erpnext
Restart services:

bash
Copy
sudo service supervisor restart
sudo supervisorctl stop all
sudo bench setup production erpnext
Step 20: Fix JS and CSS Loading (Optional)
If JavaScript and CSS files do not load on the login page, adjust permissions:

bash
Copy
sudo chmod o+x /home/$USER
If you encounter spawn errors on bench restart:

bash
Copy
bench setup socketio && \
bench setup supervisor && \
bench setup redis && \
sudo supervisorctl reload
Optional Modules Installation
To install additional modules, run the following commands (open a new terminal window):

bash
Copy
bench get-app --branch version-14 india_compliance https://github.com/resilient-tech/india-compliance
bench --site erp.YOURDOMAIN.COM install-app india_compliance

bench get-app hrms --branch version-14
bench --site erp.YOURDOMAIN.COM install-app hrms

bench get-app chat
bench --site erp.YOURDOMAIN.COM install-app chat

bench get-app desk_navbar_extended https://github.com/gavindsouza/desk-navbar-extended
bench --site erp.YOURDOMAIN.COM install-app desk_navbar_extended

bench get-app persona https://github.com/iptelephony/persona
bench --site erp.YOURDOMAIN.COM install-app persona

bench get-app print_designer
bench --site erp.YOURDOMAIN.COM install-app print_designer

bench get-app builder
bench --site erp.YOURDOMAIN.COM install-app builder

bench get-app --branch version-14 it_management https://github.com/phamos-eu/it_management
bench --site erp.YOURDOMAIN.COM install-app it_management

bench get-app raven https://github.com/The-Commit-Company/Raven
bench --site erp.YOURDOMAIN.COM install-app raven

bench get-app helpdesk
bench --site erp.YOURDOMAIN.COM install-app frappedesk  # Not recommended on same site

bench get-app insights
bench --site erp.YOURDOMAIN.COM install-app insights    # Not recommended on same site

bench get-app drive
bench --site erp.YOURDOMAIN.COM install-app drive       # Not recommended on same site
Thank You
Thank you for using this guide. Feel free to update or extend this Wiki page as needed.