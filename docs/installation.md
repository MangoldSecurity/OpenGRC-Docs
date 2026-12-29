
# OpenGRC Installation Guide

This guide walks you through setting up **OpenGRC**, a Laravel 13 application built with Filament 4, from cloning the repository to running the application on your local environment.

## Prerequisites

Before you begin, make sure your system meets the following minimum requirements:

- **PHP**: 8.4 or higher
    - Required extensions: `bcmath`, `ctype`, `curl`, `dom`, `fileinfo`, `gd`, `iconv`, `intl`, `mbstring`, `openssl`, `pdo`, `simplexml`, `sodium`, `tokenizer`, `xml`, `xmlreader`, `zip`
    - Database extension: `pdo_mysql` for MySQL or MariaDB, `pdo_sqlite` for SQLite
    - Many of these come with PHP itself. [Installing the prerequisites on Ubuntu 24.04](#installing-the-prerequisites-on-ubuntu-2404) lists the packages to add
- **Composer**: 2.5 or higher
- **Node.js**: 20.19 or higher in the 20 series, or 22.12 or higher
- **npm**: 9 or higher
- **MySQL or SQLite3**: 5.7 or higher (or MariaDB 10.3 or higher) or SQLite 3
  - **Note**: If you are using MySQL, you will need to create the database FIRST before running the installer. SQLite is perfectly fine for small installations and test environments and requires no additional setup.

You can verify your current versions, and list the PHP extensions you have with `php -m`, by running the following commands:

```
php -v
php -m
composer --version
node -v
npm -v
mysql --version
```

If any of the requirements are not met, install or update the software accordingly.

!!! warning "PDF reports need the GD extension"
    OpenGRC installs without `gd`, but audit reports and other PDFs that contain images then fail with "The PHP GD extension is required, but is not installed." To fix an existing Ubuntu server, run `sudo apt-get install php8.4-gd`, then restart PHP-FPM with `sudo systemctl restart php8.4-fpm`, or Apache if it runs PHP itself.

### Installing the Prerequisites on Ubuntu 24.04

Ubuntu 24.04 comes with PHP 8.3 and Node.js 18, which are too old for OpenGRC. These commands add the package sources for newer versions and install everything except a web server and MySQL:

```bash
# PHP 8.4 and the extensions OpenGRC needs
sudo apt-get update
sudo apt-get install -y software-properties-common curl git unzip
sudo add-apt-repository -y ppa:ondrej/php
sudo apt-get update
sudo apt-get install -y php8.4-cli php8.4-fpm php8.4-bcmath php8.4-curl php8.4-gd \
  php8.4-intl php8.4-mbstring php8.4-mysql php8.4-sqlite3 php8.4-xml php8.4-zip

# Node.js 22 and npm
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt-get install -y nodejs

# Composer
curl -sS https://getcomposer.org/installer | sudo php -- --install-dir=/usr/local/bin --filename=composer
```

---

## Step 1: Clone the OpenGRC Repository

To get started, clone the **OpenGRC** repository from GitHub to your local environment.

```
git clone https://github.com/LeeMangold/OpenGRC.git
```

Navigate into the project directory:

```
cd OpenGRC
```

---

## Step 2: Run the Installer

An installer is available to help you set up OpenGRC quickly. Run the following command to start the installation process:

```
bash install.sh
```
This will run a number of commands, download the necessary dependencies, and set up the application for you. 

Note: If you need to run this command again, you must delete the database information first by either deleting the databases/opengrc.sqlite file or dropping/recreating your database. If you don't you will encounter errors.

### (Alternative) Unattended Installation ###
If you would like to install with all defaults, using sqlite, admin@example.com/password, you may do the following:
```
composer install
php artisan opengrc:install --unattended
```

Everyone can look up this default password, so change it as soon as you sign in.

---

## Step 3: Set Permissions

The file permissions set by the installer are more permissive than necessary, but are in place for ease of installation. You should review the ./set_permissions file, adjust as necessary for your chosen webserver environment, and run it to set the correct permissions for your environment. The set_permissions script is provided as a helpful utility, not as a security tool.

---

## Step 4: Log In!
After configuring for your web server, you are now able to log in to your OpenGRC instance using the username and password set during the installation process.

### Create a New User

```bash
php artisan opengrc:create-user
```

This interactive command will prompt you for user details including name, email, and password.

### Reset a User's Password

```bash
php artisan opengrc:reset-password
```

This command allows you to reset the password for an existing user.

---

## Step 5: Configure the Queue Worker

OpenGRC uses Laravel's queue system for background processing of tasks such as sending emails, processing imports, and running scheduled jobs. You must run a queue worker for these features to function properly.

For development or testing, you can run the queue worker manually:

```bash
php artisan queue:work
```

**For production environments**, you should use a process manager like Supervisor to keep the queue worker running continuously. See the [Queue Worker Configuration](queue-worker.md) guide for detailed setup instructions, including Supervisor configuration and common pitfalls.

---

# Docker Installation

The repository includes a `docker-compose.yml` that runs OpenGRC with a MySQL 8.0 database. You need Docker with the Compose plugin.

!!! warning "Already running OpenGRC in Docker?"
    Read [Updating a Docker installation](updating.md#updating-a-docker-installation) before you pull the latest code. Older versions did not keep uploaded files in a volume, so you must copy them out first.

## Step 1: Get the Code

```bash
git clone https://github.com/LeeMangold/OpenGRC.git
cd OpenGRC
```

## Step 2: Create the Settings File

```bash
install -m 600 .env.compose.example .env
```

Open `.env` and fill in the blank values. There are no default passwords, and OpenGRC will not start until these are set:

| Variable | Description |
|----------|-------------|
| `APP_KEY` | Encrypts stored secrets. Generate it with `echo "base64:$(openssl rand -base64 32)"` |
| `DB_PASSWORD` | Password for the OpenGRC database user. Generate it with `openssl rand -hex 24` |
| `DB_ROOT_PASSWORD` | Password for the MySQL root user. Generate a different one the same way |
| `ADMIN_EMAIL` | Email address of the first administrator |
| `ADMIN_PASSWORD` | Password of the first administrator, at least 12 characters. You choose a new one when you first sign in |

Put single quotes around a value that contains `$`, `#` or spaces.

!!! warning "Back up your APP_KEY"
    Keep a copy of `APP_KEY` somewhere safe and don't change it. Data encrypted with a lost key can't be recovered.

`ADMIN_EMAIL` and `ADMIN_PASSWORD` are only used to create the first account. `DB_PASSWORD` and `DB_ROOT_PASSWORD` are only applied when the database is first created. Changing any of them in `.env` later does not change the existing account or database.

## Step 3: Start OpenGRC

```bash
docker compose up -d --build
```

The first start takes several minutes while the image is built and the database is created. Follow the progress with `docker compose logs -f app`.

Then open `http://localhost:8080` and sign in with the administrator email and password you chose. OpenGRC then asks you to set a new password.

## Optional Settings

These also go in `.env`:

| Variable | Default | Description |
|----------|---------|-------------|
| `APP_URL` | `http://localhost:8080` | The address people use to open OpenGRC |
| `APP_ENV` | `local` | Set to `production` once OpenGRC is served over HTTPS. Any value other than `local` makes OpenGRC generate `https://` links |
| `APP_BIND` | `127.0.0.1` | The network interface to listen on |
| `APP_PORT` | `8080` | The port to listen on |
| `TRUSTED_PROXIES` | `private_ranges` | The proxies allowed to report a visitor's IP address, as a comma separated list of addresses and ranges. `private_ranges` covers proxies on the same machine or a private network |
| `APP_DEBUG` | `false` | Shows detailed error screens. Leave it off, because they can expose secrets |

Run `docker compose up -d` after changing them.

## Giving Other People Access

By default, only the machine running Docker can connect. The container serves plain HTTP, so don't open its port to the network directly. Instead:

1. Run a reverse proxy or web application firewall (WAF) that handles HTTPS on the same machine, and point it at `http://127.0.0.1:8080`.
2. Set `APP_URL` to the `https://` address and `APP_ENV` to `production`.
3. If the proxy or WAF connects from a public address, as cloud WAFs do, add its address ranges to `TRUSTED_PROXIES`, for example `TRUSTED_PROXIES=private_ranges,203.0.113.0/24`. Without this, every visitor appears to come from the proxy.
4. Keep OpenGRC on an internal network, or behind a VPN or zero-trust access. We don't recommend hosting it on the open internet.

If the proxy runs on a different machine, set `APP_BIND` to an address the proxy can reach, and use a firewall to allow connections from the proxy only.

## Where Data Is Stored

| Volume | Contents |
|--------|----------|
| `opengrc_db` | The MySQL database |
| `opengrc_storage` | Uploaded evidence and documents |

Both survive restarts and rebuilds. Back up both, along with `.env`. Running `docker compose down -v` deletes them permanently.

## Using Your Own MySQL Server

To use an existing MySQL database, build the image and run the container without Compose. Create an empty database first.

```bash
docker build -t opengrc .
docker run -d -p 127.0.0.1:8080:80 \
  -e APP_KEY='base64:your-generated-key' \
  -e APP_URL=http://localhost:8080 \
  -e APP_ENV=local \
  -e DB_CONNECTION=mysql \
  -e DB_HOST=your-mysql-host \
  -e DB_PORT=3306 \
  -e DB_DATABASE=opengrc \
  -e DB_USERNAME=opengrc_user \
  -e DB_PASSWORD='your-database-password' \
  -e ADMIN_EMAIL=you@example.com \
  -e ADMIN_PASSWORD='at-least-12-characters' \
  -v opengrc_storage:/var/www/html/storage/app \
  --name opengrc opengrc
```

The Docker image needs MySQL. SQLite is only supported when you install OpenGRC directly onto a server.

## Container Features

The Docker image is based on Ubuntu 24.04 and includes:

- **PHP 8.4** with FPM
- **Apache 2**
- **Cron** configured for Laravel scheduled tasks
- **Health checks** via HTTP on port 80

The image does not include a web application firewall. Put your own in front of it.

## Health Check

```bash
docker compose ps
```

The `app` service shows `healthy` once OpenGRC is responding.
