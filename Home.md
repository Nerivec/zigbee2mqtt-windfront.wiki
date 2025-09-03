# Getting the latest updates

Use `dev` branch of Zigbee2MQTT: https://www.zigbee2mqtt.io/advanced/more/switch-to-dev-branch.html

## Using your current Zigbee2MQTT version

> [!CAUTION]
> Some updates will require a minimum version (commit) of Zigbee2MQTT to work properly. This is usually the case when a new feature is introduced and changes are needed in the frontend.
> See the [Zigbee2MQTT dev branch changelog](https://gist.github.com/Koenkk/bfd4c3d1725a2cccacc11d6ba51008ba).

> [!TIP]
> You can install a specific WindFront version using the format `pnpm i zigbee2mqtt-windfront@x.y.z`, example: `pnpm i zigbee2mqtt-windfront@1.0.6`

### Baremetal

Stop Zigbee2MQTT.

Inside your Zigbee2MQTT installation folder:
```bash
pnpm update zigbee2mqtt-windfront --no-optional
```

Start Zigbee2MQTT again.

### Container

Example with Docker:

```bash
docker exec -it CONTAINER_ID sh
apk add npm
npm install -g pnpm@10.12.1
/usr/local/bin/pnpm update zigbee2mqtt-windfront --no-optional
exit
docker restart CONTAINER_ID
```

Note: the pnpm version should be the same as used by Zigbee2MQTT:
- current release: https://github.com/Koenkk/zigbee2mqtt/blob/master/package.json#L7
- current dev branch: https://github.com/Koenkk/zigbee2mqtt/blob/dev/package.json#L7

# Standalone serving (with multi-Zigbee2MQTT support)

You can run WindFront in a separate instance (independently of Zigbee2MQTT).
This allows you to control the serving in more details and you can also use the same interface for multiple Zigbee2MQTT instances (switch available in the nav bar).

> [!IMPORTANT]
> [Frontend](https://www.zigbee2mqtt.io/guide/configuration/frontend.html) needs to be enabled in the targeted Zigbee2MQTT instances.

> [!CAUTION]
> Some updates will require a minimum version (commit) of Zigbee2MQTT to work properly. This is usually the case when a new feature is introduced and changes are needed in the frontend.
> See the [Zigbee2MQTT dev branch changelog](https://gist.github.com/Koenkk/bfd4c3d1725a2cccacc11d6ba51008ba).

> [!TIP]
> You can install a specific WindFront version using the release tags. For containers: https://github.com/Nerivec/zigbee2mqtt-windfront/pkgs/container/zigbee2mqtt-windfront/versions?filters%5Bversion_type%5D=tagged and for baremetal: https://github.com/Nerivec/zigbee2mqtt-windfront/tags

## Docker

https://github.com/Nerivec/zigbee2mqtt-windfront/pkgs/container/zigbee2mqtt-windfront

The container is based on `nginx:alpine-slim`.

Two tags are available `latest` (last released version) and `edge` (development version), along with version-specific tags (see link above).

### Configure environment variables

Make sure to configure [`docker-compose.yml`](https://github.com/Nerivec/zigbee2mqtt-windfront/blob/main/docker-compose.yml) to fit your needs (or using whatever system you use to start the Docker container).

- `Z2M_API_URLS` allows to specify the addresses of the Zigbee2MQTT instances that will be available to pick from (comma-separated values, no space, first is default). Example: `Z2M_API_URLS=one.local:8080/api,two.local:8080/api`
- `Z2M_API_NAMES` will label the corresponding URLs (if not supplied, labels will be URLs)
- `USE_PROXY=true` if you need tunneling support

```sh
docker compose up -d zigbee2mqtt-windfront
```

WindFront should now be accessible at whatever location you configured (default: `localhost:80`).

> [!IMPORTANT]
> Always provide API URLs without protocol: `<hostOrIP>:<port></pathIfAny>/api`

### Updating

```sh
docker compose pull zigbee2mqtt-windfront
docker compose up -d zigbee2mqtt-windfront
```

## Home Assistant

An add-on is available: https://github.com/Nerivec/ha-zigbee2mqtt-windfront

You have to configure the API URLs and names in the add-on "Configuration" tab.

If wanting to include a Zigbee2MQTT add-on instance from within the same Home Assistant machine use the following URL (based on which add-on you use):
- `45df7312-zigbee2mqtt:8099/api` => for use with Zigbee2MQTT release add-on
- `45df7312-zigbee2mqtt-edge:8099/api` => for use with Zigbee2MQTT `edge` add-on

<img width="1035" height="438" alt="add-on-config-eg" src="https://github.com/user-attachments/assets/6d77e83e-1415-470f-ac09-3eed28bef6a4" />


If using a custom Zigbee2MQTT repository, you will have to use whatever that add-on has for hostname (hostnames are statically assigned based on the repository of the add-on):

![z2m-hostname](https://github.com/user-attachments/assets/7fd0055a-b4b2-4a2e-b3da-8bdb345b0145)

> [!TIP]
> An `edge` version is available to test the latest unreleased changes.

## Baremetal

Environment variables are the same as the Docker setup, except with `VITE_` prefix: `VITE_Z2M_API_URLS`, `VITE_Z2M_API_NAMES`.

```sh
git clone --depth 1 https://github.com/Nerivec/zigbee2mqtt-windfront/
npm ci
# example: VITE_Z2M_API_URLS=localhost:5173/api,localhost:8080/api VITE_Z2M_API_NAMES=one,two npm run build
<ENVS> npm run build
```

> [!TIP]
> You can pass the argument `-b v0.0.0` to `git clone` to get a specific version (see: https://github.com/Nerivec/zigbee2mqtt-windfront/tags)

The content of the `dist` folder that will be created can then be served by your favorite software (nginx, etc.).

### Updating

```sh
git pull
npm ci
<ENVS> npm run build
```
