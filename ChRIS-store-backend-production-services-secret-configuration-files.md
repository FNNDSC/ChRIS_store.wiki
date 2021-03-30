## Abstract

This page describes the configuration files required by the production deployment of the ChRIS store backend services. Those files can contain secret variables such as API keys and authentication passwords as well as other configuration variables.

## Currently required files

* ``.chris_store.env``
* ``.chris_store_db.env``
* ``.swift_service.env``

Those files should be copied within a ``secrets`` folder created inside the source of the repo, like:

```bash
git clone https://github.com/FNNDSC/ChRIS_store
cd ChRIS_store
mkdir secrets
```

## Secret configuration file options

### ``.chris_store.env``

```bash
DJANGO_SETTINGS_MODULE=config.settings.production
DJANGO_ALLOWED_HOSTS=*
DJANGO_SECRET_KEY="key1"
DJANGO_CORS_ORIGIN_ALLOW_ALL=true
DJANGO_CORS_ORIGIN_WHITELIST=babymri.org
DJANGO_SECURE_PROXY_SSL_HEADER=
DJANGO_USE_X_FORWARDED_HOST=false
DATABASE_HOST=chris_store_db
DATABASE_PORT=3306
SWIFT_AUTH_URL=http://swift_service:8080/auth/v1.0
SWIFT_CONTAINER_NAME=store_users
```

### ``.chris_store_db.env``

```bash
MYSQL_ROOT_PASSWORD=password1
MYSQL_DATABASE=chris_store
MYSQL_USER=chris
MYSQL_PASSWORD=password2
```

### ``.swift_service.env``

```bash
SWIFT_USERNAME=chris:chris1234
SWIFT_KEY=testing
```

## Reverse Proxy Settings

If the app is behind a reverse-proxy to enable HTTPS upgrade, in `.chris_store.env` set

```
DJANGO_SECURE_PROXY_SSL_HEADER=HTTP_X_FORWARDED_PROTO,https
DJANGO_USE_X_FORWARDED_HOST=true
