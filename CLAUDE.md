# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Endex eBike Tool** (`APP_VERSION` in [js/app.js](js/app.js) — currently v1.5.25) — A browser-based parameter configuration and firmware management utility for eBike motor controllers. Communicates with controllers over UART or CAN (via Web Serial API) or over BLE (via Web Bluetooth, bridged to UART by an ESP32-H2).

## Running the App

No build step required. Serve the static files via any HTTP server or open `index.html` directly. The Web Serial API requires a secure context (HTTPS or `localhost`).

```powershell
# Simplest approach — Python HTTP server
python -m http.server 8080
```

Then open `http://localhost:8080` in Chrome (Web Serial API is Chrome/Edge only).

There is no build, lint, or test tooling (no `package.json`); verification is manual in the browser against real hardware.

## Change Conventions

- **Version bump**: a release updates `APP_VERSION` in `js/app.js`, the "currently vX" note at the top of this file, *and* `manual.html` (the `<title>`, the cover `cover-ver`/`cover-date` lines, the footer version/date line, and a new row at the top of the changelog table describing the change in zh-TW).
- **Parameter INI edits**: `js/paramData.js` holds a verbatim copy (as a JSON-escaped one-line string) of `parameter_ENEBDV01.ini` and `parameter_ENEBDV04.ini`. Any edit to those files must be mirrored there, or `file://` users silently get the stale version. The default `parameter.ini` is not embedded.
- **Firmware sync**: INI names, units and tooltips follow the firmware repo (ebike_g431, `ReleaseNotes/parameter_map.md` on the line's branch, e.g. `Release_EndexCAN`). Only change the variant(s) for the line whose firmware actually changed. Tooltips are written in English. Firmware-driven changes arrive as GitHub issues labelled `fw-sync` / `INI`, and the fixing commit ends its message with `Closes #N`.

## Architecture

### File Layout

```
index.html              — Single-page app shell; all UI structure, modals, tab containers
manual.html             — User manual (Traditional Chinese)
flow.html               — Standalone reference doc: read/write parameter sequence walkthrough
appendix-ini.html       — Standalone reference doc: page.ini / parameter.ini field spec
style.css               — Dark theme; CSS variables for colors/layout
page.ini                — Tab/section definitions for parameter display
parameter.ini           — Default HRItem definitions = standard CAN line (ENEBDV02/12, model key '')
parameter_ENEBDV01.ini  — Per-model HRItem variant for the UART line (ENEBDV01/11)
parameter_ENEBDV04.ini  — Per-model HRItem variant for the ENEBDV04 (Schaca) motor
js/
  app.js                — Main orchestrator: state, event handlers, connection workflow, keyboard shortcuts
  ui.js                 — Dynamic tab/row generation from INI data; modal controllers
  protocol.js           — UART, CAN, BLE-CAN packet builders/parsers (params, driver status, calibration, firmware burn)
  serial.js             — Web Serial API wrapper with buffered frame reading
  ble.js                — Web Bluetooth wrapper (BleManager) — same interface as SerialManager
  ini.js                — INI parser/serializer; HRItem struct definition
  paramData.js          — EMBEDDED_PARAM_INI: parameter.ini text embedded per model, for file:// fallback
esp32h2/
  ble_bridge/ble_bridge.ino — ESP32-H2 (NimBLE) firmware: transparent BLE↔UART bridge to the motor controller
```

All `js/*.js` files are classic `<script>` tags (no modules, no imports) sharing one global scope, loaded in a fixed order at the bottom of `index.html`: `paramData → ini → protocol → serial → ble → ui → app`. A new file must be added there, and it can only call globals from files loaded before it at load time.

### Data Flow

1. **INI loading**: `ini.js` parses `page.ini` + the model's parameter INI (fetched over HTTP, or cached copies from `localStorage`, or — under `file://` where `fetch()` fails — `EMBEDDED_PARAM_INI` from `paramData.js`) into an `hrList` of HRItem objects. `autoLoadIni()` in `app.js` drives this and picks the file via `MODEL_FILES[model]`.
2. **UI generation**: `ui.js` reads the page sections and renders tab panels with parameter controls sourced from `hrList`.
3. **Read/write**: `app.js` coordinates — `protocol.js` builds frames, the active channel (`serial.js` or `ble.js`) sends/receives, `protocol.js` parses responses, and `app.js` updates `state.hrList` values and re-renders controls.

### Transport Channels

`app.js` holds both `state.comSerial` (`SerialManager`, Web Serial) and `state.bleSerial` (`BleManager`, Web Bluetooth) and points `state.serial` at whichever is active. The `#selChannel` dropdown (`comport` / `ble`) switches via `applyChannelSelection()`; switching while connected is blocked. `BleManager` exposes the same interface as `SerialManager` (`open`, `close`, `write`, `isOpen`, `readUartFrame`, `readCanFrame`) so `app.js` and `protocol.js` don't need to know which channel is active.

`BleManager` scans for a GATT UART-bridge profile, trying `BLE_UART_PROFILES` in order (Nordic NUS → ESP_GATTS → HM10 → SPP) until it finds one with a writable + notifiable characteristic. The companion `esp32h2/ble_bridge/ble_bridge.ino` firmware implements the NUS side of this: RX char writes go to the controller's UART, UART bytes are batched and pushed back via the TX notify characteristic, and a CFG characteristic sets the bridge's UART baud rate.

### Multi-Model Support

The `#selModel` dropdown selects the connected motor's model. `MODEL_FILES` (app.js) maps model → parameter INI filename; `MODEL_PRODUCT_IDS` maps model → expected `PRODUCT_SPECIFIED_ID` string(s) decoded from the SIG registers, used to verify the loaded INI actually matches the connected hardware. Cache keys in `localStorage` are namespaced per model. Models: `''` = standard CAN (ENEBDV02/12), `ENEBDV01` = UART (ENEBDV01/11), `ENEBDV04` = Schaca (CAN). A model's protocol is derived from its product ID by `sigProtocol()` (protocol.js): an odd last digit means UART, otherwise CAN.

On a parameter read (`performRead()` in app.js), a SIG mismatch against a *known* other model auto-switches `#selModel`, reloads that model's INI, and retries the read once — unless `state.modelUserSelected` is set (true once the user has manually changed `#selModel`), in which case the mismatch is only logged so a deliberate manual choice is never silently overridden.

### State Object (`app.js`)

Central `state` object holds:
- `hrList` — current parameter values (live)
- `paraList` — snapshot for diff comparison
- `comSerial` / `bleSerial` / `serial` — transport channels (see above)
- Connection status and protocol mode

### HRItem Structure (`ini.js`)

Each parameter entry from `parameter.ini` becomes an HRItem with: `name`, `address` (hex), `data` (current value), `unit`, `upper`/`lower` bounds, `tooltip`, and boolean flags: `writeable`, `hidden`, `setbit`, `production`.

### Protocol Details (`protocol.js`)

- **UART frame**: `0x3A [cmd] [len] [addr_h] [addr_l] [data_h] [data_l] [crc_lo] [crc_hi] 0x0D 0x0A`
  - CRC = sum of bytes[1..len-1]
- **CAN (Tool_R) frame**: `0xFA 0x0D + ID(4B LE) + Len(1B) + Data(8B)` = 15 bytes total
- **BLE-CAN**: reuses the CAN Tool_R framing over the `BleManager` channel instead of Web Serial.
- Also builds: driver-status CAN requests (fault/status/assist/distance), motor calibration start/poll commands, SIG/SN string encode-decode, and the firmware burn protocol (separate command set per channel: UART, CAN, BLE-CAN — CRC32 poly `0x19041383`).

### CAN Bus Gotchas

- **ESP32 CAN ID filter (BLE only)**: the ESP32 bridge turns on a CAN ID filter once it sees a `0x03002050` parameter command, and after that it drops the `0xB2`/`0xB3` burn frames. So BLE firmware burn and Check Firmware must **not** read SIG0~SIG3 from the device (see `verifyHexSigWithDevice()` in app.js). Don't add parameter reads to the BLE burn path.
- **BLE-CAN ACK parsing**: forwarded CAN frames (`0xFA 0x0D …`) can contain `0xF1` bytes. `findBleCanAckStart()` in ble.js skips over those frames so they aren't mistaken for an ACK.
- **Torque sensor**: it broadcasts `0x18F50133` on its own (nobody requests it). Sending `0x08F20020` with D0=`0xF0` silences it (stops the broadcast) and D0=`0xF1` resumes it. On a CAN connect, `tsDetect()` only listens. If the "auto silent" checkbox is set (`endex_ts_auto_silent` in localStorage), F0 is sent at most once per connection. If `#chkTsResumeAfterBurn` is checked, F1 is sent after a successful CAN burn. These broadcasts share the bus, so check_fw ignores responses from other CAN IDs.
- `applyChannelSelection()` resets `#selBurnMode` whenever the channel changes: BLE sets it to `blecan`, COM sets it to `uart`.

### Operating Modes & Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl+E` | Engineering mode — shows SIG tab and hidden parameters |
| `Ctrl+U` | User mode — hides SIG tab and hidden parameters |
| `Ctrl+P` | Show production fields |
| `Ctrl+L` | Hide production fields |
| `Ctrl+S` | Toggle SIG TextBox editable |
| `Ctrl+D` | Toggle debug mode |

These shortcuts apply regardless of transport channel — there are no BLE-specific shortcuts.

### CONFIG .txt (Import / Export)

Parameter values travel between tools as CONFIG .txt files: one `AAAADDDD` line per register (4 hex digits address + 4 hex digits value), CRLF line endings, no trailing blank line. Files from the legacy Windows tool (ToolsR) are in circulation, and that tool won't read files that break this format. `parseConfigTxt()` / `serializeConfigTxt()` live in `ini.js`. On import (`btnImport` in app.js), the file goes into `hrList`, or into the `paraList` diff slot when `state.showPara` is set. Addresses not in `hrList` are logged as 多餘地址 and **not written**. Addresses the firmware has retired go in `RETIRED_ADDRESSES` (currently `0x0416` → use `0x0410`), and those also log a ⚠ warning. When firmware retires an address, add it there rather than special-casing the import.

### Firmware-Only Addresses (`OPTIONAL_ADDRESSES`)

Some INI rows exist only on newer firmware. They are listed in `OPTIONAL_ADDRESSES` in app.js: `0x0125` (CAN / UART 3.15), `0x0373` (CAN 3.15), and `0x041B`/`0x041C` (Schaca 3.09). When firmware adds a new address, add it to the INI **and** to this map, or older controllers will report read/write failures.
- **Read**: if the device answers 0x83, the read failed because the address isn't supported (`lastCanReadRejected` / `lastUartReadRejected`). The item is then marked `unsupported`, shown blank with the 此韌體無 placeholder, and not counted as a failure.
- **Write / export**: these addresses are written and exported only when `item.valueKnown` is set, which happens on a device read, a CONFIG import, or a manual edit (`onParamChange`). Otherwise the controller keeps its own value. The table default is never sent, because writing 0 to `0x0125` turns compensation off. A 0x86 write reject (`lastWriteNak`) followed by a 0x83 re-read counts as skipped, not failed, so it doesn't trigger the "write failed, SAVE anyway?" prompt.
- **`resetValue`**: when this value is written (`0x0125` = `0xFFFF` → board default), the write echo is not compared, because the firmware echoes the effective value instead.
- `valueKnown` lives on the HRItem, so it is lost whenever `hrList` is rebuilt (INI reload, Config editor save). The address is then skipped until it is read again, which errs on the safe side.
- In ui.js, leaving a field without changing it does not commit. Without that check, a table default would be marked `valueKnown`. Enter still commits.
- **`unsetValue`**: a never-set controller reads this value back (`0x0373` = `0xFF`, from an old flash page), and the firmware treats it like `0` (built-in default). `normalizeUnset()` maps it to `0` on device read and CONFIG import. Without that mapping it would show red as out of range (bulk write doesn't check `upper`/`lower`), and `0xFF` would be written back and exported.

### INI Caching

Parsed INI files are cached in `localStorage` under `endex_page_ini` and `endex_parameter_ini` (the latter suffixed `_<model>` per selected model, via `lsParamKey()`/`lsParamNameKey()` in `app.js`). The Config editor modal allows in-browser editing and saving of these cached values.

## UI Layout

- **Top bar** (44px): Connection controls (channel selector: COM port / BLE, port open/close, protocol selector, baud rate)
- **Sidebar** (220px): Operations panel — load config, import/export, read/write all parameters, firmware burn
- **Main area**: Dynamically generated tab panels; 8-column grid per parameter row
- **Status bar** (220px): Progress bar + debug log output
- **Modals**: SetBit editor (bitfield visualization), Config editor (raw INI table), Diff viewer, Driver Status monitor

## Language

UI text is Traditional Chinese (zh-TW). Technical identifiers and code comments are in English.
