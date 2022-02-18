Major goals for the year:
- Interactivity for features from vector tiles
- Example of interactivity with Natural Earth + Wikipedia data
- Support for raster tiles
- Optimize map sizing, ensure globe is fully covered

## Interactivity for features from vector tiles
Features from vector tiles contain two types of information:
- Geometry
- Metadata (known as "tags" in the vector tile spec, or "properties" in GeoJSON)

The geometry and parts of the metadata are used by the style document to determine how each feature will be rendered. But the user may want to "inspect" one of the features, to see the rest of the metadata. This requires two capabilities in the code:
- The ability to select one feature (via touch or mouse click)
- A method to report the selected feature's metadata to the user