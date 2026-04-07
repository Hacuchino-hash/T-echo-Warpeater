# T-Echo Relay Companion Firmware

A hybrid MeshCore firmware for the **LilyGo T-Echo (nRF52840)** that combines a standard BLE companion radio with transparent packet relay and power saving.

## What It Does

- **BLE Companion**: Advertises as `MeshCore-<nodename>`, connects to MeshCore mobile app normally
- **Silent Relay**: Forwards all mesh packets with TTL > 0 that pass dedup (like a repeater)
- **Power Saving**: Idles at ~6-8mA when BLE is disconnected and no packets pending
- **War Drive Ready**: BLE connection suppresses sleep so the radio stays awake during active use

The MeshCore mobile app sees a standard companion node. The mesh sees a relay. Both are correct.

## How It Works

This firmware is a modified copy of `examples/companion_radio/` with three additions:

1. **Forced relay**: `client_repeat` is set to `1` at boot via `COMPANION_RELAY_ENABLED` build flag. The MeshCore base class handles packet forwarding, dedup, and path building automatically when `allowPacketForward()` returns true.

2. **Power saving**: Ported from the `simple_repeater` pattern. When enabled, the nRF52 enters low-power sleep (via SoftDevice `sd_app_evt_wait()`) between LoRa packet events. DIO1 IRQ on the SX1262 wakes the MCU. A 2-second cooldown after each relay event prevents sleeping before retransmit queues drain.

3. **BLE wake-lock**: `serial_interface.isConnected()` gates the sleep path. Active BLE sessions keep the radio fully awake.

## Build

```bash
# From the MeshCore repo root
cd MeshCore

# Build the relay companion (BLE variant)
pio run -e LilyGo_T-Echo_relay_companion_ble
```

## Flash

1. Put T-Echo in bootloader mode: double-press the reset button
2. The device appears as a `TECHOBOOT` USB mass storage drive
3. Copy the UF2 file:

```bash
cp .pio/build/LilyGo_T-Echo_relay_companion_ble/firmware.uf2 /Volumes/TECHOBOOT/
```

The device reboots automatically after the copy completes.

## First Boot Configuration

Connect via USB serial at 115200 baud. Press Enter 3 times to enter CLI rescue mode.

```
========= CLI Rescue =========

# Set your node name (visible on the mesh)
setname MYCALL

# Set BLE pairing PIN
set pin 654321

# Enable power saving for solar/battery deployments
powersaving on

# Check status
stats

# Reboot to apply
reboot
```

Radio parameters (frequency, SF, BW, CR) are configured via the MeshCore mobile app over BLE, same as a standard companion.

## CLI Commands

| Command | Description |
|---------|-------------|
| `setname <name>` | Set node name (persisted) |
| `set pin <N>` | Set BLE pairing PIN (persisted) |
| `powersaving on` | Enable low-power sleep mode |
| `powersaving off` | Disable low-power sleep mode |
| `powersaving` | Show current power saving status |
| `stats` | Show node name, relay count, battery, radio params |
| `ls <path>` | List filesystem contents |
| `cat <path>` | Dump file contents (hex) |
| `rm <path>` | Remove a file |
| `rebuild` | Erase filesystem and rebuild from current state |
| `erase` | Erase filesystem completely |
| `reboot` | Reboot the device |
| `help` | List available commands |

## PlatformIO Environment

The build target `LilyGo_T-Echo_relay_companion_ble` is defined in `variants/lilygo_techo/platformio.ini`. Key build flags:

| Flag | Purpose |
|------|---------|
| `COMPANION_RELAY_ENABLED=1` | Forces `client_repeat=1` at boot |
| `BLE_PIN_CODE=123456` | Default BLE PIN (randomized per session when display present) |
| `QSPIFLASH=1` | Use external QSPI flash for contacts/channels |
| `ENABLE_ADVERT_ON_BOOT=1` | Send advertisement at startup |

## File Structure

```
examples/companion_radio_relay/
  main.cpp          - Entry point + power saving loop
  MyMesh.h          - Companion mesh class + relay additions
  MyMesh.cpp        - Enhanced allowPacketForward + CLI commands
  NodePrefs.h       - Preferences struct with powersaving_enabled
  DataStore.h/cpp   - Preference persistence (powersaving added at byte 90)
  AbstractUITask.h  - UI task interface (unchanged from companion_radio)
  RateLimiter.h     - Rate limiter (from simple_repeater)
```

## Testing Checklist

- [ ] BLE companion connects to MeshCore mobile app
- [ ] Can send messages from app through BLE interface
- [ ] Messages appear on other MeshCore nodes
- [ ] Relayed packets show this node in path on receiving end
- [ ] Both BLE messaging and relay work simultaneously
- [ ] Power saving activates when BLE disconnected (`powersaving on`)
- [ ] Sleep disabled while BLE client is connected
- [ ] Config persists across reboots (node name, freq, powersaving)
- [ ] `stats` CLI command shows relay packet count
- [ ] E-ink display updates on BLE connect/disconnect

## Architecture Notes

- The node identity is **companion**, not repeater. BLE advertisement, protocol handshake, and frame format are identical to stock companion firmware.
- Relay uses the existing MeshCore routing layer. When `allowPacketForward()` returns true, the `Mesh` base class handles retransmission with proper path building and dedup via `SimpleMeshTables::hasSeen()`.
- No dynamic memory allocation in `loop()`. All buffers are static.
- Power saving on nRF52 uses the SoftDevice's cooperative scheduling. `board.sleep()` calls `sd_app_evt_wait()` which yields to the SoftDevice scheduler and wakes on any interrupt (LoRa DIO1, BLE events, timers).
