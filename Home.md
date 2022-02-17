# Welcome to the Globelet project
Globelet is a light-weight web mapping tool that renders vector maps re-projected to a globe, to avoid the distortion of flat maps.

## Why another tool?
Existing tools for rendering vector maps were large, complex mono-repos that seemed hard for new coders to work on. For this reason, the core WebGL rendering code was rewritten from scratch, with a focus on simplicity.

But we aren't re-inventing the wheel. We are building on top of well-established standards like [vector tiles](https://github.com/mapbox/vector-tile-spec) and [MapLibre style documents](https://maplibre.org/maplibre-gl-js-docs/style-spec/).

## What is this wiki for?
This wiki will initially focus on the [roadmap](https://github.com/GlobeletJS/GlobeletJS/wiki/Roadmap-2022) going forward. Different pages will discuss the strategy and architecture to implement the highest priority tasks.

Future pages could include example use cases and tutorials.

The wiki is **not** intended for documenting GlobeletJS code. The code is designed to be self-explanatory. We make the overall architecture more clear by breaking down the code into a number of small modules, each with their own documented APIs.