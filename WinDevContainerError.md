# Dev Container startup error: Vite and Wayfinder

## Summary

The Dev Container configuration and merged Compose configuration are valid.
The startup failure was caused by the `vendor_data` named volume being empty
when Vite started, not by an invalid Windows path or a missing Laravel storage
directory.

Vite's Laravel Wayfinder plugin runs `php artisan wayfinder:generate
--with-form` during startup. Since Composer dependencies were not yet present
in the mounted `vendor` directory, that command failed and the Vite container
exited.

## Configuration and volume layout

The Dev Container combines `compose.yaml` and `compose.dev.yaml`, and uses
`/var/www/html` as its workspace. The development Compose configuration mounts:

| Host or named volume | Container path | Purpose |
| --- | --- | --- |
| Repository root (`.`) | `/var/www/html` | Application source |
| `vendor_data` | `/var/www/html/vendor` | Composer dependencies |
| `app_storage` | `/var/www/html/storage` | Laravel runtime files |
| `node_modules_data` (Vite only) | `/var/www/html/node_modules` | Node dependencies |

The named `vendor_data` mount overlays the repository's `vendor` directory
inside the container. Therefore, files in the host-side `vendor` directory do
not make the named volume populated. On a new volume, Composer must install
dependencies into that mounted path.

The Dev Container defines `composer install --no-interaction` as its
`postCreateCommand`. Dev Container services can start before that lifecycle
command has completed. Also, starting the Compose project directly does not
run Dev Container lifecycle commands. Either situation can leave Vite
starting while `vendor_data` is still empty.

## Evidence

- `.devcontainer/devcontainer.json` parses as valid JSON.
- `docker compose -f compose.yaml -f compose.dev.yaml config --quiet`
  completed successfully.
- The Vite logs showed `npm ci` completed, followed by a Wayfinder failure
  while executing `php artisan wayfinder:generate --with-form`.
- Inspection of `/var/www/html/vendor` in the app container showed the
  directory existed but was empty; `vendor/autoload.php` was missing.
- The Laravel storage volume already contained `storage/framework/views`,
  `cache`, `sessions`, and the other expected framework directories.

## Root cause

The startup ordering did not ensure that Composer dependencies were ready
before the Vite process loaded its Wayfinder plugin. The named Composer volume
was mounted correctly, but it had not yet been initialized. The available
evidence confirms that Vite ran before `vendor/autoload.php` existed; it does
not establish whether this happened because of the Dev Container lifecycle
race or because Compose was started outside VS Code.

## Resolution

The Vite service in `compose.dev.yaml` now waits for
`vendor/autoload.php` before running `npm ci` and starting the Vite server.
This follows the existing dependency-ready pattern used by Horizon and
Reverb. It prevents Vite from invoking Artisan against an uninitialized
Composer volume.

For the affected running environment, Composer dependencies were installed
into the existing named volume with:

```sh
docker compose -f compose.yaml -f compose.dev.yaml exec -T app \
  composer install --no-interaction --no-scripts
```

The `--no-scripts` option was used for this recovery install. The normal
Dev Container lifecycle command remains `composer install --no-interaction`.
If starting Compose without VS Code against a fresh `vendor_data` volume,
install Composer dependencies in the app container as above.

## Verification

- The merged Compose configuration validated successfully after the change.
- Vite generated Wayfinder action, route, and form-variant types and reported
  itself ready.
- The Vite container remained running.
- `http://127.0.0.1:5173/@vite/client` returned HTTP 200.
- The other development services were running; PostgreSQL and Redis were
  healthy.

## Data safety note

Do not remove the whole Compose project or prune Docker volumes as a first
troubleshooting step. Named volumes may contain application uploads or
database data. This issue was resolved without deleting any volumes.
