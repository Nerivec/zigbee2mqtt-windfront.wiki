# Demo

https://nerivec.github.io/zigbee2mqtt-windfront/

# Tips & Tricks

## Device cards & tiles

Cards and tiles get a border according to their device's status.
Red = offline, dotted orange = disabled (device and/or availability)

## Frontend settings

These settings are used in WindFront to alter the behavior of the frontend in your browser. For e.g. changing the displayed columns for a table.
Some settings are abstracted away in various pages (e.g. searches), and others are on the dedicated "Frontend settings" page.

They are stored in your browser's local storage. They will remain in effect as long as you don't clear the cache (exception: private windows, since they keep no cache).

## Permit join

In order to join a device to a network, you have to open the network via "Permit join". You can do this on the entire network (default), or on a specific router using the arrow next to the "Permit join" button.

## Searching

The search field atop most page provides a quick way to filter out items based on whatever data is available on said page.

### Advanced search

The advanced search drawer provides a way to target a specific field to search.

You can combine searched fields to refine a search.

Search fields placeholders will also show ranges (e.g. LQI), or "all values" (e.g. all feature types) for current dataset. This can give a quick overview of the dataset (e.g. using LQI and last seen ranges to gauge the state of the network).

Searches are saved _per page_ in your browser's local storage. You can navigate away and back, and your searches will return. This also allows you to keep some searches "indefinitely", in case that's the way you prefer seeing a page (e.g. hiding offline devices).

## Sorting tables

Successive clicks on a column header allows to sort the column in ascending or descending order, or reset sorting back to default.

### Multi-sorting

You can hold <kbd>Shift</kbd> while clicking on a column header to sort multiple columns of the same table.

## Alerts

### Notifications drawer

The notifications drawer provides a curated list of recently received messages (subset of the Logs page) for quick review. It can also be cleared independently.

Whenever an error-level message is present in the drawer, the icon in the top bar will show a bouncing red dot next to it.

Whenever a previous configuration change requires a restart of Zigbee2MQTT, the icon in the top bar will show a bouncing dot next to it. A button to restart Zigbee2MQTT will also be present in the drawer.

The "server" icon in the drawer also shows the color-coded status of the WebSocket (the connection from the frontend to Zigbee2MQTT).

### Toasts

Toasts are messages that appear at the bottom of the screen when you receive feedback from Zigbee2MQTT after you executed an action.

## Network map display

An arrow represent a relationship as reported by a device.
The direction of arrows indicates "of", e.g. a green arrow pointing from A to B indicates A is child of B.

> [!IMPORTANT]
> Zigbee relationships are not always strictly what you'd expect from their "common definition", here's an example (from the specification):
> > After joining is complete, a joining or rejoining router device will no longer have a parent child relationship with the device it has joined or rejoined to; rather, both devices will have a ‘relationship’ of 'sibling'.

Showing all sibling relationships results in noisy, unusable graphs; a simple filter is applied to show only relevant ones (highest rated, to mirror the likely shape of the real network at generation time).

> [!IMPORTANT]
> The entire graph is only as reliable as the data reported by each device. Unfortunately, lots of devices are not that reliable on that, so, for e.g., it is common for relationships to be mislabeled, connections to be outdated, etc..

Right-clicking on a node in the map will open up a small card with details and links for that node.

`radialOut2d` layout will usually give a better output for large networks. Example:
<img height="700" alt="network-map" src="https://github.com/user-attachments/assets/4921b645-c62e-4904-ac7e-350700b00fd1" />

`force`-type layouts will cluster parents/children, which may prove useful in some cases.

`3d`-type layouts will require more power, they may not work well on lower-end mobiles. Use left mouse button to orbit, right mouse button to pan. In this mode, if also clustered, clusters are 2d, hence provide a "tunnel"-like vision of devices from front/back point of view.

## Languages

A language marked `AI` means its translations were AI-generated. [Contribute](https://github.com/Nerivec/zigbee2mqtt-windfront/issues/199)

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
