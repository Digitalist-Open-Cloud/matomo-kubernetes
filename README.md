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

The Wolfi-based Digitalist Matomo image uses a different runtime user and
configuration layout from the older Alpine-based Digitalist image. Replace
`<wolfi-tag>` below with the image tag you want to run, and configure
`matomo.imagePullSecrets` as well when using a private registry.

### Required overrides

```yaml
matomo:
  image: hub.dglive.net/internal/matomo-cloud:<wolfi-tag>
  runAsUser: 65532
  supervisorUser: nonroot
  supervisorSocketPath: /home/nonroot/supervisord.sock
  phpConfigPath: /etc/php/conf.d/zz-global.ini
  phpFpmConfigPath: /etc/php/php-fpm.d/zz-global.conf
```

Do not combine the Wolfi image with the older image's UID 82 defaults,
`/usr/local/etc/php*` paths, or `www-data` Supervisor configuration.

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
