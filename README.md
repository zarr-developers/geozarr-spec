# GeoZarr Specification

GeoZarr specifies how geospatial data is stored in Zarr, an open, community-developed data format for storing chunked, compressed, n-dimensional arrays.

GeoZarr builds on version 3 of the Zarr Core Specification and on Zarr Conventions. A [Zarr Convention](https://github.com/zarr-conventions/zarr-conventions-spec) is a documented way of structuring and describing Zarr data through metadata for a particular domain, application or purpose.

The OGC GeoZarr Standard is developed in the open by the GeoZarr community and the OGC GeoZarr Standards Working Group (SWG). GeoZarr 1.0 refers to three Zarr Conventions, `proj`, `spatial` and `multiscales`, each at version 1.0. The Standard does not repeat the normative text of these Zarr Conventions. It defines requirements classes that refer to them, abstract tests for the requirements, and an annex with evidence of implementation.

## Draft Standard

The Editor's draft of the OGC GeoZarr Standard is published at [https://zarr.dev/geozarr-spec/](https://zarr.dev/geozarr-spec/). It is built from the `standard/` folder of this repository and follows the `main` branch.

The text of version 1.0 was frozen for review on 22 December 2026. Comments and objections are welcome until 5 January 2027. The SWG decides on them at its meeting on 7 January, the agreed changes are made by 12 January, and the SWG vote opens on that text on 12 January.

Feedback is welcome as [GitHub issues](https://github.com/zarr-developers/geozarr-spec/issues). OGC members can also post on the [Agora portal](https://agora.ogc.org/c/overview-716766), which requires an OGC login.

Content in this repository is licensed CC BY 4.0. The compiled Standard will be published by OGC under the OGC document licence and Intellectual Property Rights policy. Please comment or suggest text only if you are comfortable with your contribution being used on those terms.

## Contributing

Contribution guidelines are available in the repository’s contributing document: [Contributing Guide](CONTRIBUTING.md)

## Roadmap

The roadmap for version 1.0 is available at [geozarr.org/roadmap](https://geozarr.org/roadmap).

## Conventions

GeoZarr 1.0 refers to the following Zarr Conventions:

* **`proj`** – how to record a Coordinate Reference System (CRS) associated with one or more arrays.
  Repository: [https://github.com/zarr-conventions/proj](https://github.com/zarr-conventions/proj)
* **`spatial`** – how to record the relationship between array indices and spatial coordinates using an affine transformation.
  Repository: [https://github.com/zarr-conventions/spatial](https://github.com/zarr-conventions/spatial)
* **`multiscales`** – how to record the relationship between multiple groups or arrays representing the same data at different resolutions (often called overviews or pyramids).
  Repository: [https://github.com/zarr-conventions/multiscales](https://github.com/zarr-conventions/multiscales)

GeoZarr 1.0 does not cover georeferencing by explicit coordinates or discrete global grid systems. Conventions under consideration for later versions include:

* explicit coordinates (see [#138](https://github.com/zarr-developers/geozarr-spec/issues/138))
* DGGS in Zarr (see [https://github.com/zarr-conventions/dggs](https://github.com/zarr-conventions/dggs) to participate in development)
* CF in Zarr
* TileMatrixSet

## Meetings Information

Meeting dates, how to join, and minutes are available at [geozarr.org/get-involved](https://geozarr.org/get-involved) and [geozarr.org/minutes](https://geozarr.org/minutes/).

To receive updates and participate, join the Google group:
[https://groups.google.com/g/geozarr](https://groups.google.com/g/geozarr)

## Documents and Resources

SWG charter: [geozarr_swg_charter_2026.md](geozarr_swg_charter_2026.md)

Background material and conceptual references:

Demonstration Videos ([Youtube channel](https://youtube.com/playlist?list=PLzPGC4s5HQOPdeLoK1MXK6gEa1x2Az8Dn)):
- Project Presentation (at WGISS-53) [GeoZarr Data Store - Context of the ESA GSTP project](https://youtu.be/NYhh66EstnY)
- Project Presentation (at DAP) [Hyperspectral Data Store and Access Project](https://youtu.be/CfmPppVR-o4)
- Demo: [GeoZarr Visual Portrayals and OpenLayers extension](https://youtu.be/IKURmv6CVGU)
- Demo: [GeoZarr Fast Time Series Plotting](https://youtu.be/Nt1URJqW71o)
- Demo: [GeoZarr Compute and plot NDWI index at runtime](https://youtu.be/UP0DjphdZgM)
- Demo: [GeoZarr Catalogue Integration](https://youtu.be/Nlbo3FJH8lo)
- Demo: [GeoZarr Serverless Visualisation and Pixel-Based Access](https://youtu.be/sKlejJcPKqQ)
- Comparison: [GeoZarr vs COG Performances](https://youtu.be/KGC8mLqlsCs)
- Advanced applications: soon

Presentations:

- E-AI Programme Working Group, December, 11, 2025: [The GeoZarr Solution](https://zenodo.org/records/17898762)
- OGC NetCDF SWG Annual Meeting, October 29, 2025: [The GeoZarr Challenge](https://zenodo.org/records/17476613)
- Zarr Summit, October 16, 2025: [The GeoZarr Challenge](https://zenodo.org/records/17437725)

OpenLayers extension prototype: https://github.com/spacebel/geozarr-openlayers

## License

Content is provided under the CC BY 4.0 licence. Attribution is required.

[http://creativecommons.org/licenses/by/4.0/](http://creativecommons.org/licenses/by/4.0/)

GeoZarr was created initially by Spacebel for the European Space Agency under the GSTP programme.
