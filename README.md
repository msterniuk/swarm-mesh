# swarm-mesh

Mesh networking layer for the Texas A&M swarm robotics team. Lets a set of
ESP32-based robots find each other and pass messages without any central
coordinator, with one node optionally bridging the mesh to a LAN.

Built on [painlessMesh](https://gitlab.com/painlessMesh/painlessMesh),
which handles mesh routing and JSON message transport. This repo is the
ESP32 integration: board config, the mesh configuration layer, the bridge
node setup, and the serial control interface used during testing.

## Why

Swarm robots need to coordinate without depending on a single radio link
or a base station. Nodes move, lose line of sight, and drop out. A mesh
lets any node reach any other through whatever path is currently alive,
so losing one robot doesn't partition the swarm.

## Hardware

- ESP32 (any variant with Wi-Fi)
- USB cable for flashing and serial

## Quick start

1. Open this folder in VS Code with PlatformIO installed.
2. PlatformIO auto-detects `platformio.ini` and installs dependencies.
3. Connect an ESP32 over USB.
4. Click **Build** (✓) then **Upload** (→) in the PlatformIO toolbar.
5. Open **Serial Monitor** at 115200 baud. You should see
   `TURTLE mesh node ready`.
6. Flash a second ESP32. The two auto-discover each other.

## Bridge mode

To connect the mesh to a LAN, for MQTT or HTTP:

1. Find your router's Wi-Fi channel. The mesh and the router must share one.
2. In `include/mesh_config.h`:
   - Uncomment `#define ENABLE_BRIDGE`
   - Set `STATION_SSID` and `STATION_PASSWORD`
   - Set `MESH_CHANNEL` to match your router
   - Set `IS_ROOT_NODE` to `true`
3. Flash **one** ESP32 as the bridge. All other nodes stay unchanged.

## Layout

```
platformio.ini        Build config, dependencies, board settings
include/mesh_config.h Mesh SSID, password, channel, bridge settings
src/main.cpp          Entry point
```

## Gotchas

- **Channel must match.** Mesh and LAN router have to be on the same
  Wi-Fi channel or the bridge won't associate.
- **Exactly one root.** Only the bridge node gets `setRoot(true)`.
- **Don't spam broadcasts.** Aggressive broadcast rates destabilize the
  mesh under load.

## Status

Working on hardware with multiple nodes. Not hardened: no message
authentication, no reconnection backoff tuning, no automated tests.
