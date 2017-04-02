This wiki page explains how to deploy the PHP version of the badge provider.

## Requirements
Deploying requires `git`, `docker` and `docker-compose`, latest version if possible.

## Steps to deploy

Clone the project in the directory of you choice
```sh
git clone https://github.com/brackets-extension-badges/badge-provider-php
cd badge-provider-php
```

Create your `.env` at the root of the project using the provided `.env.example`.
Choose a 32 characters `APP_KEY`, and a secret string for `UPDATE_SECRET`

The following commands will do that for you:
```sh
cp .env.example .env
APP_KEY=$(cat /dev/urandom | tr -dc 'a-zA-Z0-9' | fold -w 32 | head -n 1)
SECRET=$(cat /dev/urandom | tr -dc 'a-z0-9' | fold -w 16 | head -n 1)
sed -i "s/\[RANDOM KEY HERE\]/$APP_KEY/g" .env
sed -i "s/\[SECRET STRING HERE\]/$SECRET/g" .env
```

Add the Laradock submodule, then replace docker-compose.yml with the one in `/docker`
```sh
git submodule add https://github.com/Laradock/laradock.git
rm laradock/docker-compose.yml
cp docker/docker-compose.yml.example laradock/docker-compose.yml
```

Run your docker containers, then edit some stuff so they can work well.
Building the containers can take a few minutes.
```sh
cd laradock
docker-compose up -d nginx mysql
docker-compose exec mysql sh -c "sed -i '/user/d' /etc/mysql/startup"
docker-compose restart mysql
docker-compose exec workspace sh -c '
    echo "{}" > storage/app/list.json && chmod -R 777 storage'
```

Install composer dependencies
```sh
docker-compose exec workspace sh -c 'composer install'
```

Create tables and fill database
```sh
docker-compose up -d nginx mysql
docker-compose exec workspace sh -c 'php artisan migrate && php artisan data:update'
```

Your badge provider is now working!

You can force the data update by visiting `http://your_server_url/update/UPDATE_SECRET`, where `UPDATE_SECRET` is the secret string from your `.env`.


## Additional steps

Add the following cron job to run docker after boot (replace `DIR` with the directory of the project)
```sh
@reboot cd DIR/laradock && docker-compose up -d nginx mysql
```

Add the following cron job to update data every hour (replace `DIR` with the directory of the project)
```sh
0 * * * * cd DIR/laradock && docker-compose exec workspace sh -c 'php artisan data:update'
```

## Automatic deployment

You can run the badge provider on a new server right now, for free, during 2 hours.

Just go on [dply.co](https://dply.co/b/iIDjdN8z), choose a server name, location, and keep Ubuntu 16.04.

Click on *create server* and wait a few minutes. The installation is logged into `/root/install.log', and your server will start on port 80 when ready.
