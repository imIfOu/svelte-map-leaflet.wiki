# Map

The central class of the API , it is used to create a map and manipulate it ( https://leafletjs.com/reference.html#map).

* Methods

| name | description | type|
|:----:|:-----------:|:----:|
| **getInstance** | retrun leaflet Map instance | `L.Map` |

* Props

| name | description | type | default |
|:----:|:-----------:|:----:|:-------:|
| **options** | Map option see leafletjs documentation  | `Object` | `{}` |
| **events** | List of events to listen | `Array` | `[]` |

* Exemple: 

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

* Methods

| name | description | type|
|:----:|:-----------:|:----:|
| **getInstance** | retrun leaflet tile instance | `L.TileLayer` |

* Props

| name | description | type | default |
|:----:|:-----------:|:----:|:-------:|
| **url** | URL template | `string` | `undefined` |
| **opacity** | opacity of the grid layer | `number` | `1` |
| **zIndex** | zIndex of the grid layer | `number` | `1` |
| **wms** | Used to display WMS services | `boolean` | `false` |
| **options** | TileLayer option see leafletjs documentation  | `Object` | `{}` |
| **name** | Control layers display name | `string` | `undefined` |
| **events** | List of events to listen | `Array` | `[]` |

* Exemple: 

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

* Methods

| name | description | type|
|:----:|:-----------:|:----:|
| **getInstance** | retrun leaflet Marker instance | `L.Marker` |

* Props

| name | description | type | default |
|:----:|:-----------:|:----:|:-------:|
| **url** | URL template | `string` | `undefined` |
| **latLng** | geographical point with a certain latitude and longitude | `L.latLng` | `[0,0]` |
| **icon** | represents an icon to provide when creating a marker | `L.icon` | `L.Icon.Default` |
| **opacity** | opacity of the layer | `number` | `1` |
| **zIndexOffset** | zIndex of the layer | `number` | `1` |
| **wms** | Used to display WMS services | `boolean` | `false` |
| **options** | Marker option see leafletjs documentation  | `Object` | `{}` |
| **name** | Control layers display name | `string` | `undefined` |
| **events** | List of events to listen | `Array` | `[]` |

* Exemple: 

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

### Marker Icon

Represents an icon to provide when creating a marker. ( https://leafletjs.com/reference.html#icon ).

* Methods

| name | description | type|
|:----:|:-----------:|:----:|
| **getInstance** | retrun leaflet Icon instance | `L.Icon` |

* Props

| name | description | type | default |
|:----:|:-----------:|:----:|:-------:|
| **options** | Icon option see leafletjs documentation  | `Object` | `{}` |

* Exemple: 

```svelte
<script>
    import { Map, TileLayer, Marker, Icon } from 'svelte-map-leaflet'

    const mapOptions = { center: [40.6852119,-74.0788838], zoom: 10};
    const tileUrl = "https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png";
    const markerLatLng = [40.6852119,-74.0788838];
    const iconOption = {
      iconUrl: 'https://leafletjs.com/docs/images/logo.png',
      iconSize: [150, 60],
      iconAnchor: [22, 94],
      popupAnchor: [-3, -76],
      shadowSize: [68, 95],
      shadowAnchor: [22, 94]
    };
</script>

<Map options={mapOptions}>
    <TileLayer url={tileUrl}></TileLayer>
    <Marker latLng={markerLatLng}>
      <Icon options="{iconOption}"></Icon>
    </Marker>
</Map>
```

***

### Marker Div Icon

Represents a lightweight icon for markers that uses a simple <div> element instead of an image. Inherits from Icon but ignores the iconUrl and shadow options ( https://leafletjs.com/reference.html#divicon).

* Methods

| name | description | type|
|:----:|:-----------:|:----:|
| **getInstance** | retrun leaflet Div Icon instance | `L.DivIcon` |

* Props

| name | description | type | default |
|:----:|:-----------:|:----:|:-------:|
| **options** | Div icon option see leafletjs documentation  | `Object` | `{}` |

* Exemple: 

```svelte
<script>
    import { Map, TileLayer, Marker, DivIcon } from 'svelte-map-leaflet'

    const mapOptions = { center: [40.6852119,-74.0788838], zoom: 10};
    const tileUrl = "https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png";
    const markerLatLng = [40.6852119,-74.0788838];
    const iconOption = {
      iconSize: [130, 60],
      iconAnchor: [22, 94],
      popupAnchor: [-3, -76],
      shadowSize: [68, 95],
      shadowAnchor: [22, 94]
    };
</script>

<Map options={mapOptions}>
    <TileLayer url={tileUrl}></TileLayer>
    <Marker latLng={markerLatLng}>
      <DivIcon options={iconOption}>
        <h3>I'm div icon marker</h3>
      </DivIcon>
    </Marker>
</Map>
```

***


### Popup 

Used to open popups in certain places of the map ( https://leafletjs.com/reference.html#popup).

* Methods

| name | description | type|
|:----:|:-----------:|:----:|
| **getInstance** | retrun leaflet Popup instance | `L.Popup` |

* Props

| name | description | type | default |
|:----:|:-----------:|:----:|:-------:|
| **latLng** | geographical point with a certain latitude and longitude | `L.latLng` | `[0,0]` |
| **options** | Popup option see leafletjs documentation  | `Object` | `{}` |
| **name** | Control layers display name | `string` | `undefined` |
| **events** | List of events to listen | `Array` | `[]` |

* Exemple: 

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

* Methods

| name | description | type|
|:----:|:-----------:|:----:|
| **getInstance** | retrun leaflet ToolTip instance | `L.ToolTip` |

* Props

| name | description | type | default |
|:----:|:-----------:|:----:|:-------:|
| **latLng** | geographical point with a certain latitude and longitude | `L.latLng` | `[0,0]` |
| **options** | ToolTip option see leafletjs documentation  | `Object` | `{}` |
| **name** | Control layers display name | `string` | `undefined` |
| **events** | List of events to listen | `Array` | `[]` |

* Exemple: 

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

### Circle

Layer for drawing circle on the map ( https://leafletjs.com/reference.html#circle).

* Methods

| name | description | type|
|:----:|:-----------:|:----:|
| **getInstance** | retrun leaflet Circle instance | `L.Circle` |

* Props

| name | description | type | default |
|:----:|:-----------:|:----:|:-------:|
| **latLng** | geographical point with a certain latitude and longitude | `L.latLng` | `[0,0]` |
| **radius** | radius of the circle | `number` | `10` |
| **style** | appearance of a Path | `Object` | https://leafletjs.com/reference.html#path-option |
| **marker** | Used to display Circle marker | `boolean` | `false` |
| **options** | Circle option see leafletjs documentation  | `Object` | `{}` |
| **name** | Control layers display name | `string` | `undefined` |
| **events** | List of events to listen | `Array` | `[]` |

* Exemple: 

```svelte
<script>
    import { Map, TileLayer, Circle } from 'svelte-map-leaflet'

    const mapOptions = { center: [40.6852119,-74.0788838], zoom: 10};
    const tileUrl = "https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png";
    const circleLatLng= [40.6852119,-74.0788838];
</script>

<Map options={mapOptions}>
    <TileLayer url={tileUrl}></TileLayer>
    <Circle latLng={circleLatLng}></Circle>
</Map>
```

***

### Polyline

Layer for drawing polyline on the map ( https://leafletjs.com/reference.html#polyline).

* Methods

| name | description | type|
|:----:|:-----------:|:----:|
| **getInstance** | retrun leaflet Polyline instance | `L.Polyline` |

* Props

| name | description | type | default |
|:----:|:-----------:|:----:|:-------:|
| **latLngs** | multi-dimensional array, array of arrays of geographic points | `Array` | `[]` |
| **style** | appearance of a Path | `Object` | https://leafletjs.com/reference.html#path-option |
| **options** | Polyline option see leafletjs documentation  | `Object` | `{}` |
| **name** | Control layers display name | `string` | `undefined` |
| **events** | List of events to listen | `Array` | `[]` |

* Exemple: 

```svelte
<script>
    import { Map, TileLayer, Polyline } from 'svelte-map-leaflet'

    const mapOptions = { center: [40.6852119,-74.0788838], zoom: 10};
    const tileUrl = "https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png";
    const latlngs = [[37, -109.05],[41, -109.03],[41, -102.05],[37, -102.04]];
</script>

<Map options={mapOptions}>
    <TileLayer url={tileUrl}></TileLayer>
    <Polyline latLngs={latlngs}></Polyline>
</Map>
```

***

### Polygon

Layer for drawing polygon on the map ( https://leafletjs.com/reference.html#polygon).

* Methods

| name | description | type|
|:----:|:-----------:|:----:|
| **getInstance** | retrun leaflet Polygon instance | `L.Polygon` |

* Props

| name | description | type | default |
|:----:|:-----------:|:----:|:-------:|
| **latLngs** | multi-dimensional array, array of arrays of geographic points | `Array` | `[]` |
| **style** | appearance of a Path | `Object` | https://leafletjs.com/reference.html#path-option |
| **options** | Polygon option see leafletjs documentation  | `Object` | `{}` |
| **name** | Control layers display name | `string` | `undefined` |
| **events** | List of events to listen | `Array` | `[]` |

* Exemple: 

```svelte
<script>
    import { Map, TileLayer, Polygon } from 'svelte-map-leaflet'

    const mapOptions = { center: [40.6852119,-74.0788838], zoom: 10};
    const tileUrl = "https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png";
    const latlngs = [[37, -109.05],[41, -109.03],[41, -102.05],[37, -102.04]];
</script>

<Map options={mapOptions}>
    <TileLayer url={tileUrl}></TileLayer>
    <Polygon latLngs={latlngs}></Polygon>
</Map>
```

***

### Rectangle

Layer for drawing rectangle on the map ( https://leafletjs.com/reference.html#rectangle).

* Methods

| name | description | type|
|:----:|:-----------:|:----:|
| **getInstance** | retrun leaflet Rectangle instance | `L.Rectangle` |

* Props

| name | description | type | default |
|:----:|:-----------:|:----:|:-------:|
| **bounds** |  rectangle bounds | `Array` | `[]` |
| **style** | appearance of a Path | `Object` | https://leafletjs.com/reference.html#path-option |
| **options** | Rectangle option see leafletjs documentation  | `Object` | `{}` |
| **name** | Control layers display name | `string` | `undefined` |
| **events** | List of events to listen | `Array` | `[]` |

* Exemple: 

```svelte
<script>
    import { Map, TileLayer, Rectangle } from 'svelte-map-leaflet'

    const mapOptions = { center: [40.6852119,-74.0788838], zoom: 10};
    const tileUrl = "https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png";
    const bounds = [[37, -109.05],[41, -109.03],[41, -102.05],[37, -102.04]];
</script>

<Map options={mapOptions}>
    <TileLayer url={tileUrl}></TileLayer>
    <Rectangle bounds={bounds}></Rectangle>
</Map>
```

***

# Group

//TODO

# Control

//TODO

# Overlay

//TODO