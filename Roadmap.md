# GlobeletJS Roadmap 2022

Major goals for the year:
- Improve interactivity for features from vector tiles
- Enable on-the-fly rendering modification for selected features
- Build example of interactivity with Natural Earth + Wikipedia data
- Add support for raster tiles
- Optimize map sizing, ensure globe is fully covered
- Add support for [fill-pattern](https://maplibre.org/maplibre-gl-js-docs/style-spec/layers/#paint-fill-fill-pattern)

## Interactivity for features from vector tiles

Features from vector tiles contain two types of information:
- Geometry
- Metadata (known as "tags" in the vector tile spec, or "properties" in GeoJSON)

The geometry and parts of the metadata are used by the style document to determine how each feature will be rendered. But the user may want to "inspect" one of the features, to see the rest of the metadata. This requires two capabilities in the code:
- The ability to select one feature (via touch or mouse click)
- A method to report the selected feature's metadata to the user

## On-the-fly rendering modification for selected features

This builds on the previous goal, to improve the user experience when interacting with vector features. When a user selects a feature, that feature should be visually highlighted or emphasized on the globe.

If the user selects a Line or Polygon feature that crosses a tile boundary, we need to apply the modified rendering to the feature in both tiles.