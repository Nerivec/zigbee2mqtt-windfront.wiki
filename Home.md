# Getting the latest updates

Use `dev` branch of Zigbee2MQTT: https://www.zigbee2mqtt.io/advanced/more/switch-to-dev-branch.html

## Updating zigbee2mqtt-windfront version in your current Zigbee2MQTT version

### Baremetal

Inside your Zigbee2MQTT installation folder:

```bash
pnpm update zigbee2mqtt-windfront --no-optional
```

### Container

Example with Docker:

```bash
docker exec -it CONTAINER_ID sh
apk add npm
npm install -g pnpm@10.4.1
/usr/local/bin/pnpm update zigbee2mqtt-windfront --no-optional
exit
docker restart CONTAINER_ID
```

Note: the pnpm version should be the same as used by Zigbee2MQTT:
- current release: https://github.com/Koenkk/zigbee2mqtt/blob/master/package.json#L7
- current dev branch: https://github.com/Koenkk/zigbee2mqtt/blob/dev/package.json#L7
