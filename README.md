# implementation-sample-api-php

This is a SaaS implementation sample using the SaaSus SDK

See the documentation [API implementation using SaaS Platform](https://docs.saasus.io/ja/docs/implementation-guide/implementing-authentication-using-saasus-platform-apiserver)

## Run PHP API

```
git clone git@github.com:saasus-platform/implementation-sample-api-php.git
cd ./implementation-sample-api-php
```

```
cp .env.example .env
vi .env

# Set Env for SaaSus Platform API
# Get it in the SaaSus Admin Console
SAASUS_SAAS_ID="xxxxxxxxxx"
SAASUS_API_KEY="xxxxxxxxxx"
SAASUS_SECRET_KEY="xxxxxxxxxx"
SAASUS_AUTH_MODE="api"

# Save and exit
```

```
# Build the image
docker compose build

# Install dependencies and generate the application key
# (use `run --rm` so these work before the app container can start)
docker compose run --rm app composer install
docker compose run --rm app composer update saasus-platform/saasus-sdk-php --with-dependencies
docker compose run --rm app php artisan key:generate

# Start the containers
docker compose up -d
```

Once the containers are running, you can enter the app container with:

```
docker exec -it implementation-sample-api-php-app-1 bash
```

## Temporary dependency exception

`composer.json` temporarily allows the update of `jane-php/open-api-runtime`
despite advisory `PKSA-wx46-xs88-8np6`. The advisory remains visible in
`composer audit`. The current SaaSus PHP SDK requires a Jane 7.x runtime,
which is affected by the advisory; the fixed runtime version is outside that
requirement. Remove this exception after upgrading to an SDK that supports a
fixed runtime, and update the dependencies.

The Docker image uses PHP 8.1 as a temporary measure for running the sample.
PHP 8.1 is no longer supported and should not be used for production.

## Production Note

When deploying to production, ensure that OPcache is enabled in your PHP configuration for optimal performance.
