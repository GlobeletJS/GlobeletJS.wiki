# GlobeletJS Roadmap 2022

Major goals for the year:
- Build example of interactivity with Natural Earth + Wikipedia data &mdash; SEE [PR #19]()
- Add method to [“fly to” a given location](#fly-to-location)
- Automatically show [attribution for data sources](#attribution-for-data-sources)
- Improve [interactivity for features from vector tiles](#interactivity-for-features-from-vector-tiles)
- Enable [on-the-fly rendering modification for selected features](#on-the-fly-rendering-modification-for-selected-features)
- Add support for raster tiles
- Optimize map sizing, ensure globe is fully covered
- Add support for [fill-pattern](https://maplibre.org/maplibre-gl-js-docs/style-spec/layers/#paint-fill-fill-pattern)

## Fly to location

A user should be able to enter a location and ask Globelet to smoothly move the camera to that position.

The likely use case for this method would be a "search" box, in which the user would type a street address. However, Globelet works with [geographic coordinates](https://en.wikipedia.org/wiki/Geographic_coordinate_system) (longitude and latitude). We will implement a function inputting geographic coordinates, and assume the user will incorporate a third-party [geocoding](https://en.wikipedia.org/wiki/Address_geocoding) service to find those coordinates.

Camera position is controlled by [spinning-ball](https://github.com/GlobeletJS/spinning-ball). Progress on this item will be tracked there, in the [related issue](https://github.com/GlobeletJS/spinning-ball/issues/4).

## Attribution for data sources

Many maps on the web [lack proper attribution](https://wiki.openstreetmap.org/wiki/Lacking_proper_attribution) for their data sources. We want to make attribution easy for mapmakers&mdash;so easy they don't even have to think about it.

Track progress in the [relevant issue](https://github.com/GlobeletJS/GlobeletJS/issues/16).

## Interactivity for features from vector tiles

Features from vector tiles contain two types of information:
- Geometry
- Metadata (known as "tags" in the vector tile spec, or "properties" in GeoJSON)

The geometry and parts of the metadata are used by the style document to determine how each feature will be rendered. But the user may want to "inspect" one of the features, to see the rest of the metadata. This requires two capabilities in the code:
1. The ability to select one feature (via touch or mouse click)
2. A method to report the selected feature's metadata to the user

Both capabilities are somewhat crudely [implemented in tile-setter](https://globeletjs.github.io/tile-setter/examples/circles/), as follows:
1. The user sets `interactive: true` on the desired layer in the map style document
2. The [tile-gl](https://github.com/GlobeletJS/tile-gl) serializer (run by [tile-worker](https://github.com/GlobeletJS/tile-worker)) returns raw GeoJSON features to the main thread (along with the rendering buffers)
3. [tile-setter](https://github.com/GlobeletJS/tile-setter) then uses [TurfJS](https://turfjs.org/) functions to find the features that intersect a bounding box around a user's touch/click position

Weaknesses of this approach:
- Receiving raw GeoJSON from the [Worker thread](https://developer.mozilla.org/en-US/docs/Web/API/Worker) requires a [deserialization step on the main thread](https://surma.dev/things/is-postmessage-slow/). The GeoJSON can be relatively large (>200MB), so it slows down the main animation. (Rendering buffers, by contrast, are [Transferable Objects](https://developer.mozilla.org/en-US/docs/Glossary/Transferable_objects), so they are received instantly)
- Intersecting features are found via a brute-force loop over all features in that layer of the tile

Proposed solutions:
- Serialize the layer features on the Worker, and transfer them as ArrayBuffers
- Construct a spatial index to enable faster querying for features near the cursor

We might be able to achieve both of these goals by converting the features to a format like [flatgeobuf](https://github.com/flatgeobuf/flatgeobuf). This format already includes a spatial index, similar to a [flatbush](https://github.com/mourner/flatbush).

## On-the-fly rendering modification for selected features

This builds on the previous goal, to improve the user experience when interacting with vector features. When a user selects a feature, that feature should be visually highlighted or emphasized on the globe.

If the user selects a Line or Polygon feature that crosses a tile boundary, we need to apply the modified rendering to the feature in both tiles.