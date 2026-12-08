# QuickCart catalogue service delivery decisions

## Image

- The build stage uses Maven and a JDK to resolve dependencies, compile, test, and package the application. The runtime stage uses a JRE and receives only the packaged JAR from the build stage. Leaving Maven and the source tree out of the runtime image reduces its size and the software exposed at runtime.
- The application runs as the non-root user `quickcart` to limit what the Java process can do inside the container.
- Keep credentials, tokens, private keys, and local secret files such as `.env` out of the build context and image layers.

## Configuratioسn

- `APP_VERSION` and `CATALOG_BANNER` can change by environment. Version labels and banners are safe in ordinary Compose configuration. Inject secrets separately at runtime from a secret manager or through Compose secrets.
- The local Compose deployment used `APP_VERSION=compose-lab` and `CATALOG_BANNER=QuickCart Catalogue - container deployment`. The standalone container used the same local image with `APP_VERSION=container-lab` and a different banner. In both cases, `/api/about` returned the supplied values.

## Pipeline

- Pull requests run Maven verification without publishing. Pushes to `main` and tags beginning with `v` can publish after verification succeeds.
- A tag is a movable name. A digest identifies the published image content. Promote the same verified digest to production and supply production configuration at runtime.

## Delivery evidence

- Source branch and commit: `main`, `955a6b795bc04da7d186bebc596735439b72c065`.
- [GitHub Actions run 48182845342](https://github.com/reaxtjs/quickcart-catalog-delivery/actions/runs/48182845342) completed successfully. The `verify` job passed before the `image` job published to GHCR.
- Published tags: `ghcr.io/reaxtjs/quickcart-catalog:main` and `ghcr.io/reaxtjs/quickcart-catalog:sha-955a6b7`.
- Published immutable image: `ghcr.io/reaxtjs/quickcart-catalog@sha256:a70e463609087bebd28bcd9663f7a0b7dc1d2bcc422a36c602022e721a817ac2`.
- The local Compose service reported `healthy`. The readiness endpoint returned `{"status":"UP"}`, and `/api/products/SKU-77` returned the expected product. The Compose log entry `Started CatalogApplication in 1.044 seconds (process running for 1.273)` confirmed startup. The final `docker compose ps` was empty after teardown. To verify the deployed version, check the running image against the intended digest and confirm the configured version and banner through `/api/about`.

## Rollback

Roll back if the new deployment fails to become healthy within 60 seconds or the known product endpoint repeatedly fails after startup. Before the next deployment, record the digest of the image that passed the checks in that environment. No earlier registry release was verified in this lab. For a future deployment, the digest above is a rollback candidate once that exact published image has passed the target environment's checks.

In a deployment Compose file, set `services.catalog.image` to the recorded known-good `ghcr.io/reaxtjs/quickcart-catalog@sha256:…` reference and remove its local `build:` block. Keep the environment settings and health check as configured for that environment. Run `docker compose pull catalog` followed by `docker compose up -d --no-build --force-recreate catalog`. Confirm that the running service uses the known-good image, Compose reports `healthy`, readiness returns `UP`, the product endpoint responds, and the startup logs show no errors.
