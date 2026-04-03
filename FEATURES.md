# Lightweight Charts™ — Features & Capabilities

Lightweight Charts™ is TradingView's high-performance, small-footprint financial charting library built on HTML5 Canvas. It is designed for minimal impact on web page load times while delivering professional-grade interactive charts.

---

## Table of Contents

- [Chart Types & Series](#chart-types--series)
- [Chart Creation](#chart-creation)
- [Axes & Scales](#axes--scales)
- [Crosshair](#crosshair)
- [Grid](#grid)
- [Multi-Pane Support](#multi-pane-support)
- [Price Lines](#price-lines)
- [Interactions & Events](#interactions--events)
- [Scrolling & Zooming](#scrolling--zooming)
- [Data Types & Formats](#data-types--formats)
- [Formatting & Localization](#formatting--localization)
- [Customization & Styling](#customization--styling)
- [Plugin & Extension System](#plugin--extension-system)
- [Built-in Plugins](#built-in-plugins)
- [Screenshots & Export](#screenshots--export)
- [Rendering & Performance](#rendering--performance)
- [Platform & Framework Support](#platform--framework-support)
- [API Summary](#api-summary)

---

## Chart Types & Series

### Line Series

- Simple line charts with configurable color, width, style, and line type
- Optional point markers with customizable radius and visibility
- Crosshair marker styling
- Last price animation modes
- Step line support (`WithSteps` line type)

### Area Series

- Filled area between the line and the bottom of the chart
- Top and bottom fill colors with gradient support
- Relative or fixed gradient modes
- Inverted fill area option
- Customizable line color, width, style, and type

### Bar Series (OHLC)

- Open-High-Low-Close bar rendering
- Separate up/down colors
- Open line visibility toggle
- Thin bar rendering option

### Candlestick Series

- Full OHLC candlestick chart rendering
- Separate colors for rising and falling candles
- Customizable wick and border colors (per direction)

### Baseline Series

- Dual-area chart split by a configurable base value
- Separate top and bottom area and line styling
- Gradient fill support on both sides

### Histogram Series

- Vertical column charts
- Configurable base level
- Per-data-point color customization

### Custom Series

- Extensible framework for implementing arbitrary chart types
- Full control over rendering via `ICustomSeriesPaneView`
- Supports custom data structures while retaining full Series API compatibility

### Specialized Chart Types

- **Yield Curve Charts** (`createYieldCurveChart`) — numeric horizontal scale for yield curve data
- **Options Charts** (`createOptionsChart`) — price-based horizontal scale for options pricing data

---

## Chart Creation

| Function | Description |
|---|---|
| `createChart(container, options)` | Standard time-based chart |
| `createChartEx(container, behavior, options)` | Advanced chart with custom horizontal scale behavior |
| `createYieldCurveChart(container, options)` | Yield curve chart |
| `createOptionsChart(container, options)` | Options pricing chart |

- Fixed or auto-sized dimensions (width and height in pixels)
- `autoSize` option for responsive container tracking via `ResizeObserver`

---

## Axes & Scales

### Time Scale (Horizontal Axis)

- Automatic and manual scrolling and zooming
- Visible range control (time-based and logical indices)
- Scroll position tracking and animation (smooth scroll to position)
- Reset to real-time and fit-to-content auto-scaling
- Customizable tick marks and labels
- Localization support for date/time formatting
- Right offset configuration
- Bar spacing and minimum bar spacing controls
- Fixed left/right edge options
- Shift-visible-range-on-new-bar behavior
- Allow bold labels toggle
- Uniform distribution option

### Price Scales (Vertical Axes)

- Left and right price scales
- Overlay price scales (independent from primary scales)
- Auto-scale with configurable margins
- Manual visible range control
- Inverted scale mode
- Logarithmic scaling
- Percentage scaling
- Indexed-to-100 scaling
- Customizable label appearance and formatting
- Align labels option
- Border visibility and color
- Entire text-only display mode
- Tick mark display control

---

## Crosshair

### Modes

| Mode | Behavior |
|---|---|
| `Normal` | Free movement across the chart |
| `Magnet` | Snaps to nearest series data point |
| `MagnetOHLC` | Snaps to specific OHLC components |
| `Hidden` | No crosshair rendered |

### Customization

- Vertical and horizontal line color, width, style, and visibility
- Label visibility and background color per axis
- Programmatic crosshair positioning (`setCrosshairPosition` / `clearCrosshairPosition`)

---

## Grid

- Independent vertical and horizontal grid line configuration
- Per-line color, style, and visibility
- Supported line styles: Solid, Dashed, Dotted, LargeDashed, SparseDotted

---

## Multi-Pane Support

- Create multiple vertically-stacked panes (e.g., price chart above, volume below)
- Per-pane height management with stretch factors for proportional sizing
- Pane reordering and swapping
- Pane removal with optional empty-pane preservation
- Direct HTML element access per pane
- Add, move, or query series within specific panes
- Attach pane-level primitives (plugins) to individual panes

---

## Price Lines

- Custom horizontal price lines on any series
- Per-line color, width, line style, and title
- Axis label visibility control
- Create, remove, and query price lines via the Series API

---

## Interactions & Events

### Mouse & Touch Events

| Event | Subscription Method |
|---|---|
| Click | `subscribeClick` |
| Double-click | `subscribeDblClick` |
| Crosshair move | `subscribeCrosshairMove` |

### Event Data

- Time and logical index at cursor position
- Point coordinates (x, y)
- Series data values under the cursor
- Hovered series and object identification
- Custom object IDs for plugin elements
- Data changed events per series (`subscribeDataChanged`)
- Visible range change events (time and logical)
- Size change events

### Tracking Mode (Mobile)

- Dedicated touch-based inspection mode
- Configurable exit behavior (on touch-end or next tap)
- Temporarily deactivates scrolling for data inspection

---

## Scrolling & Zooming

### Scroll

- Mouse wheel scrolling
- Pressed mouse drag scrolling
- Touch drag (horizontal and vertical)
- Kinetic scrolling (momentum-based inertia)

### Zoom

- Mouse wheel zoom
- Pinch gesture zoom (touch devices)
- Axis-based scaling on both time and price axes
- Double-click to reset axis scale
- Configurable scale boundaries (minimum and maximum)

---

## Data Types & Formats

### Time Formats

- Unix timestamps in seconds (e.g., `1642425322`)
- ISO 8601 date strings (e.g., `'2019-04-11'`)
- ISO 8601 datetime strings (e.g., `'2019-04-11 12:34:56'`)
- Business day objects
- Custom horizontal scale types via `createChartEx`

### Data Structures

- **Single-value series** (Line, Area, Histogram): `{ time, value, color? }`
- **OHLC series** (Bar, Candlestick): `{ time, open, high, low, close }`
- **Baseline series**: `{ time, value }` with optional per-point styling overrides
- **Whitespace data**: `{ time }` for representing gaps in data
- **Custom data**: arbitrary structures for custom series plugins
- **Historical update flag**: mark data updates as historical vs. real-time

---

## Formatting & Localization

### Built-in Formatters

| Formatter | Description |
|---|---|
| `PriceFormatter` | Standard price formatting with precision and `minMove` |
| `VolumeFormatter` | Abbreviates large numbers (K, M, B) |
| `PercentageFormatter` | Percentage display |
| `DateFormatter` | Date formatting |
| `TimeFormatter` | Time formatting |
| `DateTimeFormatter` | Combined date and time formatting |

### Localization

- Locale selection for date/time rendering
- Custom date/time formatter functions
- Timezone handling
- Custom number formatting
- Configurable weekday and month naming

---

## Customization & Styling

### Layout

- Light and dark color themes
- Font family and size
- Text color
- Background colors with optional top/bottom gradient
- Attribution logo display toggle

### Series Styling

- Visibility toggling (hide/show without removing data)
- Title and price scale binding
- Price line and base line appearance
- Last value visibility on price scale
- Last price animation modes
- Per-data-point color overrides (most series types)
- Auto-scale info provider for custom scaling logic

### Line Styling

- Color, width (1–3px)
- Styles: Solid, Dashed, Dotted, LargeDashed, SparseDotted
- Types: Simple, WithSteps

### Colors

- RGB, RGBA, hex, and named CSS colors
- Gradient fills for area and baseline series
- Separate color control per data point

---

## Plugin & Extension System

Lightweight Charts provides three plugin extension points:

### 1. Custom Series

- Implement `ICustomSeriesPaneView` to create entirely new series types
- Define custom data structures and rendering logic
- Retains full Series API compatibility

### 2. Series Primitives

- Implement `ISeriesPrimitive` to attach visual elements to a specific series
- Renders on the pane, price scale, or time scale canvases
- Use cases: trend lines, annotations, indicators, markers

### 3. Pane Primitives

- Implement `IPanePrimitive` to attach visuals to a chart pane (not a specific series)
- Renders on the pane canvas only
- Use cases: watermarks, background patterns, zone highlights

### Plugin Development

- `create-lwc-plugin` npm package for scaffolding new plugins
- Canvas rendering target utilities for pixel-perfect drawing
- Color and coordinate helper utilities

---

## Built-in Plugins

| Plugin | Description |
|---|---|
| `createTextWatermark()` | Renders a text overlay on the chart |
| `createImageWatermark()` | Renders an image overlay on the chart |
| `createSeriesMarkers()` | Adds point markers (circle, square, arrow up/down, text) to a series |
| `createUpDownMarkers()` | Adds directional up/down markers with optional expiration |

---

## Screenshots & Export

- `takeScreenshot()` method on the chart API
- Options to include or exclude the top layer and crosshair
- Returns an HTML Canvas element for further processing or download

---

## Rendering & Performance

- **HTML5 Canvas** rendering via the `fancy-canvas` library
- High DPI / Retina display support
- Bitmap and media coordinate rendering modes with antialiasing
- Selective pane redraws for efficiency
- Data conflation (simplification at high zoom levels)
- Kinetic animation engine for smooth scroll deceleration
- Efficient coordinate and logical index caching
- Minimal DOM footprint

---

## Platform & Framework Support

### Browsers

- All modern browsers with HTML5 Canvas support
- Responsive sizing via `ResizeObserver`
- Full touch event support for mobile browsers

### Frameworks

- Vanilla JavaScript and TypeScript
- Compatible with React, Angular, Vue, Svelte, and any framework with DOM access
- ES6 module and UMD/IIFE builds available
- TypeScript type definitions included

### Mobile & Native

- iOS and Android support via native bindings
- Touch gestures: pinch zoom, drag scroll, tracking mode

### Distribution

- NPM package (`lightweight-charts`)
- CDN-ready standalone builds
- Global `window.LightweightCharts` for no-build-tool usage
- Source maps included

---

## API Summary

### Chart API (`IChartApi`)

| Method | Description |
|---|---|
| `addSeries(type, options?)` | Add a built-in series |
| `addCustomSeries(definition, options?)` | Add a custom series |
| `removeSeries(series)` | Remove a series |
| `addPane(options?)` | Create a new pane |
| `removePane(pane)` | Remove a pane |
| `swapPanes(first, second)` | Reorder panes |
| `panes()` | Get all panes |
| `timeScale()` | Access the time scale API |
| `priceScale(id)` | Access a price scale API |
| `applyOptions(options)` | Update chart options |
| `options()` | Get current chart options |
| `resize(width, height, forceRepaint?)` | Resize the chart |
| `remove()` | Destroy the chart and release resources |
| `takeScreenshot(options?)` | Export chart as a canvas |
| `setCrosshairPosition(price, time, series)` | Set crosshair position |
| `clearCrosshairPosition()` | Clear crosshair |
| `chartElement()` | Get the chart DOM element |
| `paneSize()` | Get pane dimensions |
| `autoSizeActive()` | Check if auto-resize is active |

### Series API (`ISeriesApi`)

| Method | Description |
|---|---|
| `setData(data)` | Replace all series data |
| `update(bar)` | Add or update a single data point |
| `pop()` | Remove the last data point |
| `data()` | Retrieve all series data |
| `dataByIndex(index, direction?)` | Get data at a logical index |
| `barsInLogicalRange(range)` | Query data within a logical range |
| `priceToCoordinate(price)` | Convert price to pixel coordinate |
| `coordinateToPrice(y)` | Convert pixel coordinate to price |
| `priceScale()` | Get the attached price scale |
| `priceFormatter()` | Get the price formatter |
| `createPriceLine(options)` | Add a horizontal price line |
| `removePriceLine(line)` | Remove a price line |
| `priceLines()` | List all price lines |
| `applyOptions(options)` | Update series options |
| `options()` | Get current series options |
| `seriesType()` | Get the series type identifier |
| `attachPrimitive(primitive)` | Attach a series primitive plugin |
| `detachPrimitive(primitive)` | Detach a series primitive plugin |

### Time Scale API (`ITimeScaleApi`)

| Method | Description |
|---|---|
| `scrollPosition()` | Get current scroll distance from the right edge |
| `scrollToPosition(position, animated?)` | Scroll to a bar offset |
| `scrollToRealTime()` | Scroll to show the latest data |
| `getVisibleRange()` | Get the visible time range |
| `setVisibleRange(range)` | Set the visible time range |
| `getVisibleLogicalRange()` | Get the visible logical index range |
| `setVisibleLogicalRange(range)` | Set the visible logical index range |
| `resetTimeScale()` | Reset to default scroll and zoom |
| `fitContent()` | Auto-fit all data into view |
| `timeToCoordinate(time)` | Convert time to pixel coordinate |
| `coordinateToTime(x)` | Convert pixel coordinate to time |
| `logicalToCoordinate(index)` | Convert logical index to pixel |
| `coordinateToLogical(x)` | Convert pixel to logical index |
| `width()` | Get the time scale width |

### Pane API (`IPaneApi`)

| Method | Description |
|---|---|
| `getHeight()` / `setHeight(h)` | Manage pane height |
| `moveTo(index)` | Reposition the pane |
| `paneIndex()` | Get the current pane position |
| `getSeries()` | List all series in the pane |
| `getHTMLElement()` | Access the pane DOM element |
| `priceScale(id)` | Access a price scale in the pane |
| `addSeries(type, options?)` | Add a series to the pane |
| `attachPrimitive(primitive)` | Attach a pane primitive plugin |
| `detachPrimitive(primitive)` | Detach a pane primitive plugin |
| `setStretchFactor(factor)` | Set proportional sizing factor |
| `getStretchFactor()` | Get the current stretch factor |

### Price Scale API (`IPriceScaleApi`)

| Method | Description |
|---|---|
| `applyOptions(options)` | Update price scale options |
| `options()` | Get current options |
| `width()` | Get the scale width |
| `setVisibleRange(range)` | Set the visible price range |
| `getVisibleRange()` | Get the visible price range |
| `setAutoScale(enabled)` | Enable or disable auto-scaling |
