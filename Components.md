# Map

The central class of the API , it is used to create a map and manipulate it ( https://leafletjs.com/reference.html#map).

#### Methods

| name | description | type|
|:----:|:-----------:|:----:|
| **getInstance** | retrun leaflet Map instance | `L.Map` |

#### Props

| name | description | type | default |
|:----:|:-----------:|:----:|:-------:|
| **options** | Map option see leafletjs documentation  | `Object` | `{}` |
| **events** | List of events to listen | `Array` | `[]` |

Exemple: 

```svelte
<script>
    import { Map } from 'svelte-map-leaflet'

    const mapOptions = { center: [40.6852119,-74.0788838], zoom: 10};
</script>

<Map options={mapOptions} events={['click']} on:click={(e) => alert(e)}></Map>
```

***

# TileLayer

Used to load and display tile layers on the map ( https://leafletjs.com/reference.html#tilelayer).

#### Methods

| name | description | type|
|:----:|:-----------:|:----:|
| **getInstance** | retrun leaflet tile instance | `L.TileLayer` |

#### Props

| name | description | type | default |
|:----:|:-----------:|:----:|:-------:|
| **url** | URL template | `string` | `undefined` |
| **opacity** | opacity of the grid layer | `number` | `1` |
| **zIndex** | zIndex of the grid layer | `number` | `1` |
| **wms** | Used to display WMS services | `boolean` | `false` |
| **options** | Map option see leafletjs documentation  | `Object` | `{}` |
| **name** | Control layers display name | `string` | `undefined` |
| **events** | List of events to listen | `Array` | `[]` |

Exemple: 

```svelte
<script>
    import { Map, TileLayer } from 'svelte-map-leaflet'

    const mapOptions = { center: [40.6852119,-74.0788838], zoom: 10};
    const tileUrl = "https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png";
</script>

<Map options={mapOptions}>
    <TileLayer url={tileUrl}></TileLayer>
</Map>
```

***

# Layer

## UI

### Marker

Used to load and display tile layers on the map ( https://leafletjs.com/reference.html#marker).

#### Methods

| name | description | type|
|:----:|:-----------:|:----:|
| **getInstance** | retrun leaflet Marker instance | `L.Marker` |

#### Props

| name | description | type | default |
|:----:|:-----------:|:----:|:-------:|
| **url** | URL template | `string` | `undefined` |
| **latLng** | geographical point with a certain latitude and longitude | `L.latLng` | `[0,0]` |
| **icon** | represents an icon to provide when creating a marker | `L.icon` | `L.Icon.Default` |
| **opacity** | opacity of the layer | `number` | `1` |
| **zIndexOffset** | zIndex of the layer | `number` | `1` |
| **wms** | Used to display WMS services | `boolean` | `false` |
| **options** | Map option see leafletjs documentation  | `Object` | `{}` |
| **name** | Control layers display name | `string` | `undefined` |
| **events** | List of events to listen | `Array` | `[]` |

Exemple: 

```svelte
<script>
    import { Map, TileLayer, Marker } from 'svelte-map-leaflet'

    const mapOptions = { center: [40.6852119,-74.0788838], zoom: 10};
    const tileUrl = "https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png";
    const markerLatLng = [40.6852119,-74.0788838];
</script>

<Map options={mapOptions}>
    <TileLayer url={tileUrl}></TileLayer>
    <Marker latLng={markerLatLng}></Marker>
</Map>
```

***

### Popup 

Used to open popups in certain places of the map ( https://leafletjs.com/reference.html#popup).

#### Methods

| name | description | type|
|:----:|:-----------:|:----:|
| **getInstance** | retrun leaflet Popup instance | `L.Popup` |

#### Props

| name | description | type | default |
|:----:|:-----------:|:----:|:-------:|
| **latLng** | geographical point with a certain latitude and longitude | `L.latLng` | `[0,0]` |
| **options** | Map option see leafletjs documentation  | `Object` | `{}` |
| **name** | Control layers display name | `string` | `undefined` |
| **events** | List of events to listen | `Array` | `[]` |

Exemple: 

```svelte
<script>
    import { Map, TileLayer, Marker, Popup } from 'svelte-map-leaflet'

    const mapOptions = { center: [40.6852119,-74.0788838], zoom: 10};
    const tileUrl = "https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png";
    const markerLatLng = [40.6852119,-74.0788838];
    const popupMessage = "Statue of Liberty National Monument";
</script>

<Map options={mapOptions}>
    <TileLayer url={tileUrl}></TileLayer>
    <Marker latLng={markerLatLng}>
        <Popup>{popupMessage}</Popup>
    </Marker>
</Map>
```

***

### ToolTip

Used to display small texts on top of map layers ( https://leafletjs.com/reference.html#tooltip).

#### Methods

| name | description | type|
|:----:|:-----------:|:----:|
| **getInstance** | retrun leaflet ToolTip instance | `L.ToolTip` |

#### Props

| name | description | type | default |
|:----:|:-----------:|:----:|:-------:|
| **latLng** | geographical point with a certain latitude and longitude | `L.latLng` | `[0,0]` |
| **options** | Map option see leafletjs documentation  | `Object` | `{}` |
| **name** | Control layers display name | `string` | `undefined` |
| **events** | List of events to listen | `Array` | `[]` |

Exemple: 

```svelte
<script>
    import { Map, TileLayer, Marker, Tooltip } from 'svelte-map-leaflet'

    const mapOptions = { center: [40.6852119,-74.0788838], zoom: 10};
    const tileUrl = "https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png";
    const markerLatLng = [40.6852119,-74.0788838];
    const toolTipMessage = "Statue of Liberty National Monument";
</script>

<Map options={mapOptions}>
    <TileLayer url={tileUrl}></TileLayer>
    <Marker latLng={markerLatLng}>
        <Tooltip>{toolTipMessage}</Tooltip>
    </Marker>
</Map>
```

***

## Vector

//TODO

# Group

//TODO

# Control

//TODO

# Overlay

//TODO