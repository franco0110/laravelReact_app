# Root Cause Analysis: Localhost Laravel Page Rendering

## Summary

The Laravel page at `http://localhost:8080/` returned successfully, but its
frontend assets failed to load. This prevented the Inertia/React page from
mounting correctly in the browser.

## Root cause

The Vite development server was started in Docker with
`--host 0.0.0.0`. This is appropriate for binding the server inside the
container, but without an explicit HMR host, Laravel Vite used `0.0.0.0` as
the browser-facing development-server address.

Laravel therefore generated `public/hot` with `http://0.0.0.0:5173`, and
the page referenced its CSS, JavaScript, and font assets at that address.
Browsers cannot use `0.0.0.0` as the destination address, so those requests
failed with `net::ERR_ADDRESS_INVALID`.

## Evidence

- `GET http://localhost:8080/` returned HTTP 200, confirming Laravel and
  Nginx served the page.
- `public/hot` contained `http://0.0.0.0:5173`.
- The browser reported `ERR_ADDRESS_INVALID` for `@vite/client`, the app
  stylesheet and scripts, and font files.
- The Vite client was reachable at `http://localhost:5173/@vite/client`,
  confirming the Vite server itself was running.

## Resolution

Added `server.hmr.host: 'localhost'` in [vite.config.ts](./vite.config.ts).
The Vite bind host remains `0.0.0.0` so Docker can expose the server, while
the browser-facing URL is now `localhost`.

## Verification

- Vite detected the configuration change and restarted.
- `public/hot` now contains `http://localhost:5173`.
- Laravel's rendered HTML now references assets at `localhost:5173`.
- The Vite client returned HTTP 200, and the browser rendered the Inertia
  page.

## Related notes

- `APP_URL` was already set to `http://localhost:8080`; it was not the cause.
- `compose.dev.yaml` is an override and cannot be run alone: it relies on
  volumes and networks declared in `compose.yaml`. Use both compose files
  together. This is separate from the asset URL issue.
- The optional `fontaine` warning in Vite logs concerns optimized font
  fallbacks and did not cause the rendering failure.
