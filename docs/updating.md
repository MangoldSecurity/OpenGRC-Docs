
# Updating OpenGRC

Updating OpenGRC can be done manually or using the update script (Linux only). The update process described below will update and configure all changes that have been pushed into production for OpenGRC. It also installs the dependency versions that ship with each update, which include security patches, so update often.

Back up your database and `.env` file before you update. If you use Docker, see [Updating a Docker installation](#updating-a-docker-installation) instead.

**Using the update script is highly recommended!**

!!! warning "Updating from a version before 1.1.0"
    Version 1.1.0 fixes several security problems and needs a few checks afterwards, such as reviewing your vendor portal accounts and your `.env` file. Some people may also lose buttons they had before, because every action now checks a permission. Read the [1.1.0 release notes](https://github.com/LeeMangold/OpenGRC/releases/tag/v1.1.0) before you update.

!!! warning "Behind a cloud WAF or proxy?"
    OpenGRC only accepts visitor IP addresses from proxies it trusts. By default, those are proxies on the same machine or a private network. If yours connects from a public address, add its address ranges to `TRUSTED_PROXIES` in `.env` before you update, for example `TRUSTED_PROXIES=private_ranges,203.0.113.0/24`. Otherwise all visitors appear to come from the proxy and share one rate limit.

### Automated Process (Linux Only)
From the ***installation path***, simply run 
```shell
./update.sh
``` 

The script runs `git stash` first, so local changes to OpenGRC's own files are set aside and not restored. For details on exactly what this does, refer to the Manual Process below.

The first time you update to 1.1.0 or later, your old copy of the script runs. Run `php artisan opengrc:rotate-default-admin-password` yourself afterwards. Later updates do it for you.

### Manual Process
In cases where automated update is not desired or possible, the following can be performed from the ***installation path***. The updater script performs the same steps, except for setting permissions

1. Pull the latest code updates
```shell
git pull
```

2. Install the PHP dependencies
```shell
composer install
```

3. Update the database
```shell
php artisan migrate
```

4. Replace any account password that is still a published default. The new password is shown only once
```shell
php artisan opengrc:rotate-default-admin-password
```

5. Build all the front-end dependencies
```shell
npm install
npm run build
```

6. Set Permissions properly
```shell
./set_permissions
```

7. Clear caches
```shell
php artisan cache:clear
```

## Updating a Docker Installation

Back up your database, uploads and `.env` file, then run these from the OpenGRC folder:

```shell
git pull
docker compose up -d --build
```

The container updates the database when it starts.

### Moving from an Older docker-compose.yml

Older versions of `docker-compose.yml` had fixed passwords, turned debug mode on and did not keep uploaded files in a volume. If your `docker-compose.yml` contains `ADMIN_PASSWORD: admin123`, follow these steps once.

!!! warning "Copy your uploads before you pull"
    Uploaded evidence and documents are inside the old container. They are deleted when the container is replaced.

1. Copy your uploads out of the running container:
```shell
docker compose cp app:/var/www/html/storage/app ./opengrc-uploads
```

2. Pull the latest code:
```shell
git pull
```

3. Add the settings from `.env.compose.example` to your existing `.env`:
    - Keep your current `APP_KEY`. With a different key, encrypted settings can't be read.
    - Set `DB_PASSWORD` to `opengrc_password` and `DB_ROOT_PASSWORD` to `rootpassword`. The old file created your database with these.
    - Compose requires `ADMIN_EMAIL` and `ADMIN_PASSWORD`, but they don't change an account that already exists.

4. Rebuild and start OpenGRC:
```shell
docker compose up -d --build
```

5. Restore your uploads:
```shell
docker compose cp ./opengrc-uploads/. app:/var/www/html/storage/app/
docker compose exec app chown -R www-data:www-data storage/app
```

6. If an account still used a published default password, such as `admin123`, OpenGRC replaced it when it started. That account's API tokens stop working, so create new ones. If other people could reach OpenGRC while it had the default password, look for administrator accounts and API tokens you did not create. Read the new password in the log, then sign in and choose your own:
```shell
docker compose logs app
```

7. Change the old database passwords in MySQL, then set the new ones in `.env` and run `docker compose up -d`:
```shell
docker compose exec db mysql -u root -p
```
```sql
ALTER USER 'opengrc_user'@'%' IDENTIFIED BY 'new-database-password';
ALTER USER 'root'@'localhost' IDENTIFIED BY 'new-root-password';
ALTER USER 'root'@'%' IDENTIFIED BY 'new-root-password';
```

OpenGRC now accepts connections only from the machine running Docker. If other people use it, see [Giving Other People Access](installation.md#giving-other-people-access).
