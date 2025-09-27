## Getting the latest updates

Use `dev` branch of Zigbee2MQTT: https://www.zigbee2mqtt.io/advanced/more/switch-to-dev-branch.html

### Using your current Zigbee2MQTT version

> [!CAUTION]
> Some updates will require a minimum version (commit) of Zigbee2MQTT to work properly. This is usually the case when a new feature is introduced and changes are needed in the frontend.
> See the [Zigbee2MQTT dev branch changelog](https://gist.github.com/Koenkk/bfd4c3d1725a2cccacc11d6ba51008ba).

> [!TIP]
> You can install a specific WindFront version using the format `pnpm i zigbee2mqtt-windfront@x.y.z`, example: `pnpm i zigbee2mqtt-windfront@1.0.6`

#### Baremetal

Stop Zigbee2MQTT.

Inside your Zigbee2MQTT installation folder:
```bash
pnpm update zigbee2mqtt-windfront --no-optional
```

Start Zigbee2MQTT again.

#### Container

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
