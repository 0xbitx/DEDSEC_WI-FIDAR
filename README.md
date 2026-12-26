
<p align="center">
<img src="https://github.com/user-attachments/assets/c8ae8060-f92a-46f2-92fb-d80ae271a6b7", width="300", height="300">
</p>

<h1 align="center"> Wi-FiDAR - Wireless Recon Suite </h1>

Wi-FiDAR is a passive 802.11 recon tool with a native desktop dashboard. It
listens to Wi-Fi beacons and probe responses, decodes what they advertise, and
turns the result into a live **3D signal map** of the access points around you.

> Passive only: Wi-FiDAR listens to management frames on the channels you
> choose. It does not inject frames, deauthenticate clients or crack keys.

## Highlights

- **3D signal map** - MapLibre GL 4.7 vector basemap (OpenFreeMap), extruded
  buildings, real terrain (Terrarium hillshade + mesh), sky and fog. Dark and
  light map styles follow the dashboard theme.
- **Your position, resolved from the air** - captured BSSIDs are sent to a
  location service through WiFi triangulation. The fix places a `YOU` marker
  with an accuracy ring on the map. Access points that resolve are pinned at
  their own coordinates (solid badge); the rest are laid out around you by a
  stable BSSID-derived bearing and a compressed RSSI distance estimate (dashed
  badge).
- **Live Wi-Fi overlay** - each AP is an extruded column linked to your marker,
  with a numbered badge that matches its row in the network list. Hover for a
  tooltip (SSID, rank, security, channel, signal, range estimate, position
  source, BSSID); click a column or badge to select it.
- **Network workbench** - sortable, filterable list; inspector with Overview,
  Signal, Security and Raw tabs; per-network BSSID / SSID / JSON copy buttons.
- **Adapter workbench** - picks a monitor-capable interface, puts it into
  monitor mode on start and restores managed mode on stop (or when the window
  closes). Channel plans: 2.4 GHz, 5 GHz, both, or a custom list.
- **Spectrum view** - overlapping 2.4 GHz and 5 GHz channel occupancy and a
  quiet-channel suggestion.
- **Exports** - JSON and CSV. The JSON export includes the full scan state, geo
  fix and networks; CSV carries the per-AP fields including cipher suites, PMF,
  WPS and enterprise flags. The file is written where the system save dialog
  points.
- **Appearance** - white accent, Material UI style, light/dark themes, font and
  zoom scaling, all stored in local storage.
- **Local only** - the dashboard binds `127.0.0.1`, has no accounts and no
  telemetry. Outbound traffic is limited to position queries during live sweeps
  and map tile / terrain / font fetches.

## Requirements

- Linux x86-64 with a graphical X11 or Wayland session
- GTK 3 and WebKitGTK 4.1 desktop libraries
- Root and a wireless adapter that supports monitor mode for live capture
- Internet access for map tiles, terrain and position queries

Install the desktop libraries for your distribution:

```bash
# Debian / Ubuntu / Kali
sudo apt update
sudo apt install libgtk-3-0 gir1.2-webkit2-4.1

# Fedora
sudo dnf install gtk3 webkit2gtk4.1

# Arch Linux
sudo pacman -S gtk3 webkit2gtk-4.1
```

## Quick start

```bash
git clone https://github.com/0xbitx/DEDSEC_WI-FIDAR.git
chmod +x dedsec_wifidar
sudo ./dedsec_wifidar
```

Start the app with `sudo`. If it is not running as root it prints a root error
and exits. The launcher has no command-line options.

With root the app opens on the start gate. Pick a wireless adapter and press
**Start sweep**. Closing the desktop window stops the sweep and puts the adapter
back into managed mode.

The dashboard serves on `127.0.0.1:8787` by default and takes the next free port
up to `:8797` if that one is busy.

## The 3D map

The map pane fills the right-hand column of the Dashboard workspace.

| Element | Meaning |
| --- | --- |
| `YOU` marker + dashed ring | WiFi triangulation position and accuracy radius. `WIFI TRIANGULATION · ±N m` is a live fix. |
| White rings | Auto or manual range rings (¼, ½, ¾, full range). |
| Extruded columns | One per access point. Height grows with signal strength and range; footprint marks the inferred spot. |
| Thin links | Lines from your position to each AP. |
| Solid badge + dot | Position resolved by WiFi triangulation (uses the coordinates returned for that BSSID). |
| Dashed badge | Schematic position: deterministic bearing from a BSSID hash and a compressed RSSI range. Passive frames carry no direction, so treat this as "around you", not a bearing. |

Controls and interactions:

- **Drag / right-drag / wheel** - pan, pitch/rotate, zoom. Click a column or
  badge to select; the inspector opens with the same row highlighted in the
  list. Double-click the map to zoom in.
- **Range buttons** - `Auto`, `50`, `100`, `250`, `500` metres. Auto picks a
  nice range from the furthest AP and uses hysteresis so RSSI jitter does not
  re-zoom the view. **`r`** returns to Auto and recenters.
- **3D** - toggles pitched terrain view (`52°` pitch, `-24°` bearing, terrain
  on) against a flat top-down view (`0°`).
- **Earth** - switches between the vector basemap and satellite imagery with
  terrain.
- **Locate** - asks the backend for an immediate position re-query.
- **Hover** - a tooltip lists SSID, rank, security, channel, band, dBm, RSSI
  estimate, position source (`triangulated fix`, `schematic`) and BSSID.
- **Nav controls** - zoom, compass and pitch buttons sit bottom-left, the scale
  bar just above them, attribution bottom-right. If WebGL cannot start, the
  pane shows a fallback card and the list, inspector, spectrum and exports keep
  working.

Map data is fetched live: OpenFreeMap vector tiles / glyphs / sprites, Google
Satellite imagery for the Earth view, and AWS Terrain Tiles (Terrarium) for
elevation and hillshading. An internet connection is required to see basemap
detail.

## How positioning works

1. When a **live** sweep is running, a background worker waits `0.9 s` for the
   first beacons, then sends the captured BSSIDs, RSSI, channel and SSID to the
   location service.
2. On success the state becomes `ok` with latitude, longitude, accuracy,
   confidence, sample count, spread, and per-BSSID fixes. These fixes pin
   individual AP columns on the map.
3. While scanning, the worker re-queries every `25 s`, or sooner (`8 s`
   cooldown) when new BSSIDs appear.
4. If the service cannot resolve anything on the first attempt, the state falls
   back to a fixed centre (Makati, Metro Manila - `14.5547, 121.0244`) with a
   `±60 m` accuracy, `status: "fallback"` and a readable error. A failed
   **re-query** keeps the last good fix. Transport errors set
   `status: "error"`.
5. **Clear** empties the network list and resets the fix.

Privacy note: position queries contain captured BSSIDs only - no device
identifiers or accounts. Nothing besides map tile / terrain / font fetches
leaves the machine outside a live query.

## The dashboard

- **Topbar** - brand, adapter chip, live state pill (`LIVE`, `PAUSED`,
  `IDLE`, `OFFLINE`), channel chip and view tabs.
- **Statbar** - network count, strongest signal, hidden / open counts, WPA3,
  5/6 GHz count, average estimated distance, packet count and uptime.
- **Filterbar** - search (SSID, BSSID, vendor, channel, security…), band and
  security filters, sort mode, weak-only toggle, export JSON/CSV, Pause, Clear.
- **Network list** - the eight columns adapt to the window: full eight fields
  above `1350 px`; the `Seen` column yields between `1200–1350 px` (three-pane)
  and below `1010 px`; below `865 px` the `Band` column also yields. The index
  and high channels stay readable at every width.
- **Inspector** - docked to the right from `1200 px` wide; below that it is an
  overlay drawer you can close with its `×` button or `Esc`. Tabs: Overview
  (signal, crypto summary, identity, position, RSSI range note), Signal
  (history sparkline), Security (AKM / pairwise / group / PMF / WPS /
  enterprise), Raw (JSON record).
- **Workspaces** - Dashboard, Spectrum, Adapter, Discover (field guide) and
  Settings. Below `1200 px` the list and map split the workspace 46 / 44 and
  the inspector floats above them, so the 3D map stays visible while browsing
  on a narrow window as long as the inspector is closed.
- **Splitter** - drag or use arrow keys to resize the network list between
  `280 px` and the pane limit; double-click resets the split.
- **Start gate** - shown at launch when no sweep is running: adapter list, root
  hint and **Start sweep**.

### Keyboard shortcuts

| Key | Action |
| --- | --- |
| `/` | Focus the filter search |
| `↑` / `↓` | Move through the visible networks |
| `Esc` | Close the inspector, or clear the search |
| `p` | Pause / resume live updates |
| `r` | Reset map range to Auto and recenter the 3D view |
| `1` … `5` | Dashboard, Spectrum, Adapter, Discover, Settings |

## Limits and caveats

- **Range estimates are rough.** `10 ^ ((27.55 − 20·log10(f_MHz) − RSSI) / 20)`
  ignores walls, antenna gain and transmit power. Schematic positions compress
  that estimate: `12 + 15·√d` metres, capped at `2500 m` of raw input, with
  height scaled to the range so columns stay legible.
- **Bearing is not measured.** It is a hash of the BSSID so schematic APs do
  not jump around; only resolved APs have real coordinates.
- **The position service is third-party.** Its endpoint can rate-limit, change
  or   be unreachable; the app falls back as described above and keeps the last
  good fix on re-query failures.
- **Basemap needs network.** Vector tiles, glyphs, sprites, imagery and terrain
  are fetched online. Without them the overlay and network list still work on
  the plain background.
- **Live capture needs root and a monitor-capable adapter.** Channel
  availability still depends on the adapter and regulatory domain; DFS 5 GHz
  channels may be passive-only.

  ### TESTED ON FOLLOWING
* Kali Linux 
* Parrot OS
* Ubuntu
  
## Legal Disclaimer

This tool is intended for educational and security research purposes only. Unauthorized usage may be illegal in your jurisdiction. The author is not responsible for any misuse of this tool.


