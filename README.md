# Custom Keycloak Image

The Keycloak image used by [Katta Server](https://github.com/shift7-ch/katta-server), published as `ghcr.io/shift7-ch/keycloak`. It adds a Katta theme to the upstream image and sets some build-time configuration values.

What changed in each image is listed in the [releases](https://github.com/shift7-ch/keycloak/releases). The history before December 2026 is in the [Katta Server repository](https://github.com/shift7-ch/katta-server/commits/develop/keycloak), where this image lived in the `keycloak` directory.

## Theme Development

For local testing, build the changed theme

```shell script
cd themes/katta/common/resources
pnpm install
pnpm run build
```

and then create the docker image.

### Live Coding

For live coding, start Keycloak in dev mode (to disable theme caching) and mounting the theme folder as a volume. Use the image version from the [Dockerfile](Dockerfile):

```shell script
docker run --rm -it -p 8080:8080 -e KC_BOOTSTRAP_ADMIN_USERNAME=admin -e KC_BOOTSTRAP_ADMIN_PASSWORD=admin -v $(pwd)/themes/katta:/opt/keycloak/themes/katta:ro quay.io/keycloak/keycloak:26.8.2-3 start-dev
```

Using a different shell, build the web components:

```shell script
cd themes/katta/common/resources
pnpm install
pnpm run dev
```

The Katta Theme is [based on the Base theme](https://github.com/keycloak/keycloak/tree/main/themes/src/main/resources/theme/base). Use it as a reference.

## Release Builds

Release builds are created for amd64 and arm64 by pushing a git tag:

```shell script
git tag -s 26.8.2.4
git push origin 26.8.2.4
```

[This GitHub Workflow](https://github.com/shift7-ch/keycloak/actions/workflows/keycloak.yml) then publishes `ghcr.io/shift7-ch/keycloak:<tag>` and drafts a [release](https://github.com/shift7-ch/keycloak/releases) for this tag. Edit the release notes and publish it.

Please use a tag based on the base image, so we can easily know that e.g. `ghcr.io/shift7-ch/keycloak:26.7.5.1` is based on `quay.io/keycloak/keycloak:26.7.5`.

To build an image without a release, e.g. for testing, trigger the workflow manually and enter an image tag.
