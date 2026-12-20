# Container Unstable State — Root Cause Analysis

**Observed:** 2026-12-16 13:57 UTC  
**Compose project:** `bestdealsHub`  
**Compose files in use:** `compose.yaml` and `compose.dev.yaml`

## Summary

The original unstable states had two independent configuration causes, not a
shared Docker-host resource problem. Both have now been remediated:

1. **Horizon and Reverb** were missing Composer packages for their Artisan
   commands.
2. **Vite** used a Node-only image, but the Wayfinder plugin invokes
   `php artisan`.

After remediation, Horizon, Reverb, and Vite are all running with zero
restarts, and the homepage returns HTTP 200. Its 500 was caused by a missing
compiled-view cache directory, now created in both the development image and
the existing storage volume.

## Initial incident evidence

- `docker stats --all --no-stream`: the app used about 287 MiB of 15.51 GiB
  (1.81%); PostgreSQL about 27 MiB; Redis about 11 MiB. No observed memory
  pressure.
- `docker ps --all`: Horizon and Reverb were both `Restarting (1)`; Vite was
  `Exited (1)`. The app and Nginx were up, and PostgreSQL and Redis were
  healthy.
- Container inspection reported 41 restarts each for Horizon and Reverb,
  exit code 1, and `OOMKilled=false`.
- Horizon logs repeatedly reported `Command "horizon" is not defined`.
- Reverb logs repeatedly reported there are no commands in the `reverb`
  namespace.
- Vite logs showed `npm ci` completed, then Wayfinder failed to generate types:
  `/bin/sh: 1: php: not found`.
- The effective service commands and images are defined across
  [compose.yaml](./compose.yaml) and [compose.dev.yaml](./compose.dev.yaml).
  At the time of this incident, [composer.json](./composer.json) did not list
  `laravel/horizon` or `laravel/reverb`; the development Vite service used a
  Node-only image. [vite.config.ts](./vite.config.ts) enables the Wayfinder
  plugin.

## Root causes identified before remediation

### Horizon and Reverb

The Compose configuration starts `php artisan horizon` and
`php artisan reverb:start`. At the time of failure, the application
dependencies did not provide those commands, as confirmed by the container
logs. Both services use `restart: unless-stopped`, so each failed process was
started again, producing the repeating `Up`/`Restarting` appearance. This was
a deterministic startup failure, not intermittent load-related instability.

### Vite / Wayfinder

Before remediation, the development Vite service used
`node:24-bookworm-slim` and ran `npm ci && npm run dev`. The Wayfinder plugin
in the Vite configuration invokes `php artisan wayfinder:generate
--with-form`; PHP was not installed in that Node-only container. Dependency
installation succeeded, but Vite then exited during plugin startup.

## Impact

- During the incident, queue processing, Reverb, and the Vite development
  server were unavailable because their services could not start.
- The main PHP-FPM app, Nginx, PostgreSQL, and Redis remained running in the
  initial snapshot. No evidence pointed to host memory exhaustion or OOM
  kills.
- The homepage 500 was resolved by creating the missing Laravel storage
  directories and ensuring PHP-FPM can write to them.

## Applied remediation

- Added `laravel/horizon:^5.52` and `laravel/reverb:^1.15` to
  `composer.json`; Composer locked Horizon 5.52.0 and Reverb 1.15.0 in
  `composer.lock` and installed them into the shared development
  `vendor_data` volume.
- Updated the `development` stage in `docker/php/Dockerfile` to copy Node.js
  24 and npm from `node:24-bookworm-slim`. This is a development-only stage;
  the production runtime image remains unchanged.
- Updated the `vite` service in `compose.dev.yaml` to use the PHP/Node
  development image and mount `vendor_data`, so Wayfinder can invoke Artisan
  with the same dependencies as the other application services.
- Rebuilt the development image and recreated `app`, `horizon`, `reverb`, and
  `vite` using:
  `docker compose -f compose.yaml -f compose.dev.yaml up -d --build --force-recreate app horizon reverb vite`

## Verification

- Compose reports Horizon, Reverb, and Vite as `Up`. Docker inspection showed
  `status=running`, `restart=0`, and `OOMKilled=false` for all three.
- `php artisan horizon:status` reports `Horizon is running.`
- Horizon logs report `Horizon started successfully.` Reverb logs report
  `Starting server on 0.0.0.0:8080 (reverb).`
- The Artisan command list includes Horizon and Reverb commands; `php artisan
  reverb:start --help` succeeds.
- Vite logs show Wayfinder generated action, route, and form-variant types and
  Vite+ reached its ready message. The `/@vite/client` endpoint returned HTTP
  200.
- `composer validate --no-check-publish` reports `composer.json` is valid.
- A request to the Laravel app URL (`http://127.0.0.1:8080/`) returned HTTP
  500 during verification. The container startup fixes are verified, but this
  application-level response remains a separate follow-up.

## Composer hook note

The initial `composer require` installed both packages and completed Laravel
package discovery, but returned a nonzero exit from the existing
`boost:update` post-update hook because Boost has not been installed with
`php artisan boost:install`. The package constraints were then pinned and the
lock metadata refreshed with `--no-scripts`; Composer validation passed. The
Boost setup hook was not changed because it is unrelated to the requested
services.

## Homepage HTTP 500 RCA

**Observed:** 2026-12-16 14:14 UTC  
**Request:** `GET http://127.0.0.1:8080/`

### Finding

Laravel returns an `InvalidArgumentException` with the message
`Please provide a valid cache path.` The resolved `view.compiled` setting is
`false`, and `realpath("storage/framework/views")` also returns `false`.
Inside the app container, `storage/framework` and its `views`, `cache`, and
`sessions` directories are all absent.

Laravel's view compiler throws this exception when its compiled-view cache
path is empty. The missing `storage/framework/views` directory makes the
default `realpath(storage_path('framework/views'))` fail, so Laravel cannot
render the homepage view. This is the direct cause of the HTTP 500.

### Why the directory is missing

The app container mounts the named `app_storage` volume at
`/var/www/html/storage`, which hides the source-tree storage directory. The
development image uses the `development` stage, which does not create Laravel
storage subdirectories. The `mkdir` step in `docker/php/Dockerfile` is only in
the later production `runtime` stage, so it does not initialize this
development volume.

### Applied fix

- Added Laravel storage directory creation and `www-data` ownership to the
  `development` stage in `docker/php/Dockerfile`, so new development storage
  volumes have the required cache, view, session, log, and public-storage
  paths.
- Added `storage/framework/cache/data` to the production runtime directory
  creation as well.
- Initialized the existing `app_storage` volume with the same directories and
  ownership. Rebuilt and recreated `app`, `horizon`, `reverb`, and `vite` with
  `docker compose -f compose.yaml -f compose.dev.yaml up -d --build --force-recreate app horizon reverb vite`.

### Verification

- `config('view.compiled')` resolves to
  `/var/www/html/storage/framework/views`.
- `www-data` can write to `storage/framework/views`,
  `storage/framework/cache/data`, and `storage/framework/sessions`.
- `GET http://127.0.0.1:8080/` returns HTTP 200 after the volume fix and again
  after rebuilding/recreating the services.
- App, Horizon, Reverb, and Vite are all running with zero restarts and no OOM
  kills. `docker compose ... config -q` passes.

**Status:** Root cause fixed and verified.

## Conclusion

The Horizon/Reverb dependency gap, Vite PHP runtime mismatch, and homepage
compiled-view cache path are all corrected. The homepage returns HTTP 200, and
the relevant containers remain running without restarts. No resource-limit
changes were indicated.
