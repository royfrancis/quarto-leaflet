# quarto-leaflet [![deploy](https://github.com/royfrancis/quarto-leaflet/actions/workflows/main.yml/badge.svg)](https://github.com/royfrancis/quarto-leaflet/actions/workflows/main.yml)

A Quarto extension to add interactive Leaflet maps to HTML and RevealJS documents

![](preview.webp)

## Features

- Interactive maps with OpenStreetMap or custom tiles
- Markers with popups, tooltips and custom icons
- Font Awesome and image icons
- Markers from YAML metadata, inline JSON or text files
- Configuration in YAML metadata or inline shortcode arguments
- Leaflet map and tile options passed straight through
- Light and dark mode, with colors from the Quarto brand or theme

## Install

- Requires Quarto >= 1.4.0
- In the root of the Quarto project, run in the terminal:

```bash
quarto add royfrancis/quarto-leaflet
```

## Usage

### YAML metadata

Define maps in the YAML frontmatter and reference by label:

```yaml
---
leaflet:
  mymap:
    center: [59.33, 18.07]
    zoom: 12
    height: "400px"
    markers:
      - lat: 59.33
        lon: 18.07
        popup: "<b>Stockholm</b>"
        icon: "fa-solid fa-house"
        icon-color: "red"
---

{{< leaflet mymap >}}
```

You can also place shared defaults directly under `leaflet:` (global settings). Those values are applied to every named YAML map. For ordinary parameters, map-specific values override the global ones. The `tile` sub-object is merged key-by-key, so map-specific `tile` values override matching global `tile` keys while other global `tile` keys are retained. Top-level `markers` are not inherited by maps.

```yaml
---
leaflet:
  width: "100%"
  touchZoom: true
  tile:
    className: "ql-global-default-tile"

  mymap:
    center: [59.33, 18.07]
    zoom: 12
---

{{< leaflet mymap >}}
```

### Inline arguments

```
{{< leaflet center="[51.505, -0.09]" zoom=13 height="400px" >}}
```

Inline markers are passed as JSON using `lat` and `lon`:

```lua
{{< leaflet center="[59.33, 18.07]" zoom=12 markers='[{"lat":59.33,"lon":18.07,"popup":"Stockholm"}]' >}}
```

If `center` is omitted and markers are provided, the extension derives the
center automatically as the midpoint of the bounding box of all marker
coordinates. This is unbiased with respect to point density: a dense cluster
has no more influence on the center than a single isolated point. If `zoom` is
omitted, it defaults to `13`.

### Markers with icons

```yaml
markers:
  - lat: 48.86
    lon: 2.35
    popup: "Paris"
    icon: "fa-solid fa-house"    # Font Awesome
    icon-color: "tomato"
    icon-size: 20
  - lat: 48.86
    lon: 2.29
    popup: "Eiffel Tower"
    icon: "fa-solid fa-tower-broadcast"  # FontAwesome
  - lat: 48.85
    lon: 2.35
    popup: "Custom"
    icon:
      url: "marker.png"       # Custom image
      size: [25, 41]
      anchor: [12, 41]
```

### Markers from text files

You can load markers from any delimited text file:

```yaml
leaflet:
  mymap:
    center: [59.33, 18.07]
    zoom: 12
    markers-file: "data/stockholm-markers.tsv"
    markers-sep: "\t"
```

The file must include coordinate columns (`lat` + `lon`).

### Leaflet options

Any [Leaflet Map option](https://leafletjs.com/reference.html#map-option) can be passed directly:

```yaml
leaflet:
  mymap:
    center: [40.71, -74.00]
    zoom: 14
    zoomControl: false
    scrollWheelZoom: false
    maxZoom: 18
```

### Custom tiles

```yaml
leaflet:
  mymap:
    center: [35.68, 139.65]
    zoom: 11
    tile:
      url: "https://server.arcgisonline.com/ArcGIS/rest/services/Canvas/World_Dark_Gray_Base/MapServer/tile/{z}/{y}/{x}"
      attribution: "Tiles &copy; Esri"
      maxZoom: 16
```

### Dark mode

Zoom buttons, popups, tooltips, links and attribution take their colors from the page theme. This works with [brand.yml](https://quarto.org/docs/authoring/brand.html), Bootstrap themes and RevealJS themes, and maps follow the light and dark switch without a reload.

```yaml
---
brand:
  color:
    background:
      light: "#ffffff"
      dark: "#181e25"
    foreground:
      light: "#1e293b"
      dark: "#e2e8f0"
    primary:
      light: "#0f766e"
      dark: "#2dd4bf"
---
```

- Light and dark colors in one brand, as above, need Quarto 1.8 or later
- RevealJS has no light and dark switch, so use `brand-mode: dark` under `revealjs` for the dark brand
- The default OpenStreetMap tiles are recolored with a CSS filter in dark mode
- Custom tiles set with `tile.url` keep their original colors in both modes
- Icon markers without `icon-color` use the text color for the pin and the background color for the glyph

Set these CSS variables on `.quarto-leaflet-map` to change the result:

| Variable | Default | Description |
|---|---|---|
| `--ql-bg` | theme background | Background of buttons, popups, tooltips and attribution |
| `--ql-fg` | theme text color | Text and button symbols |
| `--ql-link` | theme link color | Links in popups and attribution |
| `--ql-tile-filter` | dark mode filter for default tiles, otherwise none | [CSS filter](https://developer.mozilla.org/en-US/docs/Web/CSS/filter) applied to the tiles |

```css
/* Keep the original tile colors in dark mode */
.quarto-leaflet-map {
  --ql-tile-filter: none;
}

/* Darken all tiles in dark mode, including custom tiles.
   Leave out .quarto-dark on HTML pages with a single dark theme */
.quarto-dark .quarto-leaflet-map {
  --ql-tile-filter: invert(1) hue-rotate(180deg);
}
```

For more examples, see the [documentation](https://royfrancis.github.io/quarto-leaflet/usage.html) and the [playground](https://royfrancis.github.io/quarto-leaflet/playground.html).

## Options

### Extension options

These are handled by the shortcode itself and are not passed to Leaflet:

| Parameter | Default | Description |
|---|---|---|
| `center` | derived from markers when available | Map center `[lat, lng]`; still required when no marker coordinates are available |
| `zoom` | `13` | Initial zoom level |
| `height` | `"400px"` | CSS height of the map container |
| `width` | `"100%"` | CSS width of the map container |
| `markers` | `[]` | Array of marker objects (see syntax below) |
| `markers-file` | none | Path to a delimited text file with `lat` and `lon` columns |
| `markers-sep` | auto | Field separator for `markers-file`; defaults to `,` for `.csv`, `\t` otherwise |
| `tile` | *(OSM)* | Tile layer sub-object (see syntax below) |

### Leaflet options passed through

The shortcode handles a small set of extension-specific parameters itself, then forwards supported Leaflet options into `L.map(...)` and `L.tileLayer(...)`.

Scalar and boolean options are supported. See [Limitations](#limitations) for the options that are not.

#### Map options (`L.map()`)

Use these at the top level beside shortcode parameters such as `center`, `zoom`, `height`, `markers`, and `tile`.

| Option | Type | Description |
|---|---|---|
| `zoomControl` | boolean | Show or hide the default zoom control. |
| `attributionControl` | boolean | Show or hide the attribution control. |
| `closePopupOnClick` | boolean | Close the currently open popup when the map is clicked. |
| `minZoom` | number | Minimum zoom level allowed for the map. |
| `maxZoom` | number | Maximum zoom level allowed for the map. |
| `zoomSnap` | number | Force zoom levels to snap to this increment. |
| `zoomDelta` | number | Zoom step used by zoom controls and keyboard shortcuts. |
| `trackResize` | boolean | Automatically update the map when the browser window is resized. |
| `boxZoom` | boolean | Enable shift-drag box zoom interaction. |
| `doubleClickZoom` | boolean or string | Enable double-click zooming; Leaflet also accepts values such as `"center"`. |
| `dragging` | boolean | Enable mouse/touch dragging of the map. |
| `scrollWheelZoom` | boolean or string | Enable scroll-wheel zooming; Leaflet also accepts values such as `"center"`. |
| `inertia` | boolean | Enable inertial panning after drag release. |
| `inertiaDeceleration` | number | Deceleration rate used by inertial panning. |
| `inertiaMaxSpeed` | number | Maximum speed used by inertial panning. |
| `easeLinearity` | number | Control the rate curve of inertial panning. |
| `worldCopyJump` | boolean | Reposition overlays when panning across the international date line. |
| `maxBoundsViscosity` | number | Resistance when dragging outside `maxBounds` if you set bounds elsewhere in JS. |
| `keyboard` | boolean | Enable keyboard navigation. |
| `keyboardPanDelta` | number | Pixel distance to pan per keyboard step. |
| `wheelDebounceTime` | number | Debounce time for mouse-wheel zoom. |
| `wheelPxPerZoomLevel` | number | Mouse-wheel pixel delta required for one zoom level. |
| `touchZoom` | boolean or string | Enable touch pinch zoom; Leaflet also accepts values such as `"center"`. |
| `bounceAtZoomLimits` | boolean | Bounce pinch zoom when the map is already at min/max zoom. |
| `tapHold` | boolean | Simulate a `contextmenu` event on long press for mobile Safari. |
| `tapTolerance` | number | Maximum finger movement tolerated during tap interactions. |
| `zoomAnimation` | boolean | Enable animated zoom transitions. |
| `zoomAnimationThreshold` | number | Disable zoom animation when the zoom jump is larger than this value. |
| `fadeAnimation` | boolean | Fade tiles in and out during zoom. |
| `markerZoomAnimation` | boolean | Animate markers during zoom transitions. |
| `transform3DLimit` | number | Maximum CSS translation before Leaflet resets transforms. |
| `preferCanvas` | boolean | Prefer the Canvas renderer for vector layers. |

#### Tile options (`L.tileLayer()`)

Use these inside the shortcode-handled `tile:` sub-object.

| Option | Type | Description |
|---|---|---|
| `url` | string | Tile URL template, for example `https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png`. See [examples](https://alexurquhart.github.io/free-tiles/).|
| `attribution` | string | Attribution HTML shown in the map attribution control. |
| `minZoom` | number | Minimum zoom level at which tiles are requested. |
| `maxZoom` | number | Maximum zoom level at which tiles are requested. |
| `minNativeZoom` | number | Minimum native zoom level available from the tile source. |
| `maxNativeZoom` | number | Maximum native zoom level available from the tile source. |
| `subdomains` | string | Subdomain set used for `{s}` in the tile URL template. |
| `errorTileUrl` | string | Fallback tile image to use when a tile fails to load. |
| `zoomOffset` | number | Offset between map zoom and tile zoom. |
| `tms` | boolean | Use TMS tile coordinates instead of the standard XYZ scheme. |
| `zoomReverse` | boolean | Reverse zoom numbering for the tile source. |
| `detectRetina` | boolean | Request higher-resolution tiles on retina displays. |
| `crossOrigin` | boolean or string | Set the tile image `crossorigin` attribute. |
| `referrerPolicy` | string or boolean | Set the tile image `referrerpolicy` attribute. |
| `opacity` | number | Tile layer opacity. |
| `zIndex` | number | Tile layer stacking order. |
| `className` | string | CSS class name added to tile elements. |
| `pane` | string | Map pane in which the tile layer is rendered. |
| `tileSize` | number | Tile size in pixels when supplied as a single numeric value. |
| `updateWhenIdle` | boolean | Delay tile updates until panning ends. |
| `updateWhenZooming` | boolean | Update tiles continuously while zooming. |
| `updateInterval` | number | Minimum delay between tile update batches. |
| `keepBuffer` | number | Number of extra tile rows/columns kept outside the viewport. |
| `noWrap` | boolean | Disable wrapping across the antimeridian. |

Any additional scalar tile template variables are also forwarded. For example, if your `tile.url` contains `{foo}`, then `tile.foo: "bar"` will be passed through to Leaflet.

### Marker options

| Parameter | Default | Description |
|---|---|---|
| `lat` | *(required)* | Latitude of the marker |
| `lon` | *(required)* | Longitude of the marker |
| `popup` | none | HTML content shown in a popup |
| `tooltip` | none | Text shown as a tooltip |
| `icon` | *(default marker)* | [Font Awesome v6 class](https://fontawesome.com/v6/search), or sub-object `{url, size, anchor}` for a custom image |
| `icon-color` | `"currentColor"` | Color of the location-pin background icon behind icon-font markers; the glyph is white, or the theme background color when `icon-color` is not set |
| `icon-size` | `14` | Base size in pixels for icon-font markers; scales both the glyph and its location-pin background |
| `icon-anchor` | *(auto)* | `[x, y]` pixel anchor override |

## Limitations

- Not all Leaflet features are supported. The extension is intended for simple maps with markers and custom tiles.
- Structured values and callbacks can't be passed through. This includes `crs`, `layers`, `maxBounds`, `renderer`, tile `bounds`, function callbacks, and point or object forms of options such as `tileSize`.

## Acknowledgements

- [Leaflet](https://leafletjs.com/) for the map library
- [OpenStreetMap](https://www.openstreetmap.org/copyright) for the map data and default tiles
- [Font Awesome](https://fontawesome.com/) for the marker icons
- [Quarto](https://quarto.org/) for the publishing framework

---

2027 • Roy Francis
