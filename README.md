# Readme

Helm chart for running Matomo.

## Professional support

We try to provide general community support in the issue queue, but for professional support, please contact <matomo@digitalist.com>.

## Version 12.x

Experimental support for Gateway API added.
Also a lot fixes for best practices. And a lot of more, please see [Change log](CHANGELOG.md)


## Dependencies

You need MySQL or MariaDB running, in the cluster our outside, also we recommend to use Redis/Valkey for Queuedtracking and caching.

We publish [Matomo images on docker hub](https://hub.docker.com/r/digitalist/matomo/tags) - that could be used in this chart - you can also use your own docker images.

## Install

We recommend to use the OCI registry, [hosted at docker hub](https://hub.docker.com/r/digitalist/matomo/).

### OCI

```sh
oci://registry-1.docker.io/digitalist/matomo
```

Download values so you can override it with your own changes.

```sh
helm show values oci://registry-1.docker.io/digitalist/matomo > overrides.yaml

```

Add your overrides add deploy Matomo:

```sh
helm upgrade -i --namespace=mynamespace -f overrides.yaml -i matomo oci://registry-1.docker.io/digitalist/matomo
```

## Running the Wolfi-based Matomo image

The chart defaults match the Wolfi-based Digitalist Matomo image: UID 65532,
the `nonroot` Supervisor user and PHP configuration under `/etc/php`.

### Using the older Alpine-based image

The older image uses a different runtime user and configuration layout.
Override the defaults to keep running it:

```yaml
matomo:
  image: digitalist/matomo:<tag>
  runAsUser: 82
  supervisorUser: www-data
  supervisorSocketPath: /home/www-data/supervisord.sock
  phpConfigPath: /usr/local/etc/php/conf.d/zz-global.ini
  phpFpmConfigPath: /usr/local/etc/php-fpm.d/zz-global.conf
  installCommand: ./console plugin:activate ExtraTools && ./console matomo:install --install-file=/tmp/matomo/install.json --force --do-not-drop-db
```

The older image does not load the ExtraTools commands on its own, hence the
`plugin:activate` step in `installCommand`. That step fails once on every
fresh pod and succeeds when the init container is restarted.

Do not mix the settings of one image with the other.

### Migrating an existing TagManager JS volume

If `matomo.tagManagerRegenerate` is enabled and the shared PVC contains files
from the old image, also enable the one-time ownership migration:

```yaml
matomo:
  tagManagerRegenerate:
    enabled: true
    fixOwnership: true
    legacyUID: 82 # UID used by the previous image; change if yours differs.
```

The migration runs before the regenerator starts and changes only files owned
by `legacyUID`, using UID 0 with only the `CHOWN` capability. Target ownership
comes from `matomo.runAsUser` and `matomo.tagManagerRegenerate.fsGroup`. The
storage driver must allow that init container to change file ownership. Keep
`fixOwnership: false` for fresh volumes, and disable it again after existing
volumes have been migrated.

### Cache compatibility during migration

Wolfi's PHP image adds `igbinary`, which Matomo's Redis cache backend selects
automatically in place of the PHP serializer used by the older image. Clear
Matomo's external cache during the rollout to prevent old serialized arrays
from being returned as strings:

```sh
./console extra:clear-external-cache
```

Run this inside a Matomo container and use the same environment as the
deployment. Do not `FLUSHALL` Valkey/Redis: queued tracking uses database 0 by
default and may contain live tracking data. The Matomo cache defaults to
database 1. The same cache consideration applies when rolling back to an image
without `igbinary`.

## Development

Generate helm schema:

```shell
helm-schema --chart-search-root charts/matomo --helm-docs-compatibility-mode --no-dependencies --skip-auto-generation required
```

Generate helm docs:

```shell
cd charts/matomo
helm-docs
```
